# RFC: A standby replica with automated failover for Forge Appliances

**Status:** Proposal

## Authors

- [Miroslav Bajtoš](https://github.com/bajtos)

## Introduction

Initially, we designed our appliance to run on a single machine. While that makes it easy to deploy
our software stack for the region providers, it cannot meet our uptime and durability requirements.
When that machine dies, the region's S3 endpoint stays down until we rebuild the appliance on new
hardware, as the [disaster recovery RFC](./2026-10-appliance-layout-and-disaster-recovery.md)
describes. What's worse, we lose data written in the last 60 minutes before the outage.

This document proposes a two-phased design:

1. Phase 1: Add a second machine sized the same as the primary host and configure it as a standby
   replica. The failover process is executed by an operator, and should need less than 15 minutes to
   complete, excluding the time from alert notification to human operator starting the failover.

2. Phase 2: In addition to the above, add a small witness machine (2+1 setup), and make the failover
   automatic. The target RTO (recovery time objective) is under 2 minutes.

No acknowledged write is lost when one machine fails while the two are in sync.

The first phase is intended as the next step for the current IST-1 region. The future regions can
skip it and build the 2+1 layout with automated fail-overs from the beginning.

### Why only one machine can be active

Ingot and Piri do not support running multiple active instances sharing the same database &
identity. It is also not possible to run the second instance as a passive standby replica, because
both Ingot and Piri have scheduled background tasks executed even when no client requests are coming
in.

## Scope

In scope:

- Unplanned loss of the active machine.

- Planned switchover for maintenance.

- The entire Forge stack that runs on IST-1 today: Postgres, OpenBao, Caddy, Alloy, Ingot, Piri, and the
  host's systemd timers.

- A Piri that keeps its blobs on S3-compatible storage, which both machines reach over the LAN.

Out of scope:

- Loss of the site, of the blob store, or of both machines. The disaster recovery RFC covers these.

- Ingot serving from both machines at once. Only one Ingot is active at a time in both phases.

- More than one Piri node and Piri nodes storing blobs directly on the filesystem.

- The IST-1 importer service and compatibility server, including the VPN they depend on.

Scenarios to document:

1. One machine dies and all its data is lost.
1. One machine is temporarily down and comes back online later. (This also covers machine maintenance, e.g. OS updates.)
1. Network partition between the machines.
1. Gray failure, e.g. one machine is slow, or has a degraded ZFS pool, but still answers health checks.

### Changes to the disaster recovery RFC

- The second machine sits at the same site and on the same LAN as the first, because a standby that
  takes over needs LAN reach to the blob store. (The disaster recovery RFC allows another site or EC2.)

- Losing one machine becomes a failover. The rebuild on new hardware remains the answer to losing
  both.

- The standby holds a live copy of OpenBao's store as well as the Postgres cluster, so it needs the
  same access controls and encryption at rest as the first machine.

## Appliance components

This proposal considers two alternatives:

1. A single Piri instance running on the main appliance host, connected to an external S3-compatible
   storage, which is the current IST-1 shape. Piri is included in the failover.

2. Multiple Piri instances, e.g. one instance for each hard drive or each enclosure.

   It remains an open question where those nodes run, if we need any failover process for them, and
   how would that be implemented. Ideally, we want Piri nodes to run close to their hard drives and
   be disposable. No failover or node recovery should be needed, and Forge should automatically
   recover from a Piri node loss at the higher level.

### Out of scope

- Zero-downtime upgrades.

- Zero-downtime failover.

- Not losing any acknowledged writes under any circumstances. This RFC is relaxing that requirement:
  - During a degraded period, when the machine B is down or catching up, and then machine A dies, a second fault can lose the recent writes B had not yet received from A.
  - When both machines are lost, we lose the writes acknowledged since the last backup.

## Proposal

### Phase 1: 2 machines with manual failover

We call the machine that serves traffic A and the standby B. The machines are symmetric: after a
failover the roles stay swapped. Incoming client HTTP traffic is routed to the active host using a
virtual IP address that's assigned to the currently active node.

Which machine is active is runtime state. Git holds static configuration for each machine and never
names the active one, because a failover must not wait for a merge and a rebooted machine must not
claim the role from a file.

Forge Central needs no routing change. Services on both nodes share the same identity (did:web, shared private key), and Central keeps one endpoint per Piri.

### Layout

| Service                                         | Active machine        | Standby machine     |
| ----------------------------------------------- | --------------------- | ------------------- |
| Postgres                                        | primary               | synchronous replica |
| OpenBao                                         | Raft voter and leader | Raft non-voter      |
| Caddy                                           | serves                | runs, no traffic    |
| Alloy                                           | runs                  | runs                |
| Ingot                                           | runs                  | stopped             |
| Piri                                            | runs                  | stopped             |
| Virtual IP                                      | held                  | not held            |
| Reconcile, seal-token renewal, pool health      | run                   | run                 |
| OpenBao snapshots, Postgres WAL archive, backup | run                   | stopped             |

### Postgres

B runs a synchronous standby of A's cluster, with the automatic fallback to asynchronous mode, as
designed by the disaster recovery work stream. We take that replication design and implement the
promotion process.

### OpenBao

A is the only Raft voter and B joins as a
[non-voter](https://openbao.org/docs/configuration/storage/raft/). A two-voter cluster would lose
quorum when either machine fails, so B stays out of the vote and A keeps working alone when B is
down.

Central mints one unseal token and one token role per machine, each bound to the address that
machine egresses from.

OpenBao listens on loopback only today. We need to add a TLS listener and a cluster address on the
private link.

### Ingot & Piri

Ingot, Piri, and any other single-writer services run on the active machine and are stopped on the
standby.

### Entry point for external HTTP clients

A virtual IP behind the provider's NAT is the entry point. The NAT forwards ports 80 and 443 to one
private address, and the active machine claims that address when it takes the role. The address is
never part of a machine's static network configuration.

### TLS Certificates

Each machine obtains and renews its own certificates for the same set of hostnames shared by both
nodes (Ingot, Piris). No private key leaves a machine, and a failover needs no certificate step.

The certificate authority validates a hostname by connecting to the entry point, which reaches only
the active machine. The active Caddy therefore forwards ACME HTTP-01 challenge requests it has no
answer for to its peer over the LAN.

### Other services

- **A service that observes or maintains its own host runs on both machines.**
  Alloy (with a label naming the machine), the reconcile timer, the seal-token
  renewal, the pool health report and the unit that loads the ZFS key.
- **A service with one writer follows the active role.** The OpenBao snapshot
  timer, and the Postgres WAL archive and base backup.

### Phase 2: 2+1 machines with automated failover

This phase keeps most of the Phase 1 layout and replaces a manual recovery process with an election
and automated switchover, using the third witness to handle split-brain situations.

The witness is a small machine that runs only an etcd member and an OpenBao voter.

The leader is the machine that holds the Postgres primary. OpenBao elects its own leader among the
three voters, which can be any of them.

### Layout

| Service                                 | Leader (A)       | Standby (B)         | Witness    |
| --------------------------------------- | ---------------- | ------------------- | ---------- |
| etcd                                    | member           | member              | member     |
| Patroni and Postgres                    | primary          | synchronous replica | none       |
| OpenBao                                 | Raft voter       | Raft voter          | Raft voter |
| Caddy                                   | serves           | runs, no traffic    | none       |
| Ingot                                   | runs             | stopped             | none       |
| Piri                                    | runs             | stopped             | none       |
| Virtual IP                              | held             | not held            | none       |
| OpenBao snapshot and base backup timers | enabled, run     | enabled, skipped    | none       |
| WAL archiving                           | archives         | does not archive    | none       |
| Alloy, reconcile, seal-token renewal    | run              | run                 | run        |
| Pool health                             | runs             | runs                | none       |
| Role agent                              | runs             | runs                | none       |
| Software watchdog                       | armed by Patroni | loaded, not armed   | none       |

### Postgres

[Patroni](https://patroni.readthedocs.io/en/latest/) runs on A and B and keeps
its state in an etcd cluster with one member on each of the three machines.

The primary holds a leader lease in etcd, with the timings set in Patroni's [dynamic
configuration](https://patroni.readthedocs.io/en/latest/dynamic_configuration.html). A primary that
cannot renew the lease demotes itself, and the standby takes the lease and promotes.

Patroni starts and signals the Postgres process itself, so it cannot run beside the stock Postgres
container. We build an image on the stock Postgres image that adds Patroni and WAL-G, and pin it by
digest like every other image.

### OpenBao

A, B and the witness are three Raft voters. The cluster keeps quorum when any one machine is lost
and elects a leader by itself. A standby forwards writes to the leader, so Ingot and the host
scripts keep using the OpenBao on their own machine whichever member leads.

### Ingot & Piri

Ingot, Piri and any other single-writer services must be running on the machine that holds the
Postgres primary and be stopped on the other. We implement this using a custom Role agent that
follows Patroni's view of which node is currently active.

### Entry point for external HTTP clients

The address follows the elected Postgres leader, read from the same signal as
the apps.

## Detection and triggers

The phases above describe how we switch over to the standby replica. This section proposes how we
learn that we need to execute that process.

### Detection today

A dead IST-1 alerts us after 25 to 31 minutes. The only alert for a machine that is gone comes from
the rule that fires when the appliance stops reporting, and that alert cannot say whether the
machine is dead.

Nothing probes the S3 endpoint from outside more often than once an hour.

No drive health, memory error count, temperature or fan reading leaves the host.

### New probes to build

1. Replicate the synthetic S3 request monitors we have in place for eu-west-1 and us-east-1 regions
   and configure them for IST-1 too. Tighten the checks: probe the S3 endpoint every minute, from
   three locations, and page when two of three fail for 2 minutes. That gives us an alert within 3
   to 5 minutes.

2. Make the stopped-reporting rule per machine, with a 5-minute window. A silent machine then pages
   in about 9 minutes, and the alert names the cause.

3. Collect the hardware signals the host already has: drive health, the per-device error counts of
   the pool, memory errors, temperatures, and the kernel's lines for out-of-memory kills.

See [Detection and triggers in detail](#detection-and-triggers-in-detail) in Appendix A for a
detailed proposal on how to interpret various signals to decide what steps to perform.

## Alternatives considered

### No acknowledged write lost in any failure

Strict synchronous replication with no fallback loses no acknowledged write even when the second
fault follows the first. The active machine then stops accepting writes whenever the standby is
missing, and resuming alone needs an operator's decision that the promotion logic can verify later.
We judged the record keeping this needs to be too much machinery for two machines, and accept the
loss window of a second fault.

### A coordination store at Central

An etcd cluster at Central would give two machines a third vote without a witness at the site. It
would add a stateful service at Central that every appliance depends on, and no failover could
happen while Central is unreachable.

### Certificates stored in OpenBao

Caddy can keep certificates in OpenBao through a storage plugin, so both machines would share one
certificate. In our runs, issuance through the non-voter failed in all six attempts, and Caddy exits
at start when OpenBao is unreachable. It would also tie the entry point's availability to OpenBao's.

### Pacemaker, Corosync and a quorum device

Pacemaker is the established cluster manager for two machines and a witness, and it would replace
more than the role agent. Corosync would decide membership on A and B, a quorum device on the
witness would give the third vote, and Pacemaker would promote Postgres, move the virtual IP and
start Piri and Ingot in a declared order. Patroni, etcd, the role agent and the program that moves
the virtual IP would all go.

We rejected it for these reasons:

- Its rule against promoting a stale standby is weaker, because it records which standby is in sync
  in the cluster database, with no record on the witness to resolve conflicts.

- Postgres and the apps would leave our deployment model. Postgres would run on the host from
  Ubuntu's package, without the digest pin and the compose limits, or in a container that Pacemaker
  launches itself. Ingot and Piri would need a wrapper agent of our own to stay in Compose.

- Pacemaker is more complex to operate.

Appendix A has the [full comparison](#pacemaker-compared-with-patroni-and-the-role-agent).

### Patroni callbacks to start and stop the apps

Patroni can run a command on a role change, but it ignores callback's failures, no callback runs
while Patroni hangs, and a callback inside the Postgres container cannot reach Docker on the host.

### Apps that reach the primary wherever it is

A multi-host connection string, a proxy or the virtual IP would let Ingot and Piri find the primary
from either machine. Such a route would hand a writable database to an app left running on the wrong
machine.

### Two OpenBao voters in Phase 1

Two voters need both machines for quorum, so losing either one stops every write. A voter and a
non-voter keep the active machine independent of the standby.

## Prior work

- [Appliance Layout and Disaster Recovery](./2026-10-appliance-layout-and-disaster-recovery.md)
- [Keep Piri's State in Postgres and Blob Store](./2026-10-piri-state-in-postgres.md)
- [Fil One Appliance Deployment Strategy](./2026-08-fil-one-appliance-deployment-strategy.md)
- [Regional security principles and key management deployment proposal](./2026-08-regional-security-and-key-management.md)
- [Forge Instances & Pilot Regions](./2026-09-forge-instances.md)

## Appendix A: Claude's report

### Hazards of two active machines

Only one machine may run Ingot and Piri. Two active machines working from diverged copies of the
database destroy data that the other one still references:

- **Ingot** runs release, expiry and multipart auto-abort tasks that ask Central to remove or abort
  blobs. The delegations they use stay valid for about 8 days. An Ingot left running on the old
  machine can remove blobs the new one references, and can destroy a multipart object completed on
  the new one (ingot@4f00840).
- **Ingot** assumes it is the only instance. A second Ingot started against the same database
  deletes the first one's open catalog segment.
- **Piri** deletes blobs from the shared bucket when an allocation expires in its own database, and
  sends chain transactions from the node's wallet. It has no guard against a second instance with
  the same identity (piri@a6ee009).
- **Postgres** on the old machine accepts commits alone once it has fallen back to asynchronous
  replication, so the two histories diverge.
- **OpenBao** on the old machine takes leadership back from the promoted standby when it restarts
  with its old Raft data (see [Measurements](#measurements)).

In the code paths we read, Ingot and Piri record a background task in Postgres before the task acts
on another service. The hazard therefore needs a Postgres that still accepts writes. In Phase 1 the
old machine's Postgres does. In Phase 2 Patroni demotes it, which is the main reason the automatic
failover can be safe.

Both phases keep Ingot and Piri stopped on the standby, and a machine that loses the active role
must stop them before the other machine starts them.

### Fencing a machine that stopped answering

Both phases fence a machine that stopped answering by powering it off through its management
controller. The design assumes that each machine's controller can be reached from the other machine,
which is not yet verified on IST-1 (see [The management controller](#the-management-controller)).

One question remains for the Phase 1 runbook: what to do when the controller does not answer. We
list the options under [Fencing an unresponsive machine in Phase
1](#fencing-an-unresponsive-machine-in-phase-1) and ask reviewers to weigh in. A machine that was
powered off does not come back as a second active machine: it boots without the active role, as
[Appendix B](#appendix-b-claudes-proposal-for-the-runtime-role-in-phase-1) describes.

### Guarantees and targets

#### Durability

A second fault during a degraded period can lose writes. When the standby has been missing for a set
time, the active machine falls back to asynchronous replication and keeps accepting writes, as
[sc-328](https://app.shortcut.com/filone/story/328) specifies. If the active machine then dies
before the standby has caught up, the standby lacks the writes committed in between. The fallback
alerts, so an operator knows before promoting that the standby may be behind, and the WAL archive
holds those writes up to its own lag of 60 seconds plus upload time.

An S3 write is acknowledged when Ingot has sent its complete response. For `CompleteMultipartUpload`
that is the final XML body: Ingot sends the 200 status line before the commit to keep the connection
alive (ingot@4f00840).

#### Recovery time

S3 availability sets the targets: under 15 minutes for the manual failover and under 2 minutes for
the automatic one. We measure both in drills.

The 15 minutes run from the operator starting the failover to S3 serving again, and include the
fence of the old machine. They exclude the time from the alert to the operator starting. The fence
takes seconds while the old machine's management controller answers. When the controller is silent,
the fence has no time bound until the [open question](#fencing-an-unresponsive-machine-in-phase-1)
is settled, and the 15-minute target covers only a machine whose controller answers.

### Failure scenarios

The times below are estimates, and none has been measured.

In Phase 1 S3 is down for 9 to 18 minutes after the loss of the active machine: 3 to 5 minutes until
the alert, 5 to 10 for the operator to connect and decide (see [Phase 1: the operator's
decision](#phase-1-the-operators-decision)), and 1 to 3 for the failover scripts, which the operator
runs in sequence while checking their progress and reports. Fencing A adds a few seconds while its
controller answers. When the controller is silent, the time is
[open](#fencing-an-unresponsive-machine-in-phase-1).

In Phase 2 S3 is down for about 45 seconds while the old leader's controller answers and 70-75
seconds when it is silent (see [The role agent](#the-role-agent)).

#### One machine lost with its data

The machine's drives are gone, or the whole machine is. It comes back only as new hardware.

**Phase 1.**

- **The active machine.** S3 is down until B serves. A machine whose data pool failed still answers
  on its controller and often over SSH. The operator treats it as dead (see [What moves the
  role](#what-moves-the-role)), powers it off and fails over. A machine destroyed with its board has
  a silent controller, and the case falls to the [open
  question](#fencing-an-unresponsive-machine-in-phase-1). No acknowledged write is lost when B was
  in sync. When the fallback alert had fired, B lacks the writes committed since then, and the
  operator chooses between promoting at once and replaying the WAL archive first (see [Promoting
  Postgres](#promoting-postgres)).
- **The standby.** S3 keeps serving from A. Commits stall for the watcher's set time, then A falls
  back to asynchronous replication and alerts. From then on A holds the only copy of the writes not
  yet in the archive, as a single machine does. The operator drops B's replication slot on A, so
  that A stops keeping WAL for it, and removes B from OpenBao's Raft configuration with `bao
  operator raft remove-peer`.
- **The replacement** joins as the standby from empty disks, with the steps under [Rejoining the old
  active machine](#rejoining-the-old-active-machine): its OpenBao joins as a non-voter and its
  Postgres is built from the primary. It needs its own unseal token and token role from Central, and
  each machine needs credentials for the other's controller. If it egresses from a new address,
  everything Central binds to the address follows (see [Central changes](#central-changes)). It
  obtains its own certificates through the active machine's forward.

**Phase 2.**

- **The leader.** Patroni fails over when the lease runs out, and S3 serves from B after 45 seconds,
  or 70-75 seconds with a silent controller. etcd and OpenBao keep their quorum on B and the
  witness. Patroni removes the lost member from its synchronous record, and B continues as a primary
  without a standby.
- **The standby.** Commits block until the primary sees that the standby is gone and Patroni's next
  pass releases it, and then the primary continues alone. A machine that lost power closes no
  connection, so the stall can last as long as Postgres's `wal_sender_timeout`, 60 seconds by
  default. We have not measured it. etcd and OpenBao keep their quorum on A and the witness.
- **The witness.** Nothing moves. etcd and OpenBao keep their quorum on A and B.
- **The window until the replacement joins.** The site runs on two of three members. Losing either
  of them ends etcd's quorum, Patroni demotes a leader that cannot renew its lease, and S3 stops
  until a person intervenes. Phase 1 has no such dependency: its active machine serves alone once it
  has lost the standby.
- **The replacement** takes the lost member's place. etcd's documented order is to [remove the
  failed member, then add the new
  one](https://etcd.io/docs/v3.6/op-guide/runtime-configuration/#replace-a-failed-machine), which
  starts with `initial-cluster-state` set to `existing`. OpenBao removes the lost node with
  [`remove-peer`](https://openbao.org/docs/commands/operator/raft/#remove-peer), and the new machine
  joins as a voter. A new A or B starts Patroni on an empty data directory, and Patroni [builds the
  replica](https://patroni.readthedocs.io/en/latest/replica_bootstrap.html) with `pg_basebackup`
  from the leader. The steps at Central and for the controllers are those of Phase 1.

#### One machine down for a while

The machine returns with its data: after a crash and a reboot, a power cut, or maintenance such as
OS updates. We propose that maintenance takes one machine at a time and moves to the next only when
the returned machine is back in sync and its readiness check passes.

**Phase 1.**

- **The standby.** S3 keeps serving. Commits stall for the watcher's set time and then continue in
  asynchronous mode. We propose that the maintenance script switches the primary to asynchronous
  mode before it stops B, which avoids the stall. When B returns, its Postgres streams the missed
  WAL from its replication slot, and the watcher restores synchronous mode once B has caught up. A
  standby that fell past `max_slot_wal_keep_size` is rebuilt from the primary or replays the
  archive, as the disaster recovery RFC describes. OpenBao on B catches up from the leader by
  itself. The readiness check reports whether B runs the same commit as A, and a deploy that ran
  while B was down has to run on B as well. A machine that was off for more than 72 hours needs a
  new unseal token from Central.
- **The active machine, unplanned.** S3 is down until A returns or B takes over. An A that returns
  before the promotion is still the primary. It boots without the active role, asks B's OpenBao
  whether B was promoted and takes the active role back on its first reconcile pass (see [Asking the
  peer](#asking-the-peer)). B streams again and no write is lost. If B does not answer, A stays idle
  until B answers or an operator runs `resume`. When the operator knows that A is rebooting, waiting
  can be shorter than the failover. Once B is promoted, A must not come back as a second active
  machine. The operator powered it off as part of the fence, and an A that is powered on later finds
  B promoted and stays idle until it is rebuilt.
- **The active machine, planned.** The operator runs a [planned switchover](#planned-switchover) to
  B first, which loses no write. A returns as the standby, and the roles stay swapped.

**Phase 2.**

- **The standby.** S3 keeps serving. A standby that shuts down cleanly tells the primary to release
  it, so commits do not stall. One that crashes blocks commits until Patroni's next pass
  ([replication modes](https://patroni.readthedocs.io/en/latest/replication_modes.html)). When it
  returns, Patroni starts its Postgres as a replica, which catches up from its replication slot and
  becomes the synchronous standby again. Its etcd member and OpenBao voter catch up by themselves.
  Maintenance on the standby needs no switchover. While the standby is down, losing the witness
  stops S3.
- **The slot of a stopped standby.** Patroni keeps it for
  [`member_slots_ttl`](https://patroni.readthedocs.io/en/latest/dynamic_configuration.html), 30
  minutes by default. We propose to set it to cover the longest planned maintenance, within the WAL
  the primary's disk can hold. A standby that was away longer is rebuilt with `patronictl reinit`.
- **The leader, unplanned.** A reboot outlasts the 30-second lease, so Patroni fails over as for a
  lost leader. A break shorter than the lease moves nothing. When the old leader returns, its
  Patroni finds B holding the lock and starts Postgres as a replica, and the role agent starts
  nothing. Its timeline has diverged from B's, and it rejoins as described under [Rejoining the old
  leader in Phase 2](#rejoining-the-old-leader-in-phase-2). Its OpenBao rejoins the cluster with its
  old Raft data. We measured only the two-member case, in which the returning member took the
  leadership back (see [Measurements](#measurements)), and expect the two other voters to prevent
  that with three.
- **The leader while the standby is out of sync.** Patroni promotes no stale standby, and S3 stays
  down. When the old leader returns, Patroni promotes it again by itself.
- **The leader, planned.** The operator's script puts the old leader's role agent on hold, stops the
  apps once Piri reports a safe moment, asks Patroni for a switchover, and the old leader returns
  from maintenance as the standby. A platform deploy that recreates the Postgres container on the
  leader also needs a switchover first (see [Packaging Patroni](#packaging-patroni)).
- **The witness.** Nothing moves while A and B are up. While the witness is down, losing A or B
  stops S3, as in the window before a replacement joins. Maintenance on the witness therefore waits
  until A and B are in sync.

#### A partition between the machines

A and B lose the private link between them, and each keeps its own uplink.

**Phase 1.** S3 keeps serving from A, and no role changes (see [the operator's
decision](#phase-1-the-operators-decision)).

- **Replication.** A falls back to asynchronous mode after the watcher's set time and alerts, and B
  falls behind. If A is lost before the link returns, B is a stale standby, and the operator chooses
  as described under [What moves the role](#what-moves-the-role).
- **OpenBao on B** has no leader. It keeps serving transit operations and KV reads, and token
  renewals fail. The repair has the 72 hours of the tokens' period before B's tokens expire.
- **Certificates.** A cannot forward ACME challenges to B, so B's certificate renewals fail until
  the link returns.
- **Readiness.** B's readiness check fails, and its alert fires after an hour.
- **The operator's view.** From B, A looks dead. When A's controller sits on a network that goes
  through the same link, it does not answer from B either. The public endpoint and the management
  path still show A serving, and the decision table therefore keeps B from being promoted.

**Phase 2.** The witness adds three more shapes of the partition. Each takes the role where the etcd
majority is.

- **A cut off from B and the witness.** A cannot renew its lease, Patroni demotes it after about 20
  seconds, and the role agent kills its apps. B and the witness hold the quorum, and B promotes. B's
  fence step finds A's Patroni silent and powers A off when A's controller answers on a network B
  still reaches. This is the first row of the table under [The role agent](#the-role-agent). The
  program that holds the virtual IP has to release it on A when Patroni there stops reporting a
  primary, or both machines answer ARP for the address.
- **A and B cut off from each other, both reaching the witness.** etcd keeps its quorum through the
  witness, and A keeps renewing its lease, so nothing fails over. B stops replicating, Patroni drops
  it from the synchronous record after the same stall as for a lost standby, and A continues alone
  with the same alerts as in Phase 1. B cannot take the lock while A holds it. This rests on two
  points we have inferred and not tested: etcd's
  [pre-vote](https://etcd.io/docs/v3.6/op-guide/configuration/#clustering), on by default, keeps a
  member that lost the leader from forcing an election the others do not need, and Patroni on each
  machine reaches etcd through the witness's member when its own cannot.
- **B cut off from A and the witness.** A and the witness hold the quorum, and A continues alone.
  B's Patroni cannot read etcd, the role agent treats that as not primary, and B starts nothing.
- **The witness cut off.** A and B hold the quorum, and nothing changes. A second fault during the
  partition behaves as with the witness down.

#### Gray failure

The machine is slow or degraded and still passes its health checks: a degraded pool, CPU throttled
by heat, I/O stalls, memory errors the machine survives. Today none of these signals leaves the
host, and Ingot's health check is static (see [Ingot changes](#ingot-changes)). The hardware signals
under [New probes to build](#new-probes-to-build) catch faults of the hardware. We propose two more
probes for slowness that has no hardware signal behind it: the outside probe records its latency as
well as its result, and a Postgres write probe on a reserved connection measures commit latency,
next to the kernel's I/O pressure.

**A gray active machine.**

- **Phase 1.** A fault of the hardware stays with the machine, and a planned switchover moves S3 off
  it. [What moves the role](#what-moves-the-role) sets the deadlines: within a day for a degraded
  pool, within the hour for a memory error or another hardware fault. Slowness that comes from the
  load, a query or a release follows the role, because B runs the same images on the same data. When
  no hardware signal explains the slowness, a planned switchover tells the two causes apart and
  loses no write. Slowness that follows the role is repaired in place.
- **Phase 2.** A slow leader still renews its lease, so Patroni does not act on slowness. A person
  gets the same page and runs the same switchover as in Phase 1. A stall that keeps Patroni from
  renewing the lease for 30 seconds ends as a failover: Patroni demotes the leader or the watchdog
  resets it, and B takes over as for a lost leader. Whether a hardware signal should start a
  switchover by itself is [open](#hardware-signals-and-automatic-switchover).

**A gray standby.**

- **A slow standby slows every write on the active machine**, because each commit waits for it. The
  Phase 1 watcher drops to asynchronous mode only when the standby is gone. Patroni's documented
  rule keeps a connected standby in its synchronous record, and we infer that it stays there however
  slow it is. Its `maximum_lag_on_syncnode` can drop a lagging one, is off by default, and we have
  not tested it with a single standby.
- **Detection.** The write probe on the active machine shows the commit latency, and
  `pg_stat_replication` shows the standby's lag. We propose an alert on each.
- **Response.** We propose that the operator releases the standby from synchronous replication and
  repairs it: in Phase 1 by switching the primary to asynchronous mode, in Phase 2 by setting
  Patroni's `nosync` tag on the standby. The window in which a second fault loses writes opens, and
  its alert fires as when the standby is missing.
- **A degraded pool on the standby** fails its readiness check, and the alert fires after an hour.
  The standby is repaired, and no role changes. In Phase 2 the role agent starts no switchover
  toward it (see [Phase 2: guard rails](#phase-2-guard-rails)).

**A gray witness.** etcd and OpenBao commit with two of three members, so a slow witness slows
nothing while A and B answer. A witness whose disk stalls while it leads etcd slows every etcd
write. If a lease renewal takes longer than Patroni's `retry_timeout`, 10 seconds by default,
Patroni demotes a healthy leader. We propose alerts on etcd's disk sync time and on its leader
changes. This is inferred from etcd's and Patroni's documentation and not tested.

### Phase 1 in detail

#### One active role

The Postgres primary, the OpenBao voter, the virtual IP, Ingot and Piri move together as one role.
Ingot and Piri talk only to the Postgres and the OpenBao on their own machine, so no service needs
to discover where the primary is.

#### Promoting Postgres

B runs a synchronous standby of A's cluster, with the automatic fallback to asynchronous mode that
[sc-328](https://app.shortcut.com/filone/story/328) specifies. We take the replication design from
that ticket unchanged and add the promotion:

- The promotion script records B's last received and last replayed WAL positions and the time of its
  last replayed transaction, then promotes B.
- B knows only what it received. Whether A committed alone before it died shows in the fallback
  alert. When the alert fired, the operator chooses between promoting at once and first replaying
  the WAL archive past B's position, which is the slower path the disaster recovery RFC describes.
- A promoted standby [does not archive WAL it did not generate
  itself](https://www.postgresql.org/docs/18/warm-standby.html#CONTINUOUS-ARCHIVING-IN-STANDBY). The
  segments A had finished and not yet uploaded never reach the archive, so the archive has a hole at
  every unplanned promotion. How we close it is [open](#the-wal-archive-after-a-promotion).
- A promoted B has no standby, so the script clears `synchronous_standby_names`. The watcher from
  sc-328, which switches the primary between synchronous and asynchronous mode, restores the setting
  once the rebuilt A has caught up.

#### OpenBao on the standby

B's OpenBao is a non-voter until a script promotes it.

- **While A is up**, B serves transit operations and KV reads from its own copy and forwards writes
  to A.
- **After A is lost**, B keeps serving transit operations and KV reads with no leader. Token
  renewals and every other write fail on B until it is promoted. The node's tokens have a 72-hour
  period, which is the deadline for the promotion.
- **An unplanned promotion** uses OpenBao's [`peers.json`
  recovery](https://openbao.org/docs/concepts/integrated-storage/). The script writes a file naming
  B as the only voter and restarts B:

  ```json
  [{ "id": "<node id of B>", "address": "<Raft address of B>", "non_voter": false }]
  ```

  The id and address must match B's live Raft configuration exactly, and the file must be readable
  by the `openbao` user. A wrong id fails silently and leaves B a standby that cannot write. An
  unreadable file leaves B sealed. The script takes both values from a record checked while A was
  up, and verifies with `bao operator raft list-peers` that B is leader and voter afterwards.

  The promoted B keeps only the writes it had received. A commits an OpenBao write with its own
  vote, so a write A acknowledged just before it died can be missing on B, and OpenBao [warns that
  this recovery can lose data](https://openbao.org/docs/concepts/integrated-storage/#quorum-lost).
  Ingot's encrypt and decrypt calls write nothing to OpenBao's store, which is why they succeed on B
  with no leader (see [Measurements](#measurements)). Piri does not call OpenBao. The writes we
  found on a running site are token renewals, which reconcile repeats, and an operator's changes: a
  secret, a token, or a new version of the region key that wraps Ingot's object keys. A lost key
  version is the one that loses data, because objects wrapped under it have their rows on B and B
  cannot unwrap them. An operator's change to OpenBao counts as done only once B shows it, and the
  region key is rotated only while Ingot is stopped, with Ingot started again once B serves the new
  version. Each rotation is then a planned S3 outage of a few minutes. Phase 2 has no such loss,
  because a write commits on two of three voters.

- **A planned switchover** uses `raft promote` for B, `step-down` on A and `raft demote` for A. The
  script waits until B is listed as a voter before the step-down. Otherwise A is still the only
  voter and regains leadership.

#### Ingot on the standby

Ingot runs on the active machine and is stopped on the standby. What follows is read from Ingot at
4f00840, and its recovery at 3942598.

- **What it keeps.** Its durable state is in Postgres and in the blobs Piri stores, and both survive
  the loss of A. Its data directory holds a cache and catalog segments, and nothing in it has to
  reach B.
- **What the standby holds.** The image, pulled, and the configuration and keys, which the deploy
  renders from OpenBao. Ingot never writes its own configuration. Both machines render the same
  identity and hostname, so Central sees one Ingot.
- **Its first start on B.** Ingot runs its migrations when it starts, so it starts only after
  Postgres is promoted. The promotion empties its data directory first (see [Local state of Ingot
  and Piri](#local-state-of-ingot-and-piri)). Ingot then rebuilds the unshipped part of its catalog
  from the journal in Postgres. The cache starts empty and refills from new writes, so reads of
  older objects go to Piri. Ingot picks up the background tasks A had claimed once their 30-second
  leases lapse.
- **Requests in flight.** A `PutObject` is acknowledged after Piri has the bytes and Postgres has
  committed, so an acknowledged object is on B. A request that got no answer may or may not have
  committed, and the client retries it. A multipart upload continues on B with the parts already
  acknowledged.
- **OpenBao.** Ingot wraps object keys through the transit engine of the OpenBao on its own machine.
  The promotion makes B's OpenBao the leader before Ingot starts. Reconcile renews the token Ingot
  uses.
- **A catalog detail.** Ingot keeps its authority to ship a bucket's segments in memory and takes it
  from the bucket's latest write. After any start it ships a bucket's waiting segments at that
  bucket's next write.

#### Piri on the standby

Piri runs on the active machine and is stopped on the standby. What follows is read from Piri at
a6ee009 and measured in a lab (see [Measurements](#measurements)). It applies to a site with a
single Piri on the appliance host.

- **What it keeps.** Its records, its task queue and the wallet key are in Postgres. Its blobs are
  on the site's S3-compatible storage, which both machines reach. Both survive the loss of A.
- **What is local.** `piri-config.toml`, which `piri init` writes and the deploy does not render,
  and a keystore that init fills from the wallet key. B's data directory is empty until Piri first
  starts there. A machine that was active before still holds these files, and the promotion deletes
  the configuration so that init runs again (see [Local state of Ingot and
  Piri](#local-state-of-ingot-and-piri)).
- **What the standby holds.** The image, pulled, an empty data directory, and the identity key,
  wallet key and storage credentials, which the deploy renders from OpenBao.
- **Its first start on B.** The entrypoint runs `piri init` on the empty directory. Init finds the
  provider registered on chain, reads the proof set from Postgres, registers with Central and writes
  the configuration. It sends no transaction and took a third of a second in the lab. It needs the
  chain RPC and Central's registrar, which is why the failover script checks both first.
- **One node to everyone else.** B starts with the same identity, wallet and proof set, so Central
  and the chain see the node they knew. Piri names its task worker after its identity, so B resumes
  the tasks A had claimed.
- **The trap.** Init reads the proof set from Postgres only. Started against an empty database, it
  creates a second proof set on chain and pays for it. Piri must therefore never start on B before
  Postgres is promoted, and the guard under [Prerequisites](#prerequisites) removes the trap.
- **Proofs.** A restart at the wrong moment can cost Piri a proof. The node's deploys wait for a
  safe moment before they restart Piri, for up to 45 minutes, and a planned switchover does the same
  before it stops Piri on A. An unplanned failover cannot wait. We have not measured how long Piri
  may stay down before it misses a proof.

#### The virtual IP on IST-1

The IST-1 provider has confirmed the virtual IP. A and B sit on the same layer 2 network, the NAT
forwards ports 80 and 443 to the virtual address, and the address moves between the machines by ARP.
The provider runs no API for the move: the machine that takes the role claims the address on its own
interface.

#### DNS fallback for the entry point

A site whose provider cannot support a virtual IP falls back to a DNS repoint: a pull request in the
infrastructure repository changes the node's A records to the second machine's public address. The
records' TTL drops from 300 to 60 seconds. This path needs a second public address and adds the time
to merge and apply the change, plus the TTL, to every failover. IST-1 does not need it.

#### Forwarding ACME challenges

The certificate authority validates a hostname by connecting to the entry point, which reaches only
the active machine. The active Caddy therefore forwards ACME HTTP-01 challenge requests it has no
answer for to its peer over the LAN. Caddy's own challenge handler runs before the site's routes and
passes on a token it does not know, so an explicit `http://` site block receives the request:

```caddyfile
(acme_peer) {
	@peer_challenge {
		path /.well-known/acme-challenge/*
		not header X-Filone-Acme-Forwarded *
	}
	handle @peer_challenge {
		reverse_proxy {$CADDY_PEER_ADDR}:80 {
			header_up X-Filone-Acme-Forwarded 1
		}
	}
	handle {
		redir https://{host}{uri} 308
	}
}

http://{$PIRI_HOSTNAME}, http://{$INGOT_HOSTNAME} {
	import acme_peer
}
```

The header stops a request from bouncing between the two machines. The TLS-ALPN-01 challenge cannot
be forwarded this way, so each `https://` site disables it:

```caddyfile
tls {
	issuer acme {
		disable_tlsalpn_challenge
	}
}
```

Port 80 must be open between the two machines on the private link.

#### Reconcile on a standby

Reconcile and the deploy scripts read the active role at run time, as [Appendix
B](#appendix-b-claudes-proposal-for-the-runtime-role-in-phase-1) describes. On a machine without the
active role, reconcile starts no app container and creates no app database. On a machine that was
active and rebooted, it asks the peer and takes the active role back when the peer was not promoted.
It does the same on a B whose promotion stopped after Postgres was promoted.

#### Unplanned failover

An operator runs these steps on B after deciding that A is lost.

1. **Fence A.** The operator powers A off from B through A's management controller and reads back
   that the power is off. What to do when the controller does not answer is the [open
   question](#fencing-an-unresponsive-machine-in-phase-1).
2. **Promote OpenBao** on B with `peers.json`. From this step B's OpenBao answers as the leader,
   which keeps an A that boots later from taking the active role back (see [Asking the
   peer](#asking-the-peer)).
3. **Promote Postgres** on B, as described under [Promoting Postgres](#promoting-postgres). The
   script first cleans the state B kept from an earlier term (see [Local state of Ingot and
   Piri](#local-state-of-ingot-and-piri)). The cleanup cannot wait for a later step, because from
   this step B's disk is that of an active machine.
4. **Take the active role** on B by starting `filone-active.target`. This opens the gate for the
   apps, and the single-writer services run from their next timer.
5. **Claim the virtual IP**, or merge the DNS change.
6. **Start Piri, then Ingot.** The script first checks that the chain RPC and Central's registrar
   answer, because Piri's first start on B runs `piri init`, which needs both.

The script holds the deploy lock from its first step and is safe to run again from any step.

The fence command runs the packaged
[`fence_ipmilan`](https://github.com/ClusterLabs/fence-agents/blob/v4.17.0/agents/ipmilan/fence_ipmilan.py)
agent with its `off` action. The agent sends the power-off and reads the power state once a second
until it says off. The command never powers A on again. An A that is powered on later boots without
the active role and stays idle (see [A machine that boots](#a-machine-that-boots)).

[Ingot on the standby](#ingot-on-the-standby) and [Piri on the standby](#piri-on-the-standby)
describe what each does on its first start on B.

#### Planned switchover

1. Check that B is A's synchronous standby and is streaming. The script refuses the switchover
   otherwise, because a clean shutdown [sends the remaining WAL only to standbys that are
   connected](https://www.postgresql.org/docs/18/warm-standby.html#SYNCHRONOUS-REPLICATION).
2. Stop Ingot and Piri on A, once Piri reports that a restart will not cost a proof.
3. Move OpenBao leadership to B with promote, step-down and demote. A records that its store is a
   non-voter, so A's own disk says that it gave up the active role.
4. Release the active role on A. The release shuts down A's Postgres cleanly and closes A's gates.
   From this step A cannot start its Postgres or its apps again: its target is inactive, and the
   claim refuses on a disk that records a non-voter. The script then starts A's OpenBao again as a
   non-voter (see [Gate files](#gate-files)).
5. Promote Postgres on B, after cleaning the state B kept from an earlier term. The script promotes
   B only once B's received WAL position (`pg_last_wal_receive_lsn`) has reached A's shutdown
   checkpoint, which `pg_controldata` reports on A. If B falls short, the script rolls back: it
   moves OpenBao leadership back to A, takes the active role on A again and stops. It rolls back
   only while B's cluster still holds `standby.signal`. Once Postgres has removed that file, the
   script only goes forward.
6. Take the active role on B.
7. Move the virtual IP, or merge the DNS change.
8. Start Piri and Ingot on B.
9. Restart A's Postgres as a standby of B. Its gate opens once the cluster holds `standby.signal`.

A gives up the active role before B's Postgres is promoted. A script that dies at any step therefore
leaves at most one machine that can take the active role (see [OpenBao is promoted
first](#openbao-is-promoted-first)).

We have not rehearsed this sequence. Step 9 in particular may need a rebuild of A's Postgres from B.

#### Rejoining the old active machine

Nothing fails back automatically. A fenced A that is powered on again boots without the active role.
Its disk shows that it was active, so it stays idle: it starts no Postgres, no OpenBao and no apps,
and B's OpenBao answers its question as the leader (see [A machine that
boots](#a-machine-that-boots)). An operator rebuilds it as the standby:

1. Move A's old OpenBao store aside and join B as a non-voter (see [Joining and rejoining
   OpenBao](#joining-and-rejoining-openbao)).
2. Rebuild A's Postgres from B and attach it as the synchronous standby. The rebuilt cluster holds
   `standby.signal`, on which the script opens Postgres's gate and starts it (see [Gate
   files](#gate-files)).

Ingot and Piri stay stopped on A, which does not have the active role.

A machine that was off for more than 72 hours also needs a new unseal token from Central.

### Optional follow-up: the import service on IST-1

IST-1 runs one more service while a migration lasts: the import service, with a host firewall for
its port and a site-to-site VPN to Central, through which it reaches its ledger in Central's
database. Nothing else on the node uses the VPN.

The proposal leaves the service out of scope. Imports then stop when the active role moves, until an
operator sets up the service and its VPN on the new active machine. S3 service is unaffected. The
step described here is optional and can follow Phase 1. It keeps the service prepared on the standby
and adds it to the failover procedures. It applies to IST-1 only, because no other site runs the
service or has the VPN. Phase 2 assumes that the service has left the node.

With this step the standby holds the service ready and stopped.

- **The import service.** Its image is pulled, its secrets are rendered and its container is
  created. A standby never starts it. Every apps deploy [starts
  it](https://github.com/fil-forge/infra-nodes/blob/a36bd8d90bc41db004a2b236039a4996ba8108bd/scripts/host/deploy-apps.sh#L349-L354)
  today, so the deploy scripts apply the machine role to it as they do to Ingot and Piri.
- **The firewall.** The table that guards the service's port is loaded from the standby's own copy
  of the client list. That list is a host file outside git and OpenBao, so an operator keeps the two
  copies equal.
- **No VPN.** The standby has none. Central defines one connection for the site, and two daemons
  behind one public address would compete for its tunnels. An operator sets the VPN up on B after a
  failover.

The procedures gain these steps.

- **Fence.** Powering A off stops the import service and A's VPN. Both have to stay off when A boots
  again. The service's ledger is at Central and stays writable from a machine that has lost the
  role, so stopping the service is what fences it.
- **Unplanned failover.** Once Ingot is healthy on B, the operator sets up the VPN on B, checks that
  a tunnel is up and starts the import service. If the fallback alert had fired before A was lost,
  the operator first checks that the accounts imported since then name only data B's Ingot holds.
- **Planned switchover.** The import service stops on A before Ingot does, and A's VPN stops before
  the operator sets up B's.
- **Rejoin.** The import service stays stopped on A, and A's VPN is removed.

Until an operator has run these steps, imports stay stopped. An import in flight needs no cleanup,
because its client sends it again.

Two more questions go to the provider with the ones under [Questions for the IST-1
provider](#questions-for-the-ist-1-provider): whether the NAT can forward TCP 8080, the service's
port, to the same private address as 80 and 443 with the rule that admits the service's clients, and
which public address B's outbound traffic leaves from. The VPN works from B without a change at
Central only if that address is A's. The DNS fallback does not move the service, whose clients dial
an address.

### Phase 2 in detail

#### Moving from Phase 1

A site moves from Phase 1 to Phase 2 in place. Patroni can [take over an existing
cluster](https://patroni.readthedocs.io/en/latest/existing_data.html), which is how a Phase 1 site
keeps its primary and replica. OpenBao promotes B to a voter and joins the witness as a third. With
three voters the cluster elects a leader by itself, so Phase 2 has no `peers.json` step.

#### The witness

A small third machine sits at the site in its own failure domain. It runs an etcd member and an
OpenBao voter, and no Postgres, Ingot or Piri.

The witness holds a full copy of OpenBao's store, so we trust it like A and B and give it the same
access controls. It needs its own unseal token from Central.

#### Replication and the watchdog

Patroni also manages synchronous replication and arms a watchdog.

- **Replication.** Patroni's
  [`synchronous_mode`](https://patroni.readthedocs.io/en/latest/replication_modes.html) replaces
  sc-328's watcher. Patroni records the current synchronous standby in etcd and never promotes a
  standby that is not recorded there. When the standby is missing, commits block until Patroni's
  next pass removes it from the record, and the primary then continues alone. The durability rule is
  the same as in Phase 1, and a stale standby cannot be elected.
- **Watchdog.** Patroni arms the Linux software
  [watchdog](https://patroni.readthedocs.io/en/latest/watchdog.html) (softdog) before it promotes
  Postgres. A machine whose Patroni stops sending heartbeats is reset, and Patroni's timings leave a
  safety margin between the reset and the expiry of the lease. We require the watchdog on both
  machines. A hardware watchdog, from the chipset or the management controller, would also cover a
  hung kernel (see [The management controller](#the-management-controller)).

#### Rejoining the old leader in Phase 2

After an unplanned failover the old leader's timeline has diverged from the new leader's, and its
Postgres cannot follow until it is rewound or rebuilt. We propose to enable two Patroni settings,
both off by default:

- [`use_pg_rewind`](https://patroni.readthedocs.io/en/latest/yaml_configuration.html). On its first
  start after the fence, the old leader runs crash recovery and rewinds to the new leader's timeline
  with pg_rewind, which copies only the blocks changed since the split.
- `remove_data_directory_on_rewind_failure`. When a rewind against a healthy leader fails, Patroni
  empties the data directory and rebuilds the old leader from the new one with `pg_basebackup`, and
  we alert on it. PostgreSQL considers a data directory left by a failed rewind unrecoverable, so
  waiting for an operator gains nothing and leaves the new leader longer without a synchronous
  standby. On IST-1 the rebuild copies about 10 GiB over the private link.

pg_rewind needs three things:

- **Data checksums or `wal_log_hints`.** IST-1's cluster has data checksums on, and Patroni starts
  Postgres with `wal_log_hints` on by default.
- **A rewind role** with the four function grants listed in the [pg_rewind
  documentation](https://www.postgresql.org/docs/18/app-pgrewind.html), allowed a normal connection
  from the peer. Patroni creates the role only when it initialises a cluster, so for a site moved
  from Phase 1 we create it by hand.
- **The old leader's own WAL** back to the last checkpoint before the split. A checkpoint during the
  30-second lease can already have recycled it, and the appliance cannot read the WAL archive. IST-1
  writes about 10 GiB of WAL a day on average. Two readings put a busy period, such as an import, at
  an estimated 1.5 to 6 MiB/s, when the rewind can need about 0.7 GiB. We propose a `wal_keep_size`
  of 2 GB on both machines.

The rewind discards what the old leader wrote after the split. Synchronous mode promotes no standby
that lacks a commit the old leader acknowledged, so after an automatic failover that is work no
client saw committed. One exception is a transaction whose wait for the standby is cancelled, which
becomes visible to other sessions without being replicated. Only a cancel request or a terminate
ends that wait. A dropped connection or a timeout does not. The failover procedure cancels no
backend, and the operations runbook warns against cancelling or terminating one whose wait event is
`SyncRep`. Ingot's Postgres driver does send a cancel request when Ingot's own deadline passes, and
Ingot flushes egress counts with a deadline of 5 seconds, so during a replication stall Ingot can
report egress to Hilt that a rewind then removes from Postgres. A write returns only once the
standby holds every earlier commit, so a task that commits a claim before it reads never acts on
such a row. Ingot's task handlers and Piri's Curio tasks start with such a claim. Piri's IPNI
publish task reads only rows stamped in the transaction that created it. Piri's removal sweep, its
reaper of discarded uploads and its upload handler delete blob bytes after reading rows that no
claim covers, so each commits a write first
([fil-forge/piri#271](https://github.com/fil-forge/piri/pull/271)). A failover that an operator
forces to a standby out of sync does discard commits, and its runbook snapshots the old leader's
`control/postgres` dataset before its Patroni starts. None of this has been run.

#### The entry point in Phase 2

Phase 2 requires the virtual IP, because a DNS change cannot meet the 2-minute target. Which program
moves the address is [open](#phase-2-details).

#### The role agent

Ingot, Piri and the single-writer services have to run on the machine that holds the Postgres
primary and be stopped on the other. A role agent that follows Patroni does this. We compared it
with Pacemaker and with Patroni's callbacks (see [Alternatives in detail](#alternatives-in-detail)).

The role agent is a small host service on A and B. It asks the local Patroni [REST
API](https://patroni.readthedocs.io/en/latest/rest_api.html) once a second whether this machine is
the primary, with a 1-second timeout on the request, and starts or stops Ingot and Piri to match.
Every poll reads the current state, so a missed poll or a restarted agent corrects itself a second
later. The agent runs as a systemd service with `Type=notify`, `WatchdogSec=5s` and
`Restart=always`, and sends the watchdog keep-alive from its poll loop after each poll, so that
systemd also restarts an agent that hangs without exiting.

The poll loop never waits on an action. It starts the kill or the power-off in the background with a
deadline, keeps polling and sending keep-alives while the action runs, and acts on the deadline
itself: the reboot after 10 seconds for the kill, the start of the apps after 35 seconds for the
power-off. A slow Docker or management controller therefore does not trip the watchdog, and a hung
loop still does. With a short
[`TimeoutAbortSec=`](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html#TimeoutAbortSec=),
systemd kills a hung agent without waiting out the default stop timeout of 90 seconds.

- **Stop.** When `GET /primary` returns 503, or fails to answer three times in a row, the agent
  kills the app containers. If Docker does not confirm within 10 seconds that they are gone, the
  agent reboots the machine through the kernel's sysrq trigger, which does not wait on systemd or
  Docker.
- **Start.** When `/primary` has reported a running primary for 35 seconds, the agent starts Piri
  and then Ingot, from containers that reconcile has already created on the standby.
- **Fence.** When the agent sees its machine change from standby to running primary, it asks the old
  leader's Patroni over the private link. If it gets no answer, it powers the old leader off through
  its management controller, with the packaged
  [`fence_ipmilan`](https://github.com/ClusterLabs/fence-agents/blob/v4.17.0/agents/ipmilan/fence_ipmilan.py)
  agent. Once the power state reads off, the agent starts the apps without waiting out the delay,
  and then powers the old leader on again. The old leader returns as the standby once its Postgres
  has rejoined B's timeline, as described under [Rejoining the old leader in Phase
  2](#rejoining-the-old-leader-in-phase-2). If the controller has not confirmed by the end of the 35
  seconds, the apps start as above. An old leader whose Patroni answers is not powered off.
- **Planned switchover.** The operator's script first puts the old leader's agent on hold. A held
  agent starts nothing, so it does not restart the apps the script then stops, and it still kills
  them on a 503 as above. The agent keeps the hold on disk, so the hold survives a restart of the
  agent, and the hold expires at a time the script sets, in case the script dies. The script stops
  the apps, confirms that they are gone, tells the new leader's agent so and asks Patroni for the
  switchover. The new leader's agent then starts the apps as soon as Postgres is promoted, without
  the 35-second delay. It powers nothing off. The confirmation expires with the hold, serves one
  promotion only, and the hold never ends before the confirmation does. When Patroni rejects or
  times out the switchover, the script withdraws the confirmation from the new leader's agent and
  releases the hold only once that agent acknowledges. If the script dies or cannot reach that
  agent, the hold stays until it expires. The hold ends when the old leader's Patroni reports a
  replica, when the script releases it, or when it expires.
- **Restart policy.** The app containers change from `restart: unless-stopped` to `restart: "no"`.
  The agent is then the only thing that starts an app, and it restarts a crashed one after 5
  seconds.
- **Reconcile and deploys** ask Patroni the same question at the moment they act. On a standby they
  render secrets, pull images and create containers, and start nothing.
- **Maintenance.** While Patroni is [paused](https://patroni.readthedocs.io/en/latest/pause.html),
  the agent starts and stops nothing. Patroni does not demote a primary in that mode either, so the
  operator is responsible for keeping one machine active until the pause ends.

Four things keep the apps from acting on both machines:

1. The agent on the old leader kills the apps within a few seconds of Patroni reporting the loss.
2. Patroni demotes Postgres, and the watchdog resets a machine whose Patroni hangs. Background tasks
   that act on other services stop within about 32 seconds of losing a writable database.
3. The agent on the new leader waits 35 seconds before it starts anything, which is longer than that
   window.
4. The agent skips the wait only when the old leader's controller has confirmed the power-off or, in
   a planned switchover, the script has put the old leader's agent on hold and confirmed that its
   apps are gone. The confirmation lapses no later than the hold.

The 32 seconds come from reading Ingot at 4f00840 and Piri at a6ee009, and we have run none of this.
The reading covered the calls that remove blobs and send chain transactions. It found three things
an app can still do against a read-only database: Ingot repeats a usage report to Hilt every 10
minutes, an S3 PUT that still reaches the old Ingot sends its body to Piri before any database
write, and a Piri upload writes its bytes and deletes them when the transaction fails. We ask the
Ingot and Piri teams to confirm the argument.

Which component stops the apps depends on the failure:

| Failure on the leader                   | What stops its apps                                                                                                               |
| --------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| It loses the network to both peers      | Patroni demotes Postgres after about 20 s, and the agent kills on the 503. The new leader powers it off if its controller answers |
| Its kernel hangs and the lease runs out | The new leader powers it off through its controller                                                                               |
| It loses power                          | Nothing is left to stop. Its controller is silent, and the new leader waits out the delay                                         |
| Patroni hangs                           | The watchdog resets the machine; the agent also kills once the lease has run out                                                  |
| Docker hangs during a role change       | The kill times out and the agent reboots the machine                                                                              |
| The agent hangs or dies                 | systemd restarts it: the watchdog after 5 s without a keep-alive, `Restart=always` when it exits. It acts on its first poll       |
| Planned switchover                      | The operator's script holds the old leader's agent and stops the apps before it asks Patroni to switch                            |

A gap remains when the agent cannot kill the apps and the reboot fails too. The apps then stay up
without a writable database until someone intervenes. The fence step does not close this gap,
because the new leader powers off only an old leader whose Patroni has stopped answering.

Only the machine that holds Patroni's leader lock runs the fence step, and only after its own
promotion. The lock needs a majority in etcd, so a machine cut off from both peers cannot take it,
and the two machines cannot power each other off. The witness holds no controller credentials and
fences nothing. Four risks come with the step:

- Each machine holds credentials that can power the other off, so a compromised machine can take its
  peer down.
- A leader that was cut off and has already stopped its apps and demoted Postgres is powered off all
  the same, and pays for it with a crash recovery.
- The confirmation is the controller's report of the power state.
- An agent that restarts on a long-running primary while its peer is down for repair must not fence.
  The agent therefore records the role change it has acted on.

The step is a sketch, and we have run none of it. Its unspecified parts are listed under [Phase 2
details](#phase-2-details).

With Patroni's default timings we estimate about 45 seconds from the loss of the leader to S3
serving again while the old leader's controller answers: 30 for the lease, a few to promote, 3 to 5
to power off and confirm, and a few for Piri and Ingot to come up. With a silent controller the
35-second delay takes the place of the power-off, and we estimate 70-75 seconds. A leader that lost
power has a silent controller.

One case exceeds the target. When Postgres crashes on a healthy leader, Patroni keeps the lease and
tries to restart Postgres for
[`primary_start_timeout`](https://patroni.readthedocs.io/en/latest/dynamic_configuration.html), 300
seconds by default. We set that value explicitly.

**Single-writer services.** The OpenBao snapshot timer and the base backup timer stay enabled on
both machines. Each service asks Patroni when it starts, through an `ExecCondition` in its unit, and
systemd skips it on a machine without the leader lock. No step runs at the moment the role changes,
so none can be missed. WAL archiving needs no handling, because Postgres archives only while it is
the primary. The alert on a stale OpenBao snapshot changes to the newest snapshot across the site's
machines, since a standby takes none.

#### Packaging Patroni

Patroni runs in the Postgres container, in an image we build on the stock Postgres image.
`/dev/watchdog` is passed into the container and the `softdog` module is loaded on the host. The
compose service keeps its name, data path and limits.

This packaging has one hazard. A SIGKILL to the leader's Patroni closes the watchdog without
disarming it, and the host reboots. `docker kill`, the out-of-memory killer and a `docker stop`
whose grace period ends all send one. The stop grace period must then exceed the longest Postgres
shutdown, and a platform deploy that recreates the container on the leader needs a switchover first.

The alternative is to run Patroni and Postgres as systemd services on the host, with direct access
to the watchdog and to Docker. Postgres would then leave Compose: it loses the digest pin and the
compose limits, and the apps reach it through the host.

#### Patroni's REST API

Patroni's REST API listens on loopback and on the private link. The role agent, the deploy scripts
and the `ExecCondition` checks read it locally, the fence step reads the peer's over the private
link, and the two Patroni members call each other's during the leader race. The operator's
switchover script and the role agent's own switchover request use its unsafe endpoints, which change
the cluster. One of them, `POST /failover`, promotes a member [without the synchronous-standby
check](https://patroni.readthedocs.io/en/latest/rest_api.html#failover) and can lose data.

Patroni leaves every endpoint open by default, and we restrict it in three ways:

- The host firewall admits the API's port on the private link only from the peer machine. The
  witness runs no Patroni and gets no access.
- [`restapi.allowlist`](https://patroni.readthedocs.io/en/latest/yaml_configuration.html#rest-api)
  limits the unsafe endpoints to loopback and the two machines' private addresses.
- `restapi.authentication` requires a username and password on the unsafe endpoints.
  `ctl.authentication` gives the same credentials to `patronictl`, and the role agent reads them
  from Patroni's configuration file. Reconcile renders them from OpenBao, like the other secrets.

The read-only endpoints stay open to the callers the firewall admits. Basic authentication sends the
password in clear over the private link, and whether the API also needs TLS there is
[open](#phase-2-details).

#### Piri in Phase 2

Phase 2 treats the two alternatives under [Appliance components](#appliance-components) the same way
as Phase 1.

- **A single Piri on the appliance host** follows the elected leader like Ingot. It needs the same
  refusal to create a proof set and runs the same `piri init` on its first start.
- **Multiple Piri instances** are outside the election. The appliance hosts fail over the core
  alone.

### Detection and triggers in detail

This section proposes what pages a person, how an operator decides in Phase 1, and what may move the
role with nobody involved in Phase 2. It comes from reading the node's configuration, Central's
[alert
rules](https://github.com/fil-forge/infra-central/blob/0d2bcf1f8a187978253e0a943b1377bac19c0c7a/terraform/envs/grafana/alerts.tf)
and Patroni 4.1.5. We ran nothing on a host.

#### Gaps in detection today

The 15-minute procedure starts after the 25 to 31 minutes that a dead IST-1 takes to page, so
detection is the larger part of an outage today. No rule sees an out-of-memory kill. One person is
on call, and every escalation step pages the same person. Weekends are a known gap
([sc-207](https://app.shortcut.com/filone/story/207)).

#### What moves the role

The table gives our proposed response to each condition. "Switch over" means a planned switchover
that an operator starts at a time they choose.

| Condition on the active machine                                                                                | Phase 1                                                                    | Phase 2                                                                                                                                     |
| -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| Dead, powered off, or unreachable on every path                                                                | Operator fails over, after the fence                                       | Automatic failover through Patroni's lease                                                                                                  |
| Postgres will not start                                                                                        | Operator repairs, or fails over                                            | Automatic failover after `primary_start_timeout`, which we propose to set to 30 s                                                           |
| Kernel hang                                                                                                    | As a dead machine                                                          | Automatic failover: the kernel's [lockup detectors](https://docs.kernel.org/admin-guide/lockup-watchdogs.html) panic and reboot the machine |
| Both drives of the mirror gone                                                                                 | As a dead machine                                                          | Automatic failover: ZFS panics the machine with [`failmode=panic`](https://openzfs.github.io/openzfs-docs/man/master/7/zpoolprops.7.html)   |
| Alive with its uplink or entry point down                                                                      | Repair in place. Never promote next to a live machine                      | Page. No automatic action                                                                                                                   |
| One drive of the mirror failing, pool degraded                                                                 | Page. Switch over within a day, then replace the drive                     | Page. Switch over                                                                                                                           |
| A hardware fault the machine survived: uncorrected memory error, machine check, power supply, fan, overheating | Page. Switch over within the hour                                          | Page. Switch over                                                                                                                           |
| Out-of-memory kills of Ingot or Piri                                                                           | Notify at one, page at three in 15 minutes. Repair in place                | The same. The role agent restarts the app                                                                                                   |
| Out-of-memory kill in the Postgres container                                                                   | Page. Repair in place                                                      | Page. Repair in place                                                                                                                       |
| Software faults: failing requests, a slow Postgres, a full dataset, a bad release                              | Repair in place                                                            | Page. No automatic action                                                                                                                   |
| Central, the chain RPC or the blob store unreachable                                                           | Wait                                                                       | Page. No automatic action                                                                                                                   |
| Its OpenBao sealed while the standby's is unsealed                                                             | Repair in place. Switch over if the repair exceeds 15 minutes              | The role agent asks Patroni for a switchover after 3 minutes                                                                                |
| Standby out of sync                                                                                            | Page after 10 minutes                                                      | Page after 10 minutes. No automatic action while it lasts                                                                                   |
| Lost while the standby is out of sync                                                                          | Operator chooses: wait, promote with loss, or replay the WAL archive first | No automatic failover. S3 stays down until a person decides                                                                                 |

Four reasons shape the table.

- **A fault that leaves Postgres running does not move Patroni.** Patroni fails over on a lost lease
  or a Postgres that will not start. A leader whose pool has stopped keeps the lease, and so does
  one whose kernel hangs in a way that leaves Patroni running. The panic settings turn those two
  faults into a dead leader, which Patroni handles. They belong to Phase 2 only. In Phase 1 a panic
  moves nothing: the machine reboots and takes the role back, because nobody promoted its peer.
- **Software faults follow the role.** B runs the same images against the same data, so moving the
  role moves the fault.
- **Hardware faults the machine survives page a person.** A predicted failure that then happens
  costs 45 to 75 seconds through the automatic path, and a wrong automatic move costs an outage
  nobody chose. This also assumes B is bought like A and sits beside it, so a warning on one says
  little about the other. Whether any hardware signal should start a switchover by itself is
  [open](#hardware-signals-and-automatic-switchover).
- **A lost leader with a stale standby needs a person.** Promoting would discard acknowledged
  writes, so Phase 2 leaves the cluster without a leader and pages.

An out-of-memory kill of Patroni needs prevention. Patroni runs in the Postgres container, and a
SIGKILL to it reboots the host through the watchdog (see [Packaging Patroni](#packaging-patroni)).
PostgreSQL documents how to [spare the
postmaster](https://www.postgresql.org/docs/18/kernel-resources.html#LINUX-MEMORY-OVERCOMMIT)
through the OOM score, and Patroni needs the same protection, which we have not tested.

#### Phase 1: the operator's decision

Three paths reach the active machine, and they fail independently: the public endpoint probed from
outside, the management path through the jump host, and the private link from B.

| Public endpoint | Management path | Private link from B | Reading                                                  | Decision                          |
| --------------- | --------------- | ------------------- | -------------------------------------------------------- | --------------------------------- |
| down            | down            | down                | A is dead, hung, powered off or has lost all its network | Fail over, after the fence        |
| down            | down            | up                  | A is alive and lost its uplink                           | Do not promote. Reach A through B |
| down            | up              | up                  | The entry point failed                                   | Repair in place                   |
| up              | any             | down                | The private link failed and replication fell back        | Change no role. Repair the link   |

The first row is the only one that leads to an unplanned failover, and the three paths cannot tell a
dead machine from one cut off on all of them. The operator then asks A's management controller for
its power state from B.

| Controller's answer | Reading                                           | Decision                                                         |
| ------------------- | ------------------------------------------------- | ---------------------------------------------------------------- |
| Power on            | A is hung or cut off from its network             | Power A off, read back the state, fail over                      |
| Power off           | A is off                                          | Fail over. A stays off                                           |
| No answer           | A lost power, or the controller's own link failed | The [open question](#fencing-an-unresponsive-machine-in-phase-1) |

A readiness check runs on the standby every 5 minutes and reports whether B can take over:
replication is streaming and B is the recorded synchronous standby, OpenBao is unsealed, the node's
tokens have more than 24 hours left, the Ingot and Piri images are present, B's certificates are
valid, its pool is healthy and has space, it runs the same commit as A, and the chain RPC and
Central's registrar answer from B. The operator reads the answer before promoting, and an alert
fires when B has not been ready for an hour.

With these in place we estimate 3 to 5 minutes until the alert for a dead machine, 5 to 10 for the
operator to connect and decide, then the fence, then 1 to 3 minutes for the failover scripts. None
of these times has been measured.

#### Phase 2: guard rails

- **Patroni is the only component that fails over.** The role agent may ask Patroni for a planned
  switchover, and Patroni [refuses](https://patroni.readthedocs.io/en/latest/rest_api.html) when no
  standby qualifies.
- **The agent starts a switchover on its own check only when the peer's same check passes**, the
  standby is the recorded synchronous one and its readiness report is green. A fault both machines
  report pages and changes nothing.
- **One move, then a person.** After any role change the agent starts no further switchover until an
  operator re-arms it. Patroni's failover and the fence step stay armed.
- **Only a newly promoted leader powers a machine off.** It powers off the old leader alone, after
  Patroni has promoted its own machine, and only when the old leader's Patroni does not answer.
- **The sealed-OpenBao switchover starts in report-only mode.** The agent logs and alerts what it
  would have done until we trust the signal.
- **Nothing outside the site moves the role.** The outside probe cannot tell a machine fault from a
  fault of the provider's network, DNS or a certificate.
- **No sensor threshold moves the role.**

### Prerequisites

#### Piri changes

- Piri or its entrypoint refuses to create a proof set unless it is told to provision a new node.
  `piri init` reads the proof set from Postgres only. Started against an empty database, the current
  entrypoint creates a second proof set on chain and pays the creation fee, and the node comes up
  healthy on it.
- The entrypoint bounds a first-run `piri init` with a timeout. Today the timeout applies only to a
  re-run.

#### Postgres replication and archive

- A command that switches the primary to asynchronous mode before a standby is stopped or released,
  which the watcher reverts once the standby has caught up.
- The synchronous standby with its fallback ([sc-328](https://app.shortcut.com/filone/story/328))
  and the WAL archive ([sc-326](https://app.shortcut.com/filone/story/326)). Neither runs on IST-1
  yet, and this RFC builds on both.

#### Ingot changes

- Ingot exits when its database is in recovery or unreachable for longer than a bound, and `/health`
  reports it. Ingot has no handling today for a connection that turns read-only, and its health
  check is static. With this change Ingot stops itself on a demoted machine without the agent or
  Docker.

#### infra-nodes changes

- The runtime role of [Appendix B](#appendix-b-claudes-proposal-for-the-runtime-role-in-phase-1):
  the target, the claim, the gate files and the question to the peer. A machine without the active
  role never starts Ingot or Piri, never creates an app database and runs no single-writer service.
- The promotion, switchover and rejoin scripts described above.
- The standby keeps the Ingot and Piri images pulled.
- Host scripts that write to OpenBao use client timeouts longer than 30 seconds. With A frozen and
  its connections left open, the first writes on B blocked for 20 to 30 seconds before they failed.
- OpenBao's TLS listener and cluster address on the private link.
- The Caddy configuration from [Forwarding ACME challenges](#forwarding-acme-challenges).
- One OpenBao host token per machine. Provisioning a host token revokes the previous one today.
- `postgres-init` skips a replica. It runs `ALTER ROLE` on every start.
- The standby readiness check, and a command that prints the operator's decision screen from B.
- The fence agent on A and B, from Ubuntu's `fence-agents-ipmilan` and `ipmitool` packages, and each
  machine's credentials for its peer's management controller, kept in OpenBao.
- The Phase 1 fence command, which powers the peer off, reads back its power state and never powers
  it on.
- A Postgres write probe on a reserved connection, with commit latency and success as metrics, and
  the kernel's pressure metrics.
- Exporters for drive health, memory errors and temperatures, and log rules for out-of-memory kills
  and kernel lockups.
- For Phase 2: the lockup panics, `kernel.panic` and `failmode=panic` on the data pool, and the OOM
  score protection for the postmaster and Patroni.
- For Phase 2: the role agent with its fence step and its systemd unit, the role check in the deploy
  scripts and the `ExecCondition` on the single-writer units reading the role from Patroni, the
  Patroni image, and `restart: "no"` for Ingot and Piri.
- For Phase 2: the firewall rule, allowlist and credentials for Patroni's REST API (see [Patroni's
  REST API](#patronis-rest-api)).

#### Central changes

- One unseal token and one token role per machine, including the witness in Phase 2.
- The jump host reaches each machine separately.
- Central binds the unseal token and the jump host's destination to the node's public address today.
  Each needs to accept the second machine. We still have to confirm whether any other allowlist
  names the address.
- The alert for an appliance container that is not running tolerates the containers a standby keeps
  stopped.
- The outside probe of the S3 endpoint, the per-machine stopped-reporting rule, and alert rules for
  the new hardware signals, the standby's readiness, the standby's sync state and replication lag,
  commit latency, the outside probe's latency, and etcd's disk sync time and leader changes.
- A second person in the escalation chain.

#### IST-1 site

- A second machine at the site, on the same LAN as the first.
- Each machine's management controller on a network the other machine can reach, and credentials for
  it.
- The provider's answers to the questions below.

### Measurements

We ran three experiments in containers on one laptop. They show how the software behaves. Timings on
the appliance hardware and across a real network remain to be measured.

**OpenBao 2.6.2 and 2.7.3**, two members with production's configuration and transit auto-unseal.
Both versions behaved the same.

| Question                                          | Result                                                                         |
| ------------------------------------------------- | ------------------------------------------------------------------------------ |
| B with no leader: transit, KV reads               | 200 at about 2 ms, for 11 minutes after A was killed and across a restart of B |
| B with no leader: renewals, writes                | fail until promotion                                                           |
| `peers.json` promotion, A's death to a write on B | median 1.4 s (2.6.2) and 1.3 s (2.7.3), 5 runs each                            |
| Planned switchover                                | no transit call failed; writes failed for 0.5 s                                |
| Old A rejoining with an emptied Raft directory    | non-voter in about 6 s                                                         |
| Old A restarted with its old Raft data            | elects itself within 16 to 26 s and takes leadership from B                    |

In the last case B refused every write until A was stopped again. B then recovered by itself, and
the writes A had accepted were lost.

**Piri at a6ee009** with production's entrypoint, against a local chain, registrar, Postgres and S3
store.

| Question                                        | Result                                                                  |
| ----------------------------------------------- | ----------------------------------------------------------------------- |
| First start on B: database, key and wallet kept | `piri init` done in 0.33 s, ready in 0.47 s (medians of 5 runs)         |
| Same start, effect on chain                     | proof set reused, no transaction                                        |
| Same start against an empty database            | new proof set created, creation fee paid                                |
| Registrar or chain refusing connections         | init fails fast; Docker's restart backoff delays recovery by 43 to 44 s |
| Chain accepting connections and never answering | init hung for the 5 minutes observed                                    |

We estimate 1 to 2 seconds for the first start on the real standby, where the chain RPC and the
registrar are a network round trip away.

**Caddy 2.11** against a test certificate authority. The standby obtained certificates for both
hostnames through the active machine's forward, under its own account and with its own keys, and did
so again after the two swapped roles. A token neither machine knew was forwarded once and then
redirected. We also tried storing certificates in OpenBao and rejected it (see [Certificates stored
in OpenBao](#certificates-stored-in-openbao)).

### Open questions

#### Fencing an unresponsive machine in Phase 1

The operator fences A by powering it off through its management controller (see [Unplanned
failover](#unplanned-failover)). One case remains open.

- **The controller does not answer.** A machine that lost power takes its controller with it, and a
  controller that shares the host's network port is cut off together with the host. The operator
  then cannot tell a dead machine from one that lost its network, and promoting B next to a live A
  gives [two active machines](#hazards-of-two-active-machines).

An A that boots again after the promotion is covered. It boots without the active role, B's OpenBao
answers it as the leader, and it stays idle until an operator has rebuilt it as the standby (see [A
machine that boots](#a-machine-that-boots)). An A that never stops is not covered.

We discussed three options for the silent controller and have not chosen.

- **Promote B only after A is confirmed stopped.** The operator stops A over SSH, or the provider
  confirms it is powered off. Downtime lasts as long as the provider takes. A stop over SSH writes
  the stand-down record, which keeps A from taking the role back after a reboot.
- **A running machine asks its peer too.** The design asks only at boot. A running machine that
  finds its peer promoted would stop its apps, release the virtual IP and stop Postgres. This covers
  an A that kept running through a partition and then reconnects. It does not cover a LAN split in
  which A still reaches the bucket and the internet.
- **Revoke A's unseal token at Central during the promotion.** An A that boots later stays sealed,
  which is a second barrier behind the gates. This does not stop an A that is still running, which
  keeps serving until it restarts. Revoking needs Central's OpenBao root token today. A revoke-only
  action in Central's provisioning Lambda would remove that need. Bringing A back needs a new token,
  which A needs anyway after 72 hours off.

The options combine. We have not tested whether a revoked token keeps a restarted A sealed, or what
happens when an A that never stopped reconnects after a network split.

#### Questions for the IST-1 provider

The provider has answered the questions about the entry point (see [The virtual IP on
IST-1](#the-virtual-ip-on-ist-1)). The others are open.

- Can our jump host reach each machine separately?
- How fast is a machine powered off on request?
- The design needs each machine's management controller on a network the other machine can reach,
  and credentials for it. Can the provider connect the controllers that way, and may we use them?
- Is the controller's network port its own, or shared with a host port?
- Does the controller offer IPMI over LAN or Redfish, and a watchdog timer? Does it stay powered
  when the machine loses a power supply?
- What does a machine do when power returns after an outage: stay off, or boot?
- Do A, B and the witness share a power feed or a switch?

#### Phase 2 details

- Which program moves the virtual IP with the role agent: the agent itself, or
  [vip-manager](https://github.com/cybertec-postgresql/vip-manager) polling the same Patroni
  endpoint. On IST-1 the address moves by ARP, which is vip-manager's `basic` mode.
- Whether the 35-second start delay is long enough. It rests on a partial reading of Ingot and Piri
  (see [The role agent](#the-role-agent)).
- Whether an OpenBao snapshot can be taken on a machine whose OpenBao is a Raft standby. The
  snapshot follows the Postgres leader, and the OpenBao leader can be another machine.
- The unspecified parts of the fence step: how the agent records the role change it has acted on, so
  that a restart does not fence again, how the step meets the switchover script, how the script
  puts an agent on hold, and how it withdraws a confirmation. The fence agent also passes the
  controller's password to `ipmitool` on the command line, where other local users can read it, and
  we need a way around that.
- Whether Patroni's REST API needs TLS on the private link, with `restapi.verify_client` set to
  `optional` so that the unsafe endpoints also require a client certificate. Without TLS the private
  link carries the API's password in clear.

- Whether to enable Patroni's [failsafe
  mode](https://patroni.readthedocs.io/en/latest/dcs_failsafe_mode.html). It keeps the primary
  running when etcd loses its quorum, as long as the primary reaches the other Patroni member
  through its REST API. It would cover a lost witness followed by a failed etcd member on A or B. It
  would not cover the loss of the standby.
- None of the Phase 2 mechanism has been run. A test with stand-in apps that log every action would
  measure, for each failure in the table, how long the old leader's last action precedes the new
  leader's first. The same test covers a partition between A and B while both reach the witness,
  including OpenBao's behaviour in it, the commit stall when a standby loses power, a witness with a
  stalling disk, an old leader whose OpenBao rejoins three voters with its old Raft data, and an old
  leader that rewinds after a fence during a write load.

#### Hardware signals and automatic switchover

[What moves the role](#what-moves-the-role) proposes that a hardware fault the machine survives
pages a person, who then runs a planned switchover. The alternative is that the role agent starts
that switchover itself for selected signals, such as a degraded pool or an uncorrected memory error.
It would move the role off a failing machine sooner and without waking anyone. It would also act on
signals we have not yet collected or calibrated, and a false one costs a switchover at a time nobody
chose. We propose to collect the signals first and decide per signal after a few months of data.

#### The management controller

The IST-1 machines have a baseboard management controller. The design assumes that each machine's
controller answers IPMI on a network the other machine can reach. The node's records say the
provider offers no out-of-band console, so the assumption has to be verified. Three parts of the
design rest on it:

- the fence in the Phase 1 [unplanned failover](#unplanned-failover),
- the controller's answer in [the operator's decision](#phase-1-the-operators-decision),
- the role agent's fence step in Phase 2 (see [The role agent](#the-role-agent)).

Four checks settle it.

- On the host, look for an IPMI system interface and list the watchdog devices the kernel offers.
- From B, ask A's controller for its power state, and from A ask B's.
- Unplug A's host link and ask again, to learn whether the controller shares the host's port.
- Ask the provider how the controller is powered and who may use it.

**If a controller can be reached only from its own machine**, the Phase 1 fence goes back to the
options under [Fencing an unresponsive machine in Phase
1](#fencing-an-unresponsive-machine-in-phase-1). The role agent keeps the 35-second delay for every
failover, at 70-75 seconds. The comparison with
[Pacemaker](#pacemaker-compared-with-patroni-and-the-role-agent) changes as that section describes.

**Limits.** A controller usually shares its machine's power, so a power-off cannot be confirmed in
exactly the case where the machine lost power. Credentials for a machine's controller give full
control of that machine. Each machine's credentials are therefore separate and live in OpenBao, and
the controllers sit on a network that only the two machines can reach. Every capability named here
is to verify on the hardware.

**A hardware watchdog** is a separate proposal, and it needs no controller that the peer can reach.
Patroni can hold a hardware watchdog in place of `softdog`, which also resets a machine whose kernel
has hung. Two devices can provide one: the controller's timer, through the kernel's [IPMI
watchdog](https://docs.kernel.org/driver-api/ipmi.html), or a chipset watchdog, which needs no
controller. The IPMI watchdog needs an IPMI system interface on the host. The interface we saw there
is a network link to the controller and gives the kernel no watchdog. Patroni cannot set the timeout
on the IPMI driver, so it has to be set as a module option, and every keepalive is a round trip to
the controller. The controller's sensors and event log add hardware health to what we collect.

#### The WAL archive after a promotion

A promoted standby does not archive the WAL it received from the old primary. The segments the old
primary had not uploaded are missing from the archive after every unplanned promotion, in both
phases. An older base backup can then be replayed up to the hole and no further.

- **Take a base backup after every promotion.** `archive_mode` stays `on`, and the archive keeps one
  writer. From the promotion until that backup completes, losing both machines loses everything
  written since the hole.
- **Archive from both machines.** With `archive_mode = always` the standby uploads every segment it
  receives, and the archive has no hole. Every segment is uploaded twice, and the archive must
  accept the same file twice.

#### Multiple Piri instances

[Appliance components](#appliance-components) leaves open where the Piri nodes of a site with many
of them run. One dependency on this design is already visible. A Piri that keeps its state in the
appliance's Postgres has to reach whichever machine is the primary. Our rule that Ingot and Piri
talk only to the Postgres on their own machine does not give it that. A Piri with its own database
has no such dependency.

#### To confirm on staging

- OpenBao on B with A powered off. The measurements covered a killed and a frozen container.
- Ingot's calls to OpenBao through the unix socket, and a `peers.json` written into the ZFS dataset
  on the host.
- One timed first start of Piri on the real standby.
- Certificate issuance through the peer forward against Let's Encrypt.

### Alternatives in detail

#### Pacemaker compared with Patroni and the role agent

Pacemaker with Corosync and a quorum device would replace Patroni, etcd, the role agent and the
program that moves the virtual IP.

Like our design, this comparison assumes that each machine's management controller answers IPMI on a
network the other machine can reach (see [The management controller](#the-management-controller)).
Pacemaker would fence a lost machine in two levels.

1. **Power-off through the controller.** The surviving machine runs
   [`fence_ipmilan`](https://github.com/ClusterLabs/fence-agents/blob/v4.17.0/agents/ipmilan/fence_ipmilan.py)
   against the lost machine's controller, reads the power state until it says off, and then powers
   the machine on again.
2. **Watchdog.** When the controller does not answer, the survivor waits `stonith-watchdog-timeout`
   and records the fence as assumed complete
   ([`fenced_remote.c`](https://github.com/ClusterLabs/pacemaker/blob/Pacemaker-3.0.1/daemons/fenced/fenced_remote.c#L657-L679)).
   The assumption is that the lost machine has reset itself: with diskless SBD, a machine that loses
   quorum stops feeding its watchdog. The watchdog is the same device Patroni would use.

The second level is needed because a controller usually shares its machine's power, and a machine
that loses power takes its controller with it. Pacemaker's [fencing
documentation](https://github.com/ClusterLabs/pacemaker/blob/Pacemaker-3.0.1/doc/sphinx/Pacemaker_Explained/fencing.rst)
advises against such a controller as the only fence device. With the controller as the only level, a
failover after a power loss would wait for an operator. The documentation shows no topology with the
watchdog as a level. We read in the fencer's source that it supports one.

We compared this with Patroni and the role agent by reading source and documentation at the versions
Ubuntu 26.04 ships: Pacemaker 3.0.1, Corosync 3.1.9, corosync-qdevice 3.0.4, sbd 1.5.2,
resource-agents 4.17.0 and fence-agents 4.17.0. We ran nothing, and every time below is arithmetic
on documented defaults.

**What Pacemaker does better.**

- **It notices a lost machine sooner.** Corosync and the quorum device settle the new membership in
  7 to 12 seconds. Patroni waits 30 for its lease.
- **It is faster while the controller answers.** We estimate 25 to 35 seconds from the loss of a
  machine to S3 serving, against about 45 with the role agent. Both power the lost machine off and
  read back the result before the apps start, and the difference is the detection.
- **It fences before it promotes.** Pacemaker promotes Postgres only after the power state reads
  off. Patroni promotes when the lease expires, and the role agent fences between the promotion and
  the start of the apps.
- **Its fencing is configuration of maintained parts.** The fence agent, the order of the levels and
  the rule that only the side with quorum may fence ship with the packages. The role agent calls the
  same fence agent from a step that is code of ours.
- **It confirms every stop on a reachable machine.** Pacemaker stops the apps there, waits for each
  stop to return and only then promotes Postgres and starts the apps on the other machine
  ([ordering](https://github.com/ClusterLabs/pacemaker/blob/Pacemaker-3.0.1/doc/sphinx/Pacemaker_Explained/collective.rst)).
  After a stop that fails, the peer powers the machine off ([stop
  failures](https://github.com/ClusterLabs/pacemaker/blob/Pacemaker-3.0.1/doc/sphinx/Pacemaker_Explained/operations.rst)).
  The virtual IP is one more resource. We estimate 20 to 35 seconds for a Postgres crash and 30 to
  45 for a planned switchover.

We rejected it for three reasons.

**1. The stale-standby rule is weaker.** Pacemaker has two Postgres agents. PAF keeps no record of
synchronous state and leaves `synchronous_standby_names` to the administrator
([FAQ](https://github.com/ClusterLabs/PAF/blob/007478e9949d05e05758bda4c6c1e14dffd6526b/FAQ.md)),
and its last release is from 2020. The
[`pgsql`](https://github.com/ClusterLabs/resource-agents/blob/v4.17.0/heartbeat/pgsql) agent does
both jobs. It records each standby's state as a node attribute, writes the record before it lets the
primary commit alone, and promotes only a standby recorded as in sync.

The weakness is where the record lives. Pacemaker's cluster database has a copy on A and a copy on
B. The quorum device holds a vote and [no
data](https://github.com/corosync/corosync-qdevice/blob/v3.0.4/man/corosync-qnetd.8). Two cases
follow.

- **B is down when A falls back.** A's record of the fallback reaches only A. A then dies and B
  boots. B and the witness form a quorum, B reads "in sync" from its own stale copy and promotes
  itself. A power-off of A that B can confirm does not help: B's question is whether its own copy is
  current. Corosync's
  [`wait_for_all`](https://github.com/corosync/corosync/blob/v3.1.9/man/votequorum.5) closes this
  case: a machine that has just started stays without quorum until it has seen its peer. The same
  setting keeps a lone surviving machine from starting by itself after a reboot, and keeps both
  machines down after a site power cut until the witness is back.
- **A is cut off from B and from the witness while clients still reach it.** The agent's fallback
  does not ask for quorum. A can record the fallback in its own copy and acknowledge writes that B
  never receives, and B is then promoted without them. While A's controller answers, B powers A off
  within about 20 seconds, before A's WAL sender has given up on the standby. A controller that is
  cut off together with its host leaves A running until its watchdog resets it. `wal_sender_timeout`
  therefore still has to outlast that reset. The same timeout sets how long commits block whenever
  the standby really dies: 75 seconds or more, against 30 with Patroni.

Patroni keeps the record in etcd, where the witness holds a copy and a change needs two of three
members. Neither case arises.

**2. Postgres and the apps leave our deployment model.** Both Postgres agents run `pg_ctl` as a
local command. Postgres would run on the host from Ubuntu's package, without the digest pin and the
compose limits, or in a container that Pacemaker launches itself, for which we found no deployment
with Postgres. The stock Docker agents take a container's definition from the cluster database, so
Ingot and Piri would need a wrapper agent of our own to stay in Compose. The deploy scripts would
still have to know which machine is active, and would also have to set a resource unmanaged while
they recreate its container.

The path from Phase 1 is longer too. Postgres would move to the host on both machines, and the
documented route restarts both instances through the agent, where Patroni adopts the running pair.
After every failover and every switchover the old primary waits for an operator to remove the
agent's lock file.

**3. Its worst case can miss the target, and it costs more to operate.** A controller that does not
answer sends Pacemaker to the second level, and the levels run one after the other. The failed
attempt takes an estimated 20 to 30 seconds, and the watchdog wait follows it, 75 seconds in our
estimate. We estimate 110-130 seconds to S3 serving, at or past the 2-minute target. A machine that
lost power is in this case, and so is a machine whose controller shares the network port that
failed. The role agent runs its fence attempt inside the 35-second delay, so a silent controller
adds nothing to its 70-75 seconds.

The watchdog wait is an interval we would have to derive ourselves, like the role agent's start
delay. A machine cut off from its peers can keep reporting quorum for the quorum device's
`sync_timeout`, 30 seconds by default
([`votequorum.c`](https://github.com/corosync/corosync/blob/v3.1.9/exec/votequorum.c#L2428-L2466)),
and then needs the watchdog timeout to reset. By our arithmetic the wait must exceed 65 seconds, and
we would set 75 for a margin. Pacemaker's automatic value is 60, and with it the survivor could
start up to 5 seconds before the old machine's worst-case reset. The software checks one of the
relations between these timeouts
([`sbd-cluster.c`](https://github.com/ClusterLabs/sbd/blob/v1.5.2/src/sbd-cluster.c#L111-L173)) and
leaves the rest to us. Halving `sync_timeout` takes 30 seconds off the wait, and the quorum device's
manual advises against changing that value.

The step from the first level to the second needs care too. The fencer moves on only while its query
timer runs, 72 seconds by default, and otherwise fails the operation and starts again at the
controller. A controller that accepts the power-off and then goes silent keeps the fence agent
polling until that limit, unless we set a shorter timeout on the fence device. We read this in one
function of the fencer
([`fenced_remote.c`](https://github.com/ClusterLabs/pacemaker/blob/Pacemaker-3.0.1/daemons/fenced/fenced_remote.c#L2035-L2090)),
and a lab run would have to confirm it.

A Docker daemon that hangs under healthy apps would cause a failover, where the role agent acts on a
hung Docker only during a role change. The team would learn Corosync, the quorum device, Pacemaker's
resource model, sbd and fencing topologies, and would keep their timeouts consistent by hand.

A hybrid that keeps Patroni for Postgres and gives the rest to Pacemaker has two decision-makers
with two quorums. Only one of them can hold the watchdog, and Pacemaker would still need an agent of
ours that follows Patroni.

The role agent takes three things from Pacemaker. It powers a lost machine off with the fence agent
Pacemaker uses. It reboots through the kernel's sysrq trigger, as Pacemaker does when a stop fails
and no peer can fence. A planned switchover skips the start delay once its script has confirmed that
the old machine's apps are gone, which is the confirmed stop Pacemaker gives for a reachable
machine.

While the controller answers, Pacemaker's failover is 10 to 20 seconds faster than ours, and its
fencing is maintained code. We give that up to keep a synchronous-standby record with three copies
and to keep Postgres and the apps in Compose. Pacemaker becomes the better choice if Postgres moves
to the host for other reasons, the witness becomes a full cluster member with a third copy of the
cluster database, and the controllers have power and a network path independent of their hosts.

If the controllers can be reached only from their own machines, Pacemaker keeps the watchdog level
alone. It then confirms no more than Patroni does, and we estimate 90 to 100 seconds for a lost
machine, against 70-75 seconds with the role agent.

#### Patroni's callbacks and its pre-promote hook

Patroni can run a command on a role change. It sends each callback once, does not wait for it and
does not read its result, and a newer callback kills the one still running (Patroni 4.1.5,
[`callback_executor.py`](https://github.com/patroni/patroni/blob/v4.1.5/patroni/postgresql/callback_executor.py)).
No callback runs while Patroni hangs, and a callback inside the Postgres container cannot reach
Docker on the host. A fence built on events that can be lost is weaker than one that reads the state
every second.

Patroni also offers a
[`pre_promote`](https://patroni.readthedocs.io/en/latest/yaml_configuration.html) hook for a fencing
script. We put the fence step in the role agent because the hook cannot tell a switchover from a
failover, has no timeout, and blocks the promotion when it fails.

### Evaluation criteria

Phase 1 is ready for IST-1 when these pass on staging:

- A write load runs against Ingot while A is killed. After the failover, every write Ingot
  acknowledged is readable from B.
- The unplanned failover restores S3 service within 15 minutes of the operator starting the runbook,
  counting the fence of a machine whose controller answers.
- A planned switchover loses no write and fails no read beyond the switch itself.
- The fence command powers off a hung machine and a machine cut off from its network, and reports
  the power state it read back.
- The old A, started again without a rebuild, serves no traffic and takes nothing back from B.
- B obtains and renews its certificates while standing by.

- A powered-off active machine pages within 5 minutes, and the page names the machine.
- The readiness check reports a standby with a sealed OpenBao, an expired certificate or a missing
  image as not ready.

Phase 2 adds:

- Killing the active machine restores S3 service within 2 minutes with no operator.
- In every failure of the table under [The role agent](#the-role-agent), the old leader is confirmed
  powered off before the new leader's first action, or its last action precedes the new leader's
  first by at least 30 seconds.
- With the old leader's controller silent, the new leader starts the apps after the 35-second delay.
- A planned switchover powers no machine off.
- A hung Patroni resets its machine.
- A suspended data pool and a hung kernel each end in a reboot and a failover.
- A leader lost while the standby is out of sync leaves no leader and pages.

### References

- [sc-328](https://app.shortcut.com/filone/story/328): synchronous Postgres standby with fallback
- [Patroni: replication modes](https://patroni.readthedocs.io/en/latest/replication_modes.html)
- [Patroni: watchdog support](https://patroni.readthedocs.io/en/latest/watchdog.html)
- [Patroni: REST API](https://patroni.readthedocs.io/en/latest/rest_api.html)
- [Patroni: pause mode](https://patroni.readthedocs.io/en/latest/pause.html)
- [PostgreSQL: continuous archiving in
  standby](https://www.postgresql.org/docs/18/warm-standby.html#CONTINUOUS-ARCHIVING-IN-STANDBY)
- [Patroni: convert a standalone to a Patroni
  cluster](https://patroni.readthedocs.io/en/latest/existing_data.html)
- [OpenBao: Raft storage configuration](https://openbao.org/docs/configuration/storage/raft/)
- [OpenBao: integrated storage](https://openbao.org/docs/concepts/integrated-storage/)
- [Patroni: replica bootstrap](https://patroni.readthedocs.io/en/latest/replica_bootstrap.html)
- [Patroni: dynamic
  configuration](https://patroni.readthedocs.io/en/latest/dynamic_configuration.html)
- [Patroni: DCS failsafe mode](https://patroni.readthedocs.io/en/latest/dcs_failsafe_mode.html)
- [etcd: runtime reconfiguration](https://etcd.io/docs/v3.6/op-guide/runtime-configuration/)
- [etcd: configuration flags](https://etcd.io/docs/v3.6/op-guide/configuration/)
- [OpenBao: `operator raft` commands](https://openbao.org/docs/commands/operator/raft/)
- Caddy 2.11: the ACME HTTP challenge handler in `modules/caddyhttp/server.go` and
  `modules/caddytls/tls.go`

## Appendix B: Claude's proposal for the runtime role in Phase 1

This appendix proposes how a machine in Phase 1 knows whether it has the active role, and what keeps
a machine without it from acting. The procedures under [Phase 1 in detail](#phase-1-in-detail) build
on it.

A node has one role to give, the active role, and a machine is in one of three states. The
**active** machine has the active role and runs Postgres as the primary, OpenBao as the voter and
the apps. A **standby** runs Postgres as a replica and OpenBao as a non-voter, and no apps. An
**idle** machine runs no Postgres, no OpenBao and no apps, and waits for its peer's answer or for an
operator. A procedure that stops halfway can leave a machine between two states until it runs again
(see [A machine that boots](#a-machine-that-boots)).

- **Every machine boots without the active role.** It is a systemd target that nothing starts at
  boot.
- **Docker cannot start the active role's containers on a machine without it.** Each container needs
  a gate file on tmpfs, and Docker refuses the start while the file is missing.
- **A machine that rebooted while active asks its peer.** It takes the active role back by itself
  when the peer's OpenBao says it was not promoted. With no answer it stays idle until the peer
  answers or an operator acts.
- **OpenBao is promoted first.** The peer's answer is then true from the first step of a promotion.

Nothing here is implemented. The code references are to infra-nodes at 3c315ec, Piri at cbaf632 and
Ingot at 3942598.

### The active role is a systemd target

`filone-active.target` is the active role. No unit wants it and it has no `[Install]` section, so it
is inactive after every boot and cannot be enabled. Three things start it: the promotion, the
`resume` command, and reconcile once the peer has answered (see [Asking the
peer](#asking-the-peer)). The last two need a disk that passes the claim's check below. That is the
disk of a machine that was active before, or of one whose promotion got as far as Postgres.

- **The claim.** `filone-claim.service` is part of the target. Starting it runs the claim, which
  checks the machine's disk and opens the gates described below. Stopping it runs the release, which
  closes the gates and stops the active role's containers. The unit is ordered after
  `docker.service` without requiring it, and it stayed active through a restart of Docker.
- **The disk check.** The claim refuses unless the disk shows a machine that was active or was just
  promoted: a Postgres cluster without `standby.signal`, which rules out an empty directory, and no
  non-voter permit for OpenBao.
- **Readers.** Reconcile and the deploy scripts ask one function, `machine_is_active`. It is true on
  a node with a single machine, so those nodes behave as they do today. The single-writer timers
  stay enabled on both machines. Their services, the OpenBao snapshot and the Postgres base backup,
  run the same test in an `ExecCondition`.
- **Why a target.** A soft reboot (`systemctl soft-reboot`) keeps `/run`, so a flag file there
  survives it. The target was inactive after a soft reboot, a full reboot and a hard reset.

### Gate files

Docker starts every container that has a restart policy when its daemon starts, before any of our
scripts run. Stopping the containers at release is therefore not enough: after a hard reset the
release never ran, and Docker tried to start all of them. `restart: on-failure` does not help,
because a container that Docker killed at shutdown restarts at the next daemon start.

- **The mechanism.** Each container of the active role bind-mounts a gate file with
  `create_host_path: false`. The files are `openbao`, `postgres` and `apps` in `/run/fil-one/gate`,
  and `apps` covers Ingot, the Piris and the RAG apps. With the file missing, Docker makes one
  attempt at daemon start, fails it and does not retry. `docker start` and `docker compose up` are
  refused the same way.
- **The directory** is a tmpfs of its own, mounted from `/etc/fstab`, so it is empty after every
  kind of reboot. A unit ordered before Docker also deletes every gate file at boot.
- **Standby starts.** The same unit then opens the two gates a standby needs, each on evidence from
  the disk. It never opens the apps gate.
  - Postgres: its cluster holds `standby.signal`, so it can only start as a replica.
  - OpenBao: a permit file on the control volume says that this store was read back as a non-voter.
    The join writes the permit after it has read `voter: false`, and every promotion removes it
    first. A missing permit, or an unmounted volume, keeps OpenBao stopped.
- **Becoming a standby without a reboot.** The same check is a command. The planned switchover and
  the rejoin run it after they have changed the disk, and it then also starts the service whose gate
  it opened. This is how A's OpenBao comes back as a non-voter after A released the active role, and
  how a rebuilt Postgres starts as a replica.
- **The active role.** The claim opens all three gates and starts OpenBao and Postgres. The release
  removes each gate file before it stops the container, so nothing can start it again.
- **Reconcile.** A service whose gate is closed leaves the Compose project through an override file,
  the way `without-postgres.yml` works today. Reconcile and the deploys then skip it, and the pass
  succeeds. Compose refuses a project with no service left in it, so reconcile skips the whole apps
  project on a machine without the active role.

A node with a single machine gets no gate binds and no override files.

The gate controls starts only. It does not stop a hand-run `pg_ctl promote` or `bao operator raft
promote` on a running standby.

### A machine that boots

No machine boots active. What the disk shows decides which gates open. A machine boots as a
standby, idle, or with one half of a standby after a procedure that stopped halfway. An idle machine
runs no Postgres, no OpenBao and no apps, and its reconcile passes still succeed.

| The disk shows | The peer | Gates opened at boot | The machine |
| --- | --- | --- | --- |
| `standby.signal` and the non-voter permit | Not asked | Postgres, OpenBao | Is a standby |
| A primary's cluster and no permit | Runs as a standby | None | Takes the active role back on its first reconcile pass, a minute after boot |
| A primary's cluster and no permit | Rebooted at the same time | None | Takes the active role back on the first pass after the peer's OpenBao has started and unsealed |
| A primary's cluster and no permit | Was promoted while this machine was down | None | Stays idle until it is rebuilt as the standby |
| A primary's cluster and no permit | Is down or unreachable | None | Stays idle and asks again on every pass, until the peer answers or an operator runs `resume` |
| A primary's cluster and no permit | Is the old active machine, powered off or idle since a failover | None | Stays idle until an operator runs `resume` |
| A primary's cluster, no permit and a stand-down record | Not asked | None | Stays idle until `resume`, or until it is rebuilt as the standby |
| `standby.signal` and no permit | Not asked | Postgres | Runs Postgres as a replica and no OpenBao, until the interrupted promotion runs again |
| A primary's cluster and the permit | Not asked | OpenBao | Runs OpenBao as a non-voter and no Postgres, until the interrupted switchover or rejoin runs again |
| An empty store or a missing volume | Not asked | None | Stays idle until an operator acts |

A primary's cluster and no permit is the disk of a machine that was active when it went down. B has
the same disk when its promotion stopped after Postgres was promoted, and it is treated the same
(see [OpenBao is promoted first](#openbao-is-promoted-first)). The five rows for this disk name what
the peer is doing. The machine cannot see that. It sees one of three answers (see [Asking the
peer](#asking-the-peer)): the first two rows answer `is_self: false`, the third `is_self: true`, and
the last two nothing.

- **The peer rebooted at the same time.** A power loss takes both machines down. The standby boots
  as a standby, and its OpenBao has to start and unseal before it answers. In the rig, a non-voter
  whose container was restarted while the leader was stopped answered `is_self: false` again a
  second later. A boot of both machines is not measured.
- **The peer is the old active machine.** Between a failover and the rejoin, the node has no standby
  that could answer. A reboot of the active machine in that time always needs `resume`.
- **The peer runs as a standby** also describes a promotion that has not reached OpenBao yet (see
  [Limits](#limits)).

A fenced A that is powered on for its rebuild finds B promoted and boots idle.

Two more disks come from a procedure that stopped halfway. Such a machine runs one half of a
standby. It does not ask its peer and never takes the active role by itself.

- **`standby.signal` and no permit** is B in a promotion that stopped between OpenBao and Postgres.
  The promotion removed the permit, and B's cluster is still a replica. B's OpenBao stays stopped
  after a reboot, so it gives no answer to A.
- **A primary's cluster and the permit** is A between two steps of a procedure. In a planned
  switchover that is from the move of OpenBao's leadership until A's Postgres restarts as a standby
  of B. In the rejoin it is from the OpenBao join until Postgres is rebuilt.

### Asking the peer

An idle machine whose disk shows that it was active asks the other machine's OpenBao whether that
machine was promoted. It calls `sys/leader` on the peer link's TLS port, without a token, and
verifies the pinned certificate. Reconcile repeats the question on every pass. The test for asking
is the claim's disk check on a machine whose target is inactive, so a B whose promotion stopped
after Postgres was promoted asks too.

| The peer answers | Meaning | The idle machine |
| --- | --- | --- |
| `is_self: false` | Not promoted | Starts the target |
| `is_self: true` | Promoted | Stays idle |
| Nothing | Down, sealed, restarting or unreachable | Stays idle |

- **Only `is_self` counts.** An unpromoted peer keeps naming the machine that went down in
  `leader_address`, so the check ignores that field.
- **The stand-down record.** An operator can take the active role from a machine that keeps running,
  for maintenance or as a fence over SSH where the machine cannot be powered off. That command
  writes a durable record on the control volume before it stops the target. A machine with the
  record never takes the active role by itself. `resume` removes the record, and so does a later
  promotion of that machine. The release cannot write the record, because it also runs at every
  clean shutdown.
- **`resume`** is the manual path. An operator who has confirmed that the other machine was not
  promoted runs it on the idle machine, and it starts the target.
- **The same question guards the operator's commands.** `resume` refuses while the peer answers as
  leader. The promotion refuses while the old active machine's OpenBao still answers as leader.

**What a reboot of the active machine costs.** With the peer answering, the machine takes the active
role back on its first reconcile pass, which runs one minute after boot. Its OpenBao accepts writes
again 16 to 26 seconds after it starts, and the apps start after that. The whole sequence is not
measured yet. With no answer from the peer, the node stays down until the peer answers or an
operator runs `resume`: S3 is down, the node's OpenBao has no leader, and token renewals fail on
both machines. The tokens' 72 hours are the deadline, as they are for a promotion.

### OpenBao is promoted first

The peer's answer has to be true from the first step of a promotion. OpenBao's voter seat is
therefore the point where the active role changes hands, and both procedures promote OpenBao before
Postgres (see [Unplanned failover](#unplanned-failover) and [Planned
switchover](#planned-switchover)). Piri and Ingot still start after Postgres is promoted: Piri's
`init` reads the proof set from the database, and Ingot runs its migrations at start.

- **The unplanned promotion** removes B's permit, writes `peers.json` and restarts OpenBao. B
  answered as leader 0.35 seconds after the restart. A fence that stops a running A over SSH writes
  the stand-down record on A first.
- **The target starts after Postgres is promoted**, because the claim's disk check needs a primary's
  cluster.
- **The planned switchover** has A write its permit once OpenBao's leadership has moved, and
  releases the active role on A before it promotes B's Postgres. From the release on, A cannot act:
  its target is inactive, and the claim refuses on a disk with the permit. If B has not caught up,
  the script rolls back: it moves the leadership back, removes A's permit, writes B's again and
  starts the target on A. The rollback runs only while B's cluster still holds `standby.signal`. A
  promotion of Postgres that took effect, also one whose command timed out, is never rolled back.
- **The deploy lock.** The promotion holds it from its first step, so no reconcile pass runs while
  the script runs. The lock ends with the script. What protects a promotion that died is on the two
  disks.
- **An interrupted promotion.** The script must be safe to run again from any step. Until it has run
  again, at most one machine can take the active role.
  - Before B's Postgres is promoted, B's cluster holds `standby.signal` and the claim refuses on B.
    In a planned switchover A stays active until its release and cannot act after it.
  - After B's Postgres is promoted, B has the disk of a machine that was active. In a planned
    switchover A's non-voter answers `is_self: false`, and B takes the active role on its next
    reconcile pass. In an unplanned failover A is off, and B waits for the script or for `resume`.
  - B is the only machine that can take the active role in that state. It is OpenBao's voter and
    Postgres's primary by then, and its local state is clean, because the promotion cleans it before
    it promotes Postgres. Reconcile starts the apps without two things the script does: the check
    that the chain RPC and Central's registrar answer, and the start of Piri before Ingot. This path
    is designed and not measured.
  - The script still has to run again, because the virtual IP has not moved. It skips the cleanup on
    that run, because the apps may be running. A reboot in between follows [A machine that
    boots](#a-machine-that-boots).

### Joining and rejoining OpenBao

`join-openbao.sh` starts OpenBao before the join, when no permit exists yet, so the script opens the
gate itself. It first verifies that the control volume is mounted and that the store holds no data.

- **The test.** An empty directory is the wrong test. Every start of OpenBao writes `vault.db` and
  `raft/raft.db`, also on a store that was never initialised or joined, so a failed first attempt
  leaves files behind. The script searches both files for the key `core/seal-config` while OpenBao
  is stopped. The search relies on OpenBao 2.7.3 storing key paths as plain bytes in those files, so
  it has to be measured again before each OpenBao upgrade.
- **A store without the key holds nothing.** The script moves it aside, then starts OpenBao and
  joins. Moving it aside also clears a join that was interrupted before the leader's data arrived,
  which no later join can complete on the same files.
- **A store with the key holds data.** The key does not tell a non-voter of this node from an old
  voter, so the script refuses to start on it.
- **The join marker.** A join interrupted after the leader's data arrived leaves a store with the
  key. The script writes a durable marker before it opens the gate. A second run that finds the
  marker starts that store, which unseals by itself, and reads it back as a non-voter.
- **The rejoin** of the old active machine is a mode of the same script, which moves the old store
  aside and removes the permit. The runbook does both by hand today
  (`docs/runbook/add-machine-to-node.md`).

### Local state of Ingot and Piri

The machine that takes the active role from the other one cleans its local state during the
promotion, before it promotes Postgres. From that step its disk allows the claim, so reconcile can
start the target and the apps after a script that died. The cleanup therefore runs only while the
cluster still holds `standby.signal`, and a second run of the script skips it. A machine that loses
the active role cleans nothing, because a hard reset gives it no chance to. `resume` cleans nothing
either: the state on a machine that was active last is current.

- **Ingot: empty the data directory.** This is required. Ingot's recovery adopts the segment files
  it finds on disk. Files from an earlier term are shipped again as duplicates. When the other
  machine has since deleted a bucket and created one with the same name, the old bucket's catalog
  blocks are shipped into the new bucket's space. Both cases are read in the code and not
  reproduced. An empty directory loses nothing: every catalog block of an acknowledged write is in
  `ingot.catalog_journal`, written in the same transaction as the bucket's root, and Ingot rebuilds
  the unshipped segments from it at start. The cache refills from new writes only. The promotion
  deletes the directory's contents and keeps the directory, which is a bind mount.
- **Piri: delete five files by name.** They are `piri-config.toml`, `piri-init.stamp`,
  `piri-init.failed`, `piri-config.toml.before-init` and `allow-new-proof-set`. The entrypoint then
  runs `piri init --require-existing-proof-set`, which reads the proof set from the promoted
  database. A leftover `allow-new-proof-set` beside a missing configuration would let init create a
  second proof set. Everything else stays. That includes the keystore, where init imports the wallet
  key from OpenBao again over the same entry, and on staging the blobs, which live in the same
  directory.

### Limits

- **A machine that never reboots.** A frozen or partitioned A keeps the active role, and nothing
  here takes it away. The fence is the only protection: B is promoted only after A's power state
  reads back as off. A hardware watchdog on the active machine and the rule for a silent management
  controller are follow-up work.
- **A promotion without the fence.** The question to the peer is asked by a machine that boots. A
  machine that is running never asks it.
- **An A that boots during the promotion.** Between the fence and B's `peers.json`, B still answers
  `is_self: false`. An A that is powered on in that window takes the active role back, and B's guard
  can pass in the 16 to 26 seconds before A's OpenBao leads again. The window is short, because the
  promotion of OpenBao follows the fence at once and A's first reconcile pass runs a minute after
  its boot. Nothing closes it.
- **Both machines down after a failover.** A pair in its normal state is designed to recover by
  itself: the standby boots as a standby and answers once its OpenBao has unsealed. That case is not
  measured. After a failover and before the rebuild, both disks show a primary's cluster and no
  permit. Neither machine starts OpenBao, neither answers the other, and both stay idle until an
  operator runs `resume` on one of them. `resume` is not refused on the old active machine, and it
  would start the apps on the old database. The operator has to pick the machine that was active
  last. Postgres's timeline tells the two apart, and whether `resume` should compare it is open.

### Operating rules

- **A reboot of the active machine is a short outage.** Switch over first when the reboot is
  planned. Unattended OS updates ([sc-115](https://app.shortcut.com/filone/story/115)) must not
  reboot the active machine by themselves.
- **Never promote B because A is unreachable.** Promote after the fence has read back.
- **Start the active role only with `resume` or the promotion.** Never create a gate file, start the
  target or start one of the active role's containers by hand.
- **Finish an interrupted promotion before the old active machine is powered on.**
- **When both machines stay idle after an outage, run `resume` on the machine that was active
  last.**

### Measurements for the runtime role

**systemd 255 and Docker Engine 29.10.2** on Ubuntu 24.04 in a nested VM. The containers were
started with `docker run` and a bind mount. Each case ran once.

| Question | Result |
| --- | --- |
| Soft reboot: `/run` and the target | Files under `/run` survive; the target is inactive |
| Soft reboot: a tmpfs from `/etc/fstab`, mounted under `/var/lib` | Unmounted and mounted empty |
| Clean shutdown | The unit's `ExecStop` finishes before Docker stops; a container it stopped stays down |
| Containers that `ExecStop` did not stop | Docker restarts them at daemon start |
| Hard reset | `ExecStop` does not run; Docker tries to start every container |
| A container whose bind source is missing | One attempt at daemon start, exit 127, no retry within 3 minutes |
| The bind source restored, then `systemctl restart docker` | The container starts, with the target inactive |
| `restart: on-failure` | Restarts at daemon start after a non-zero exit, which Docker's kill at shutdown leaves |

**The gate in its Compose form**, on Ubuntu 24.04 on an EC2 instance. Each case ran once.

| Question | Result |
| --- | --- |
| A missing gate file with `create_host_path: false`, across a reboot and a hard reset | Refused at boot, not retried, no path created |
| `docker start` and `docker compose up -d` by hand | Refused |
| An active unit ordered after `docker.service`, through `systemctl restart docker` | Stays active; `ExecStop` does not run |
| `up --remove-orphans` with a service that an override file leaves out | Its container is left alone |

**OpenBao 2.7.3**, two members with staging's configuration and transit auto-unseal, on one Docker
host.

| Question | Result |
| --- | --- |
| `docker stop` of the leader, 22 runs | 1.0 to 2.4 s, exit 0, also with the seal's OpenBao unreachable |
| `docker stop` of the non-voter, 5 runs | 0.3 to 0.4 s, exit 0 |
| `docker start` of the leader, 21 runs | Unsealed after 0.2 s, leader again after 15.8 to 26.5 s |
| The non-voter after the leader returns | Follows it 0.3 s later with no action and stays a non-voter |
| A token renewal sent to the non-voter | Forwarded while the leader is up; redirected to the leader's address, and failing, while it is down |
| `sys/leader` of an unpromoted member on the peer link | `is_self: false` with the leader up, stopped for 75 s, and after the member's own restart |
| The same after `peers.json` and a restart | `is_self: true` after 0.35 s |
| A sealed or restarting member | Refuses the connection |
| More than 2,800 samples through three restarts and the promotion | No unpromoted member answered as leader, and no promoted one as a follower |

**The store of an OpenBao that joins**, with OpenBao 2.7.3 and staging's configuration on one Docker
host.

| Question | Result |
| --- | --- |
| A start on an empty directory, never initialised or joined | Writes `vault.db`, `raft/raft.db` and `raft/snapshots`, with no node name, address or `core/` key in them |
| A join that fails: leader unreachable or hung, wrong certificate, the seal's OpenBao paused, seal token revoked | Leaves only those files; the leader never lists the joiner, and nothing retries by itself |
| A second join once the leader and the seal's OpenBao answer | Succeeds on the same store |
| A join stopped within 20 ms of returning | `raft.db` names both machines and holds no data; the store stays sealed, and every later join fails with "cluster already has state" |
| An empty directory in place of that store | Joins at once, with no `remove-peer` on the leader |
| A join stopped 1 to 3 s after returning | Holds the leader's data and unseals by itself at the next start |
| `core/seal-config` in `vault.db` or `raft/raft.db` | Present in every store that held data, absent in every other |

### Open points of the runtime role

- **Provisioning a new node with two machines.** `provision-platform.sh` starts OpenBao and Postgres
  on empty stores, which the gates and the claim refuse. It needs a first-machine form of the claim.
- **`postgres-init` on a standby.** It runs `ALTER ROLE`, which a read-only standby refuses, so it
  has to leave the Compose project while the Postgres gate is open for a replica.
- **Alerts.** "Appliance container is not running" would page for a container whose gate is closed,
  on a machine that ran it before (read from infra-central at a0e61f6). The rule has to skip such a
  container on a machine without the active role. The active role also needs a metric, so that an
  alert can fire when a node has no active machine, or two.
- **The blob sync on staging.** The sync that [sc-1553](https://app.shortcut.com/filone/story/1553)
  adds writes in one direction, so it is one more single-writer service that has to follow the
  target.
- **Ingot.** Staging runs one commit past the one read here. A sealed, unshipped segment that has
  neither journal rows nor a file is retired with a warning, which can only affect segments sealed
  before the journal existed. A query before the first promotion confirms that none exists.
- **To confirm in the staging drill.** A fenced A that boots with B promoted stays idle after a hard
  reset, a clean reboot and a soft reboot. A rebooted A with B unpromoted takes the active role
  back, and the drill measures how long that takes. The same holds after both machines boot
  together. The gate directory's tmpfs, nested under `/run`, is empty after a soft reboot. Postgres
  removes `standby.signal` at promotion. A planned switchover that is stopped after each of its
  steps leaves at most one machine that can take the active role, and completes when the script runs
  again. After the release, A's OpenBao starts again as a non-voter without a reboot.
