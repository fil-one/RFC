# Erasure coding: tentative task list by repo

Drawn from [rfc-checklist.md](./rfc-checklist.md) and the [RFC draft](../../2026-12-erasure-coding.md), updated 7 December 2026. Items marked *later* are outside the MVP.

## ingot

- Write path: cut each part or PutObject body into stripe chunks of k × `max_blob_size` and encode them with the shared coding library. Call `/stripe/add`, stream the n pieces, conclude the n `/http/put` receipts, wait for the n `/blob/accept` receipts, compute S from the piece digests, and record S in the manifest.
- Catalog: a coded body lists its stripes, as S and plaintext offset pairs, in place of blobs, and a long list continues in extent blocks under a new extent union key, `/stripeextent/0`, next to `/blobextent/0`. The entry says which kind of body it holds.
- Encrypt each stripe chunk as a blob is encrypted today and code the whole envelope. Key the encryption parameters row by S and the location rows by piece digest, and delete the row for S when the stripe is removed.
- Store each stripe record as a block in the catalog blockstore, linked from the stripe extent by S, so it ships with the catalog segments.
- Read path: load the stripe record from the catalog blockstore, map the plaintext range onto the envelope and then onto at most one range in each data piece, and fetch them in parallel. When a data piece fails, fetch parity for only the rows it covers and decode. Check whole pieces against their digests, and rely on the envelope's GCM tags for ranges.
- Recover a read after part of the response is sent. Keep the offset of the last byte checked and sent. When a piece fails, ask for it again from the same location, then from another, then read the rest of the range from k other pieces with the library's degraded reader, and close the connection only when fewer than k pieces can be read.
- When an encryption chunk fails to decrypt, fetch one parity piece's cells for its rows and decode with each data piece left out in turn until it decrypts. Treat the piece left out as missing and forget its location. Fall back to whole pieces, checked against their digests, when no choice decrypts.
- Delete path: call `/stripe/remove` wherever a body is retired today (version delete, overwrite, abort, bucket delete).
- Ship catalog CAR segments and their index blobs as copies, whatever their size.
- A scheme setting: when set, every new write in the region is coded; when unset, writes stay plain blobs.
- Store stripe chunks under 5 MiB with the copies scheme: send the bytes to each of the c nodes, and read from any one copy. With the scheme setting on, call `/stripe/add` for everything and never `/blob/add`.
- Count the bodies that refer to each S, as `blob_refs` counts references to a blob's digest, and call `/stripe/remove` when the last one goes.
- Compute S once the pieces are uploaded and record a pending reference to it before concluding the puts. For one S, never conclude a write and run a removal at the same time, and have a removal do nothing while any reference remains.
- Keep every location given for a piece and add new ones to them. Try a piece's locations in turn on read, and forget one that no longer holds the piece.
- When a node cannot be reached, fail the S3 write so the S3 client retries.
- When `/stripe/add` fails with `NoRoutingPolicy` or `InsufficientFailureDomains`, fail the S3 write and report a configuration error: the region's scheme and the space's routing policy do not fit. When it fails with `CandidateUnavailable`, fail the write as for the same error from `/blob/add`: the policy fits and too few of its nodes are taking data.
- Count logical stored bytes added and removed per space and hour, and report them with `/s3/usage/report`, which already carries decoded egress. Logical bytes are the S3 object size of every version, plus multipart parts from upload until they are replaced, left out at Complete or aborted, as AWS bills them. Count them for every bucket, whatever the scheme, never piece bytes.
- *Later:* very small objects stored in the catalog, in an inline extent arm.

## sprue

- `/stripe/add`:
  - validate the scheme and its parameters, the stripe chunk size, the digest code, the nonce and the space's policy, with the error names in the RFC
  - place n digest-less allocations by the placement rule (c copies in c separate domains for the copies scheme), with each allocation's cause the `/stripe/add` task link
  - derive one put key for the stripe from the `/stripe/add` task link, as in the trailer hash RFC
  - collect the concluded receipts
  - once all n pieces are accepted, encode the stripe record and store it
- When a stripe completes with an S the space already holds, keep the existing record and placement, and release every new piece whose node does not already hold that digest for the stripe. For one S in one space, complete and remove one at a time.
- For the copies scheme, require every slot to be accepted with the same digest, and otherwise treat the stripe as incomplete at once.
- Time out incomplete stripes and remove their accepted pieces.
- `/stripe/remove`: remove the stripe record and release every piece. Idempotent and scoped to the space, with a final receipt.
- Count references per space, node and digest across plain blobs and stripe pieces, so `/blob/remove` and `/stripe/remove` release a node's claim only when nothing else in the space refers to it.
- Keep pieces apart from the space's blobs, so `/blob/remove` with a piece digest does nothing to a stripe. When a put's allocation has a `/stripe/add` cause, record the accepted piece against the pending stripe and do not list it in the space.
- Store stripe records and placement in new tables in sprue's Postgres, for repair. Ingot keeps its own copy of each record in its catalog, so the MVP needs no command to fetch records from sprue.
- Store a failure domain path (region, site, enclosure, disk) on each routing policy candidate, and the policy's spread level. Place a stripe's pieces across that level, at most m to a domain, evenly spread, and never two on one node. Refuse `/stripe/add` with `NoRoutingPolicy` for a space with no policy, with `InsufficientFailureDomains` when the policy has no level or its candidates cannot hold the stripe by the rule, and with `CandidateUnavailable` when they could but too few are taking data. Refuse a `/routing/put` that sets a level some candidate's path does not reach, with `InvalidPath`.

## libforge

- Capability definitions for `/stripe/add` and `/stripe/remove`, with the scheme union in the arguments and a list of accept promises in the receipt.
- A failure domain path in the routing policy candidate, and a spread level in the `/routing/put` arguments.
- The `InvalidPath` error name for `/routing/put`.
- A `stored` list in the `/s3/usage/report` arguments: logical bytes added and removed per space and hour, tuple encoded like the object counts, as totals that only grow.
- The stripe record type: a keyed union with one arm per scheme, Reed-Solomon and copies (one digest and the number of copies), generated with cbor-gen, decoded through a wrapper that fails on unknown keys, and S computed as its DAG-CBOR CID.
- The coding library, as the package `libforge/erasure`: streaming interleaved encode, piece lengths for the short last row, range-read planning, degraded decode, and the cell size rule.
- A degraded range reader in the coding library: a range read from the rows of any k pieces, with the cells of missing data pieces rebuilt a row at a time.
- An error from the coding library that names the slot of the piece that failed to read or write, so a reader can drop that piece and carry on.

## piri

- No protocol changes for the MVP.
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
