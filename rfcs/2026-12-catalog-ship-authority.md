# RFC: Hilt authorizes catalog ships after the key's chain lapses

Status: Experimental

## Authors

- [Alan Shaw](https://github.com/alanshaw)

## Motivation

Ingot ships each bucket's catalog to Forge in the background. A write commits catalog blocks to a local log and journals them in Postgres (`ingot.catalog_journal`); the log seals a segment after 5 seconds, and a `queue-bucket.ship` task sends it with `/blob/add` (or `/stripe/add` in a region that codes) and then `/index/add`.

The ship has no request of its own, so it signs with a chain captured in memory from the bucket's most recent write. That chain runs through the access key that made the write: the bucket's root delegation, the tenant's grant to the key, and the key's delegation to Ingot. When any link stops being valid before the segment ships, the ship has no authority, and the segment waits in the journal until the bucket's next write. The link stops being valid when:

- **Hilt revokes the key's grants.** Deleting a key, writing a bucket policy, removing a principal and disabling a tenant all revoke them. A segment sealed within a ship window of the revocation does not ship.
- **The key expires.** A key with an expiry caps its delegations at that time, so a write just before it leaves the ship seconds of authority.
- **Ingot restarts.** The capture is lost, and a segment left unshipped has no chain at all.

No data is lost: the journal keeps every unshipped block, and the next write ships them. But a bucket that gets no next write never ships, and its journal raises the stalled-shipping alert. A disabled tenant's buckets are the common case. On staging, about 340 ships for one end-to-end suite failed this way in a week in late November 2026, because the suite deletes its keys and rewrites policies straight after writing.

Ingot must not hold standing write authority over a space that does not run through a live access key. Write authority is issued through access keys so that removing a key removes it, and a delegation Ingot holds independently of any key would undo that.

## Goals

- A segment sealed from a write that Hilt authorized ships, whatever happens to the key afterwards, as long as its ship succeeds within an hour.
- Ingot never holds `/blob/add` authority over a space beyond the key's chain, except authority to add one named blob of a segment, for 2 minutes.
- Nothing depends on verifiers ignoring revocations. Ships keep working once Sprue and Piri enforce them.
- No change to the UCAN revocation protocol, and no invocations from Hilt to Ingot.

## Design

The key's chain stays the ship's authority. Ingot stores the chain of the bucket's latest write, so it survives a restart, and every ship uses it. When it has lapsed and no write has come since, Ingot presents it to Hilt, once for each blob the ship adds, just before adding it. Hilt checks that the chain was valid until recently and returns delegations, signed by the tenant and lasting 2 minutes, that allow adding exactly that blob.

```mermaid
sequenceDiagram
    participant Client as S3 client
    participant Ingot
    participant Hilt
    participant Swarf
    participant Sprue

    Client->>Ingot: PutObject (key K)
    Ingot->>Ingot: commit, journal blocks and K's chain
    Note over Hilt,Swarf: K is deleted
    Hilt->>Swarf: /ucan/revoke (K's grants)
    Swarf--)Ingot: firehose: revocation

    Note over Ingot: segment seals, K's chain is revoked
    Ingot->>Hilt: /s3/catalog/authorize (lapsed chain, CAR)
    Hilt->>Swarf: GET /revocation/{cid}
    Swarf--)Hilt: recorded_at
    Hilt--)Ingot: /blob/add, 2 min, pinned to the CAR
    Ingot->>Sprue: /blob/add (CAR)
    Ingot->>Hilt: /s3/catalog/authorize (lapsed chain, index)
    Hilt--)Ingot: /blob/add and /index/add, 2 min, pinned to the index
    Ingot->>Sprue: /blob/add (index), /index/add
```

### Ingot keeps the bucket's latest chain

The commit that journals a batch of catalog blocks also stores the chain the write was authorized with on the bucket's row in Postgres, replacing the one there when the new chain grants the ship's command. A key that may only delete commits catalog blocks too, but its chain holds no `/blob/add`, so it leaves the stored chain in place. The ship reads it from there, in place of the in-memory capture, and ships every unshipped segment with it, as the in-memory capture does today. The chain is delegations to Ingot, which only Ingot can use, so storing it gives nothing to anyone who reads the table.

Each write refreshes the chain, so a bucket that keeps being written to never needs Hilt, and a restart no longer leaves segments without authority. Ingot asks Hilt only when the stored chain has expired or names a delegation Ingot has seen revoked, which happens once per bucket after its last write before a revocation or an expiry. A later write stores a fresh chain, and the remaining segments ship with it.

### The command

`/s3/catalog/authorize` is a new command Ingot invokes on Hilt, on the route that carries the other `/s3/*` commands. The subject is the bucket's space. The lapsed chain travels in the invocation's container.

```jsonc
{
  "iss": "did:web:ingot.example.com",
  "aud": "did:web:hilt.example.com",
  "sub": "did:key:zBucketSpace",
  "cmd": "/s3/catalog/authorize",
  "args": {
    // the chain the segment's writes were authorized with, root first;
    // the delegations travel in the container
    "chain": [{ "/": "bafyRoot" }, { "/": "bafyTenantToKey" }, { "/": "bafyKeyToIngot" }],
    // the blob the next step adds: here the segment's CAR
    "blob": { "digest": { "/": { "bytes": "EiCarDigest" } }, "size": 4194304 }
    // the index's step adds the index blob and names it here too, for /index/add:
    // "index": { "/": "bafyIndexCar" }
  }
}
```

Ingot asks for what each step of the ship needs, just before the step: one invocation for the CAR's add, and a second for the index's add and its `/index/add`. Each step's authority is issued when the step starts, so a slow CAR upload cannot use up the time the index's step has.

### What Hilt checks

Hilt issues delegations only when all of these hold:

1. **The issuer serves the bucket.** It is the registered provider of the bucket's tenant, and the subject is the space of a bucket that still exists.
2. **The chain is the tenant's.** Its root is the bucket's root delegation (space to tenant), the next link is signed by the tenant, and the chain grants the issuer, over the space, every command the step needs: `/blob/add` (or `/stripe/add`), and `/index/add` when the request names an index. Hilt verifies every signature.
3. **The chain lapsed recently.** Its lapse time is the earliest of every link's expiry and of the `recorded_at` of any revocation of a link, which Hilt reads from Swarf. Hilt requires the lapse time to be in the past and no more than an hour ago. A chain still valid gets nothing: Ingot should use it.
4. **The tenant can still sign.** Its did:plc is active. A disabled tenant passes: the writes in the segment were made while it was enabled. A deleted tenant fails, and its buckets are gone with it.

### What Hilt returns

For each command the step needs, one delegation from the tenant to the issuer over the space, expiring in 2 minutes, with a policy that limits it to the request's blob and index. Ingot uses them at once, so the lifetime only has to cover the invocations of one step, plus clock skew between Hilt and Sprue. The PUT of the bytes to the storage node needs no delegation.

The policies:

- `/blob/add` and `/stripe/add`: the blob's digest and size equal the requested blob's.
- `/index/add`: the index link equals the requested one.

Hilt returns them with the bucket's root delegation, so the chain runs root, tenant to Ingot. It does not store them. They can add only the named blob, for 2 minutes, so there is nothing worth revoking later.

Ingot uses the delegations for that step and drops them. Its local fast path already refuses any chain the access key did not issue, so they cannot authorize an S3 request.

### When the ship fails

A ship that fails retries with its current backoff, capped at 5 minutes, and asks Hilt again for each step of every attempt. After an hour from the lapse, Hilt refuses, and the segment waits for the bucket's next write, as every segment does today. The stalled-shipping alert keeps reporting it.

## Security considerations

- **A compromised Ingot.** It could obtain, for any bucket whose key lost its grants within the hour, authority to add blobs it names by digest. It already holds every live key's cached chain for the day, which grants far more. Hilt logs each issuance with the bucket, the chain's key and the digests.
- **A revoked key.** A key that is deleted because it leaked gains nothing: every delegation Hilt issues here goes to Ingot, and a request signed with the key is still refused.
- **Writes after the revocation.** Ingot drops a key's cached authorization when the revocation reaches it, so later writes go to Hilt and are refused. A write that was already in flight can commit afterwards with the lapsed chain, and Hilt authorizes its ship. Its data reached Ingot under authority that was valid when the request started.
- **The window.** One hour bounds how long after a revocation Ingot can still add catalog blobs for that key's writes. It covers the ship's retries and is configurable on Hilt.

## Alternatives considered

### A standing tenant-issued `/blob/add` on every authorize

[fil-forge/hilt#165](https://github.com/fil-forge/hilt/pull/165) and [fil-forge/ingot#513](https://github.com/fil-forge/ingot/pull/513) issue Ingot a tenant-signed `/blob/add` over the bucket with every authorize, lasting as long as the key's delegations, about 28 hours. It needs no new command and no round trip at ship time, and it already passes an end-to-end test.

It gives Ingot general `/blob/add` over the space for a day after the key is deleted. Hilt does not store it, so it cannot revoke it, and revoking the tenant's own grant would cut off the tenant itself.

It also leaves two of the cases in [Motivation](#motivation) unsolved:

- **A key with an expiry.** The tenant's delegation expires a second before the key's own delegations, which are capped at the key's expiry. A write just before the key expires leaves both lapsed by the time the segment seals, 5 seconds later.
- **A restart.** Ingot keeps the tenant's delegation in the same in-memory capture as the key's chain, so a restart loses both, and the segment waits for the next write.

Storing the capture in Postgres, as this RFC does, would fix the restart, but not the expiry.

### A notice period on revocations

The revoker sets an `effective` time on `/ucan/revoke`, a little in the future. Swarf streams the revocation at once, verifiers enforce it from that time, and Ingot ships in between. Every holder of a chain gets the same warning, which would help other services finishing work in flight.

The [UCAN revocation spec](https://github.com/ucan-wg/revocation) has no such field, so it is an extension that Swarf and every verifier must implement. It does not cover key expiry or a restart, and the notice must be short, which leaves a failed ship stranded.

### Hilt asks Ingot to flush before revoking

Hilt invokes Ingot to seal and ship the affected buckets before it publishes. Ingot would need to accept invocations, and Hilt to hold a delegation to make them. Today only Ingot calls Hilt.

### Ingot ships when the revocation arrives

Ingot sees the revocation on the firehose and ships the affected buckets on the chain before applying it. This works today only because Sprue and Piri do not check revocations, and it stops working when they do.

### Accept the gap

Leave segments to ship with the next write, and stop alerting for disabled tenants. It costs nothing to build, and a disabled tenant's catalog stays only in Ingot's journal until the tenant writes again.

## Open questions

- Whether Sprue's validator applies a delegation's policy to the arguments of `/blob/add`, `/stripe/add` and `/index/add`, and which selector names the digest in `/stripe/add`.
- Whether Hilt reads revocation times from Swarf on each call, or keeps its own record of when it revoked each grant (it deletes its revocations owed once they are published).
- The window and the delegation lifetime: one hour and 2 minutes are first values.
- Whether Sprue checks the `/blob/add` chain again when Ingot concludes the PUT. If it does, a step's lifetime must also cover the upload.
- Whether Hilt should limit the rate of issuances per bucket.

## Evaluation criteria

- On staging, the end-to-end suites' catalog ships stop failing for lack of authority, and the disabled tenant's bucket ships its last segment.
- `ingot_catalog_journal_oldest_age_seconds` no longer climbs for buckets whose keys were revoked after their last write.
- Hilt's issuance log shows calls only for buckets whose key lost its grants or expired after the bucket's last write: none in the usual case, and at most one fallback per stranded segment.

## References

- [UCAN revocation](https://github.com/ucan-wg/revocation)
- [Revocation checking](https://github.com/fil-forge/ucan-protocol-specs/blob/main/revocation.md)
- [fil-forge/hilt#125](https://github.com/fil-forge/hilt/pull/125): tenant-issued delegations for the gateway's cleanup commands
- [fil-forge/hilt#165](https://github.com/fil-forge/hilt/pull/165) and [fil-forge/ingot#513](https://github.com/fil-forge/ingot/pull/513)
