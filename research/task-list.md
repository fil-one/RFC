# Erasure coding: tentative task list by repo

Drawn from [rfc-checklist.md](./rfc-checklist.md) on 1 December 2026. Items marked *later* are outside the MVP.

## ingot

- Write path: cut each part or PutObject body into chunks of k × `max_blob_size` and encode them with the shared coding library. Call `/stripe/add`, stream the n pieces, conclude the n `/http/put` receipts, wait for the n `/blob/accept` receipts, compute S from the piece digests, and record S in the manifest.
- Catalog entry for a stripe: a new arm of the blob extent union, `/stripeextent/0`, next to `/blobextent/0`.
- Encrypt each stripe chunk as a blob today and code the whole envelope. Key the encryption parameters row by S and the location rows by piece digest, and delete the row for S when the stripe is removed.
- Store each stripe record as a block in the catalog blockstore, linked from the stripe extent by S, so it ships with the catalog segments.
- Read path: load the stripe record from the catalog blockstore, map the byte range onto pieces, fetch from up to k pieces, decode when a piece is missing, and check each piece.
- Delete path: call `/stripe/remove` wherever a body is retired today (version delete, overwrite, abort, bucket delete).
- Ship catalog CAR segments and their index blobs as plain blobs in the MVP, as today.
- A scheme setting: when set, every new write in the region is coded; when unset, writes stay plain blobs.
- When a node cannot be reached, fail the S3 write so the S3 client retries.
- Count logical stored bytes added and removed per space and hour, and report them with `/s3/usage/report`, which already carries decoded egress. Logical bytes are the S3 object size of every version, plus multipart parts from upload until they are replaced, left out at Complete or aborted, as AWS bills them. Count them for every bucket, whatever the scheme, never piece bytes.
- *Later:* very small objects stored in the catalog, in an inline extent arm.

## sprue

- `/stripe/add`:
  - validate the scheme and its parameters, the chunk size, the digest code and the space's policy, refusing what cannot be stored
  - place n digest-less allocations across separate enclosures
  - derive one put key for the stripe from the `/stripe/add` task link, as in the trailer hash RFC
  - collect the concluded receipts
  - once all n pieces are accepted, encode the stripe record and store it
- Time out incomplete stripes and remove their accepted pieces.
- `/stripe/remove`: remove the stripe record and release every piece. Idempotent and scoped to the space, with a final receipt.
- Count references per space, node and digest across plain blobs and stripe pieces, so `/blob/remove` and `/stripe/remove` release a node's claim only when nothing else in the space refers to it.
- Keep pieces apart from the space's blobs, so `/blob/remove` with a piece digest does nothing to a stripe. When a put's allocation has a `/stripe/add` cause, record the accepted piece against the pending stripe and do not list it in the space.
- Store stripe records and placement in new tables in sprue's Postgres, for repair. Ingot keeps its own copy of each record in its catalog, so the MVP needs no command to fetch records from sprue.
- Store a failure domain path (region, site, enclosure, disk) on each routing policy candidate, and place a stripe's pieces across the level the tier needs, at most m to a domain and evenly spread. Refuse `/stripe/add` for a space with no policy, or with fewer than ⌈n ÷ m⌉ domains (c for copies).

## libforge

- Capability definitions for `/stripe/add` and `/stripe/remove`.
- A failure domain path in the routing policy `Candidate`.
- Logical stored bytes added and removed per space and hour in the `/s3/usage/report` arguments, as totals that only grow.
- The stripe record type: a keyed union with one arm per scheme, generated with cbor-gen, decoded through a wrapper that fails on unknown keys.
- The coding library, as a package such as `libforge/stripe`: streaming interleaved encode, range-read planning, degraded decode, and the cell size rule.

## piri

- No protocol changes for the MVP.
- Confirm digest-less allocate, PUT and accept at every piece size, including pieces of a few hundred bytes.
- Fix piece removals that revert on chain ([FIL-1657](https://linear.app/filecoin-foundation/issue/FIL-1657)).
- Run with the 8 MiB aggregation threshold ([FIL-1656](https://linear.app/filecoin-foundation/issue/FIL-1656)). Not needed for the MVP, but needed before the compaction cost of small pieces can be measured.

## hilt

- Add `/stripe/add` beside `/blob/add` in the catalog write grants, and `/stripe/remove` beside `/blob/remove` everywhere it is granted, cleanup delegations included. Keep the blob commands.
- Take a failure domain path for each node in the admin API that sets a provider's routing policy, and pass it to `/routing/put`.
- Store the logical stored bytes from `/s3/usage/report` and serve stored bytes as added minus removed, beside the object counts.

## smelt

- Run enough piri nodes, with a routing policy that gives each a failure domain path, to hold a stripe. RS 8+4 needs 12, so a smaller local scheme such as RS 2+1 or 4+2 keeps the stack light.

## infra-nodes and infra-central

- Configure the failure domain path of each deployed node in its provider's routing policy.
- Configure the scheme in Ingot for regions that code: RS 8+4 with a 1 MiB cell cap. Regions without it stay on plain blobs.
- Give sprue's Postgres the same replication and backups as the other infra-central databases, since it now holds stripe records.
- Set the aggregation threshold once FIL-1656 is settled.

## forge-perf

- Throughput on many small objects, which decides when copies or inline objects are worth building.
- Read cost of 1 MiB cells against 4 MiB cells.
- Degraded-read latency.

## ucan-protocol-specs

- `/stripe/add`, `/stripe/remove`, the stripe record, and the failure domain path in the routing spec's candidate, once the implementation has landed.

## Fast follow: copies for blobs below the coding threshold

- libforge: a copies arm of the stripe record, listing the same digest once per slot.
- ingot: write blobs under 5 MiB with the copies scheme, sending the bytes to each of the c nodes, and read from any one copy.
- ingot: ship catalog segments and their index blobs as copies, whatever their size.
- sprue: place 3 copies in separate enclosures. Recording pieces against the stripe already lets one digest sit at several nodes.
- forge-perf: compare small-object throughput with the MVP's coded small blobs.

## For the repair RFC

- Repair, balancing and proactive checks of pieces, through sprue.
- How Ingot learns that repair has moved a piece: an indexer and IPNI node, or a placement query at sprue.

## Not needed for the MVP

- indexing-service. Ingot reads through its own location table. *Later:* the stripe record in the index.
- guppy. *Later:* a client of the shared coding library.
