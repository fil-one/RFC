# Erasure coding: tentative task list by repo

Drawn from [rfc-checklist.md](./rfc-checklist.md) on 1 December 2026. Items marked *later* are outside the MVP.

## ingot

- Write path: cut each part or PutObject body into chunks and encode them with the shared coding library. Call `/stripe/add`, stream the n pieces, conclude the n `/http/put` receipts, and record S in the manifest.
- Catalog entry for a stripe, possibly a new arm of the blob extent union (for example `/stripeextent/0`) next to `/blobextent/0`. This would answer how a catalog entry tells a stripe from a blob.
- Read path: fetch and check the stripe record, map the byte range onto pieces, fetch from up to k pieces, decode when a piece is missing, and check each piece.
- Delete path: call `/stripe/remove` wherever a body is retired today (version delete, overwrite, abort, bucket delete).
- Ship catalog CAR segments and their index blobs as stripes.
- When a node cannot be reached, retry `/stripe/add` excluding that node.
- Count logical stored data, without parity, and report it with `/s3/usage/report`, which already carries decoded egress. Coded writes and reads must keep counting logical bytes, never piece bytes.
- *Later:* very small objects stored in the catalog with identity digests.

## sprue

- `/stripe/add`:
  - place n digest-less allocations across separate enclosures
  - derive each slot's put key from the slot number and the task hash
  - collect the concluded receipts
  - once all n pieces are accepted, encode the stripe record, store it and return S
- `/stripe/remove`: remove the stripe record and every piece.
- Keep pieces apart from the space's blobs, so `/blob/remove` with a piece digest does nothing to a stripe.
- Store stripe records and placement. Where they live is open in the checklist.
- Store each node's site and enclosure, and use them when placing. Accept an exclusion list of unreachable nodes and check each node before excluding it.
- *Later:* repair, balancing and proactive checks of pieces.

## libforge

- Capability definitions for `/stripe/add` and `/stripe/remove`.
- The stripe record type: a keyed union with one arm per scheme, generated with cbor-gen, decoded through a wrapper that fails on unknown keys.
- Possibly the coding library, or a new repo: streaming interleaved encode, range-read planning, degraded decode, and the cell size rule.

## piri

- No protocol changes for the MVP.
- Confirm digest-less allocate, PUT and accept at every piece size, including pieces of a few hundred bytes.
- Fix piece removals that revert on chain ([FIL-1657](https://linear.app/filecoin-foundation/issue/FIL-1657)).
- Run with the 8 MiB aggregation threshold ([FIL-1656](https://linear.app/filecoin-foundation/issue/FIL-1656)). Not needed for the MVP, but needed before the compaction cost of small pieces can be measured.
- Provide site and enclosure when registering.

## delegator

- Accept site and enclosure at registration and store them with the provider info, for sprue to read. How sprue reads provider info today is not yet confirmed.

## hilt

- Grants for `/stripe/add` and `/stripe/remove`, and the S3 actions that need them. PutObject and UploadPart need both, since an overwrite retires a body.

## smelt

- Run enough piri nodes, labelled with sites and enclosures, to hold a stripe. RS 8+4 needs 12, so a smaller local scheme such as RS 2+1 or 4+2 keeps the stack light.

## infra-nodes and infra-central

- Configure site and enclosure for each deployed node.
- Configure the scheme in Ingot.
- Set the aggregation threshold once FIL-1656 is settled.

## forge-perf

- Throughput on many small objects, which decides when copies or inline objects are worth building.
- Read cost of 1 MiB cells against 4 MiB cells.
- Degraded-read latency.

## ucan-protocol-specs

- `/stripe/add`, `/stripe/remove` and the stripe record, once the implementation has landed.

## Not needed for the MVP

- indexing-service. Ingot reads through its own location table. *Later:* the stripe record in the index, and identity digests.
- guppy. *Later:* a client of the shared coding library.

## Open questions that change this list

- Where stripe records and placement live. This decides whether sprue alone or the indexer as well carries the storage work.
- Where the coding library lives.
- Whether a new extent arm is how the catalog names a stripe.
