# Erasure coding: tentative task list by repo

Drawn from [rfc-checklist.md](./rfc-checklist.md) and the [RFC draft](../../2026-12-erasure-coding.md), updated 7 December 2026. Items marked *later* are outside the MVP.

## ingot

- Write path: cut each part or PutObject body into stripe chunks of k × `max_blob_size` and encode them with the shared coding library. Call `/stripe/add`, stream the n pieces, conclude the n `/http/put` receipts, wait for the `/stripe/accept` receipt, check its S against the one computed from the piece digests, and record S in the manifest. Fail the write when the receipt is a failure.
- Catalog: a coded body lists its stripes, as S and plaintext offset pairs, in place of blobs, and a long list continues in extent blocks under a new extent union key, `/stripeextent/0`, next to `/blobextent/0`. The manifest of a coded body is written under a new manifest union key, `/objectmanifest/2`, and holds a stripe list and no blob list, so the key says which kind of body the entry holds.
- Encrypt each stripe chunk as a blob is encrypted today and code the whole envelope. Key the encryption parameters row by S and the location rows by piece digest, and delete the row for S when the stripe is removed.
- Store each stripe record as a block in the catalog blockstore, linked from the stripe extent by S, so it ships with the catalog segments.
- Read path: load the stripe record from the catalog blockstore, map the plaintext range onto the envelope and then onto at most one range in each data piece, and fetch them in parallel. When a data piece fails, read the rows that hold the rest of the range from k of the remaining pieces, data pieces before parity, and decode. Rely on the envelope's GCM tags to check ranges. Checking whole pieces against their digests belongs to repair.
- Recover a read after part of the response is sent. Keep the offset of the last byte checked and sent. When a piece fails, ask for it from another location that holds it, when there is one, then read the rest of the range from k other pieces with the library's degraded reader, and close the connection only when fewer than k pieces can be read.
- Open the pieces of the first stripe in the range before answering, and fail with a `ServiceUnavailable` error (503) when fewer than k can be opened.
- When an encryption chunk fails to decrypt, fetch one parity piece's cells for its rows and decode with each data piece left out in turn until it decrypts. Read the rest of the stripe without the piece left out, do not use its node again in the request, log it, and keep its location. When no choice decrypts, fail the read and log the stripe as needing repair.
- Fail over between a digest's locations in one place, the read tier: it returns one reader that moves to the next location from the byte reached when a node does not answer, stalls, or answers `NotAllocated` or `InternalServerError`, tries each location once, and fails the read on any other error. Log a `NotAllocated` answer and keep the location. Remember, for the rest of the request, a node that did not answer, stalled or reported an internal error, and skip a node that answered `NotAllocated` for that piece only. Wait 5 seconds for a first byte and 15 seconds for a stalled stream, both settings.
- Count stripe reads by outcome (healthy, degraded, unreadable) and piece failures by reason (wrong bytes included) and node.
- Keep a stripe's piece locations in one table, apart from blob locations, written in one statement and deleted when the stripe is removed.
- Delete path: call `/stripe/remove` wherever a body is retired today (version delete, overwrite, abort, bucket delete).
- Ship catalog CAR segments and their index blobs as copies, whatever their size.
- A scheme setting: when set, every new write in the region is coded; when unset, writes stay plain blobs.
- Store stripe chunks under 5 MiB with the copies scheme: send the bytes to each of the c nodes, and read from one copy, taking the copies in a random order for each read. With the scheme setting on, call `/stripe/add` for everything and never `/blob/add`.
- Count the bodies that refer to each S, as `blob_refs` counts references to a blob's digest, and call `/stripe/remove` when the last one goes. Keep no count for a piece.
- Add and release stripes with tasks of their own, on a queue separate from the blob queue, sharing the pending reference, expiry and release grace logic. Carry the kind from the manifest to the claims, so the commit that drops the last claim queues the release on the right queue.
- Cache the k data pieces of each stripe a PutObject writes, each under its own digest, once the stripe is accepted, and one file for a stripe of copies. When a stripe is released, evict each of its piece digests, leaving a file while a piece of another stripe, in any space, or a blob still names the digest.
- Compute S once the pieces are uploaded and record a pending reference to it before concluding the puts. For one S, never conclude a write and run a removal at the same time, and have a removal do nothing while any reference remains.
- Record the location of each piece from the `/stripe/accept` receipt. For a stripe the space already holds, these are the locations of the pieces it holds, which may be on other nodes than the write sent to.
- When a node cannot be reached, fail the S3 write so the S3 client retries.
- When `/stripe/add` fails with `NoRoutingPolicy` or `InsufficientFailureDomains`, fail the S3 write and report a configuration error: the region's scheme and the space's routing policy do not fit. When it fails with `CandidateUnavailable`, fail the write as for the same error from `/blob/add`: the policy fits and too few of its nodes are taking data.
- Count logical stored bytes added and removed per space and hour, and report them with `/s3/usage/report`, which already carries decoded egress. Logical bytes are the S3 object size of every version, plus multipart parts from upload until they are replaced, left out at Complete or aborted, as AWS bills them. Count them for every bucket, whatever the scheme, never piece bytes.
- *Later:* very small objects stored in the catalog, in an inline extent arm.

## sprue

- `/stripe/add`:
  - validate the scheme and its parameters, the stripe chunk size, the digest code, the nonce and the space's policy, with the error names in the RFC
  - place n digest-less allocations by the placement rule (c copies in c separate domains for the copies scheme), with each allocation's cause the `/stripe/add` task link
  - derive one put key for the stripe from the `/stripe/add` task link, as in the trailer hash RFC
  - when a node refuses or does not answer, keep the allocations that worked and place only the failed slots, until every slot is allocated or the nodes run out
  - reject the allocations made when the add fails
  - issue the `/stripe/accept` invocation and promise it in the receipt
- `/stripe/accept`, run by sprue once every put of a stripe is concluded:
  - record each concluded put and its reported digest, and accept nothing until all n are in
  - fail with `PutFailed` when a put is concluded with a failure, and with `DigestMismatch` when copies were put with different digests
  - when the reported digests give an S the space already holds, accept nothing, reject the new allocations, and succeed with S and the locations of the pieces the space holds
  - otherwise accept every piece on its node, store the record and placement, and succeed with S and the location commitments
  - retry an accept on a node that cannot be reached for a short time, and fail with `PieceNotAccepted` when it still does not answer or when a node refuses a piece
  - on any failure, reject the allocations that were not accepted
  - return the receipt in the `/ucan/conclude` response that completes the stripe, and serve it by task link
- For one S in one space, accept and remove one at a time.
- At a pending stripe's deadline, fail its `/stripe/accept` with `StripeExpired` and reject its allocations.
- `/stripe/remove`: remove the stripe record and release every piece, with the `/stripe/remove` invocation as the cause of each `/blob/release` and the stripe record in the release's metadata. Idempotent and scoped to the space, with a final receipt.
- `/index/add` accepts an index that is a piece of a stripe the space holds, as well as a blob listed in the space.
- Count references per space, node and digest across plain blobs and stripe pieces, so `/blob/remove` and `/stripe/remove` release a node's claim only when nothing else in the space refers to it.
- Keep pieces apart from the space's blobs, so `/blob/remove` with a piece digest does nothing to a stripe. When a put's allocation was made for a `/stripe/add`, record the put against the pending stripe, and neither accept it as a blob nor list it in the space.
- Store stripe records and placement in new tables in sprue's Postgres, for repair. Ingot keeps its own copy of each record in its catalog, so the MVP needs no command to fetch records from sprue.
- Store a failure domain path (region, site, enclosure, disk) on each routing policy candidate, and the policy's spread level. Place a stripe's pieces across that level, at most m to a domain, evenly spread, and never two on one node. Refuse `/stripe/add` with `NoRoutingPolicy` for a space with no policy, with `InsufficientFailureDomains` when the policy has no level or its candidates cannot hold the stripe by the rule, and with `CandidateUnavailable` when they could but too few are taking data. Refuse a `/routing/put` that sets a level some candidate's path does not reach, with `InvalidPath`.

## libforge

- Capability definitions for `/stripe/add`, `/stripe/accept` and `/stripe/remove`: the scheme union in the add arguments, one promise on the `/stripe/accept` task in the add receipt, and S with the location commitments in the accept receipt.
- The error names of `/stripe/accept`: `PutFailed`, `DigestMismatch`, `PieceNotAccepted`, `StripeExpired` and `StripeExists`.
- `/blob/release` documented with its second cause, a `/stripe/remove` invocation, with the stripe record in the release's metadata under the key `record`.
- A failure domain path in the routing policy candidate, and a spread level in the `/routing/put` arguments.
- The `InvalidPath` error name for `/routing/put`.
- A `stored` list in the `/s3/usage/report` arguments: logical bytes added and removed per space and hour, tuple encoded like the object counts, as totals that only grow.
- The stripe record type: a keyed union with one arm per scheme, Reed-Solomon and copies (one digest and the number of copies), generated with cbor-gen, decoded through a wrapper that fails on unknown keys, and S computed as its DAG-CBOR CID.
- The coding library, as the package `libforge/erasure`: streaming interleaved encode, piece lengths for the short last row, range-read planning, degraded decode, and the cell size rule.
- A degraded range reader in the coding library: a range read from the rows of any k pieces, with the cells of missing data pieces rebuilt a row at a time.
- An error from the coding library that names the slot of the piece that failed to read or write, so a reader can drop that piece and carry on.

## piri

- `/blob/release` accepts a `/stripe/remove` invocation as its cause, with the stripe record in the metadata of the release. The node checks that the invocation is valid and rooted at the release's space, that the link of the record in the metadata is the stripe it names, and that the record lists the release's digest.
- *Later:* a way to release accepted pieces of a stripe that failed partway through its accepts.
- Test digest-less allocate, PUT, accept and aggregation end to end for blobs of 1 byte and of a few hundred bytes, the sizes of the smallest copies. The code has no minimum size, and nothing tests it.
- Regions that code need a piri that includes #259, which lets the piece commitment cover blobs under 65 bytes.
- Fix piece removals that revert on chain ([FIL-1657](https://linear.app/filecoin-foundation/issue/FIL-1657)).
- Run with the 8 MiB aggregation threshold ([FIL-1656](https://linear.app/filecoin-foundation/issue/FIL-1656)). Not needed for the MVP, but needed before the compaction cost of small pieces can be measured.

## hilt

- Add `/stripe/add` beside `/blob/add` in the catalog write grants, and `/stripe/remove` beside `/blob/remove` everywhere it is granted, cleanup delegations included. Keep the blob commands.
- Take a failure domain path for each node, and the spread level, in the admin API that sets a provider's routing policy, and pass them to `/routing/put`.
- Store the logical stored bytes from `/s3/usage/report` and serve stored bytes as added minus removed, beside the object counts.

## smelt

- Run enough piri nodes to hold a stripe, with a routing policy that gives each its own enclosure in its failure domain path. RS 8+4 needs 12, so a smaller local scheme such as RS 2+1 or 4+2 keeps the stack light.

## infra-nodes and infra-central

- Run enough storage nodes in each development stack to hold a stripe of a smaller scheme, such as RS 4+2, each with its own enclosure in its failure domain path.
- Configure the failure domain path of each deployed node, and the spread level, in its provider's routing policy.
  - infra-nodes: declare each node's path where the node is configured, and send it with the node's onboarding request.
  - infra-central: onboarding takes the path of the node being onboarded and the region's spread level, keeps the recorded path of every node already in the region, and passes them all to hilt, since setting a provider's nodes replaces the whole policy. Until then it passes none, which suits regions that store plain blobs.
- Configure the scheme in Ingot for regions that code: RS 8+4 with a 1 MiB cell cap. Regions without it stay on plain blobs.
- Give sprue's Postgres the same replication and backups as the other infra-central databases, since it now holds stripe records.
- Set the aggregation threshold once FIL-1656 is settled.

## forge-perf

- Throughput on many small objects, which decides when inline objects are worth building.
- Read cost of 1 MiB cells against 4 MiB cells.
- Degraded-read latency.
- The cost of compacting aggregates as small pieces are removed.

## ucan-protocol-specs

- `/stripe/add`, `/stripe/remove`, the stripe record, the failure domain path and spread level in the routing spec, and stored bytes in the usage report, once the implementation has landed.

## For the repair RFC

- Repair, balancing and proactive checks of pieces, through sprue.
- How Ingot learns that repair has moved a piece: an indexer and IPNI node, or a placement query at sprue.

## Not needed for the MVP

- indexing-service. Ingot reads through its own location table. *Later:* the stripe record in the index.
- guppy. *Later:* a client of the shared coding library.
