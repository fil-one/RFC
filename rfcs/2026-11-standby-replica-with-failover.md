# RFC: A standby replica with automated failover for Forge Appliances

**Status:** Proposal

## Authors

- [Miroslav Bajtoš](https://github.com/bajtos)

## Introduction

Initially, we designed our appliance to run on a single machine. While that makes it easy to deploy
our software stack for the region providers, it cannot meet our uptime and durability requirements.
When that machine dies, the region's S3 endpoint stays down until we rebuild the appliance on new
hardware, as the [disaster recovery RFC ](./2026-10-appliance-layout-and-disaster-recovery.md)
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

A virtual IP behind the provider's NAT is the preferred entry point. The NAT
forwards ports 80 and 443 to one private address, and the active machine
claims that address when it takes the role. The address is never part of a
machine's static network configuration.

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
and automated switchover.

The leader is the machine that holds the Postgres primary. OpenBao elects its own leader among the
three voters, which can be any of them.

The witness is a small third machine that runs only an etcd member and an OpenBao voter.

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
