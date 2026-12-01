# Erasure coding RFC: points to cover

Working notes for authoring the RFC. Each item needs an answer, or an explicit open question, in the RFC text.

## Direction so far

All dated 19 November 2026.

- **Coded data is stored as stripes.** A multipart part or object body is cut into chunks, the unit that is a blob today. Each chunk is cut into k data pieces, m parity pieces are computed from them, and a stripe record lists all k + m pieces. The stripe is identified by the digest of that record. Coding one chunk per stripe lets the work sit in a shared library that any client can use. The alternative was to group k whole blobs into a stripe. It keeps healthy reads as they are today, but each client would need its own logic for sizing blobs, grouping them and tracking dead stripe members.
- **A stripe is its own thing, with its own commands.** It is not a blob with a stripe attached. A blob is named by the digest of its bytes, and in a coded write no party except the client ever holds the chunk's bytes, so nothing can check such a digest without adding protocol. A stripe's digest is checkable from what the storage nodes already verify.

### How the catalog, stripe record and pieces relate

```
catalog:        object body, one entry per chunk
                  stripe S1 at plaintext offset 0
                  stripe S2 at the offset where chunk 2 starts
                  stripe S3 at the offset where chunk 3 starts
                each S = digest of that stripe's record

stripe record   scheme RS 4+2, cell size, chunk size
for S1:
                slot 1  digest p1    data
                slot 2  digest p2    data
                slot 3  digest p3    data
                slot 4  digest p4    data
                slot 5  digest p5    parity
                slot 6  digest p6    parity

nodes:          p1 ... p6, on six different nodes
```

- The catalog names each stripe by S, the digest of its record. An object body is a list of stripe digests with plaintext offsets, one per chunk. A multipart object has at least one stripe per part, and a large part or a large single PUT body has several. Each stripe has its own record and its own k + m pieces.
- A read of a byte range finds the stripes that cover it from the offsets, and fetches only those records.
- A healthy read fetches the stripe record by S, checks it by hashing, fetches p1 to p4 and puts their cells back in order. A degraded read fetches any four of the six and decodes. Every piece is checked against its digest.
- Piece digests are stored in slot order. Whether a piece is data or parity follows from its slot and the scheme, so it is not stored.
- The chunk size is stored so a reader knows where the last row ends.
- The record does not contain S, and nothing in it may change after it is written. Where each piece is stored is kept apart from the record, because placement changes on repair.
- S commits to the scheme and to every piece, parity included.

### Protocol

- **Two new commands, `/stripe/add` and `/stripe/remove`.** `/blob/add` and `/blob/remove` are left as they are, and plain blobs keep using them.

  ```
  /stripe/add     scheme, chunk size, digest code, nonce
                  -> n allocations, n /http/put tasks, n /blob/accept tasks

  client streams the n pieces and concludes the n /http/put receipts

  upload service  checks the piece digests, encodes the stripe record,
                  stores it, returns its digest S

  /stripe/remove  S
                  -> removes the record and every piece
  ```

- **Storage nodes keep the blob protocol.** Each piece is an ordinary blob with an ordinary digest, handled through the existing allocate and accept calls. Registration with sprue gains the node's site and enclosure, for placement: see [Repair](#repair).
- **Pieces stream to storage nodes before any digest is known**, using digest-less allocations from the [trailer hash RFC](https://github.com/fil-one/RFC/blob/main/rfcs/2026-09-trailer-hash.md). The client hashes each piece as it sends, each `/http/put` receipt reports that piece's digest, and each node checks its own computed digest at `/blob/accept`. Piece count and piece sizes follow from the chunk size and scheme.
- **The upload service computes S.** It has every piece digest verified by the nodes, so it encodes the record and hashes it. The client computes the same S locally and writes it into the catalog. Nothing rests on the client's word, and there is no closing message beyond today's `/ucan/conclude`. The encoding must be deterministic, and the hash covers the keyed union wrapper.
- **The signing key for each `/http/put` invocation is derived from the slot number as well as the `/stripe/add` task hash**, so the n puts of one add have n different keys.
- **The layout is interleaved.** All n pieces stream for the whole upload and the encoder holds one row of k + m cells. Contiguous pieces would hold parity until the last data byte.
- **A failed piece upload fails the request.** The S3 client retries the PUT or the part. A write needs all n pieces accepted, and the client does no rebuilding or repair of its own. One slow or failed node out of n fails the write, which is acceptable while operators are trusted and close together.
- **A client cannot remove a single piece.** Pieces are not the caller's blobs: they are not listed in the space and not counted one by one. A piece is removed only when its stripe is removed, or when repair or re-encoding replaces it. Degraded reads and repair are tested by an operator taking a piece or a node away, never by a client command.
- **S changes if the chunk is re-encoded under another scheme.** A scheme change needs a catalog update per stripe or a redirect from the old S to the new one.

Open:

- [ ] How the upload service keeps pieces apart from the space's blobs, so that `/blob/remove` with a piece digest does nothing to the stripe. This includes a caller adding a plain blob with the same bytes as a piece and then removing it.
- [ ] How a catalog entry tells a stripe digest from a blob digest, since both kinds of entry exist side by side.
- [x] Cell size. Decided on 1 December 2026: the cell size is the chunk size divided by k, rounded up, when that is below the cap, and otherwise the cap, 1 MiB to start. It is a field of the scheme arm. Every data piece then holds bytes, so no piece is a zero-byte blob, and overhead stays at n / k for chunks of any size. With a fixed cell size, a chunk smaller than k cells would leave data pieces empty and store parity as large as its first cell. The cap sets the memory held per upload (one row of n cells, 12 MiB for RS 8+4) and how often a range read stays within one piece. The read-cost measurement below tests 1 MiB against 4 MiB. If pieces use BLAKE3 with a Bao outboard, make the cell size a multiple of the outboard block size, so reads of whole cells fetch nothing extra to check them. The block size does not affect the digest, so it stays out of the stripe record.
- [ ] The short last row. Data cells keep their real length, missing ones count as zeros, and parity cells are as long as the row's longest data cell, so no padding is stored.
- [ ] Whether the client keeps a plain hash of the chunk's bytes in its own catalog entry, for its own checks. The protocol does not need one.
- [ ] Which digest function pieces use.
- [ ] How `/stripe/add` combines with the multi-blob add: several stripes in one call, and all pieces of a stripe placed in separate failure domains.
- [ ] What happens when the client cannot reach a node it was allocated. In the interleaved layout all n PUTs open at the start, so an unreachable node usually fails before any bytes flow and retrying the whole `/stripe/add` loses almost nothing. A node that fails partway through loses every piece's progress. The retry should avoid the failed node: `/stripe/add` could take an optional list of nodes the client failed to reach. The upload service checks each before excluding it, so a client cannot steer its pieces away from nodes it dislikes. The node a piece lands on does not change its digest, so S is unaffected. Replacing one slot's allocation within an add is the finer alternative, at the cost of another command and a fresh key derivation for the new put. Add it only if failures partway through turn out to be common.
  - Alternative: over-allocation, as Storj does. The client encodes s extra parity pieces, uploads n + s, and keeps the first n to land. The stripe record lists the slots stored, so slot numbers can have gaps. Upload traffic grows from n/k to (n + s)/k times the chunk. The main cost is healthy reads. If a data piece fails and a spare takes its place, the stripe is written already degraded and every healthy read decodes until repair restores the data piece. Covering data slots too means sending a data piece to two nodes, which costs more. Cancelled allocations on the storage nodes have to expire or be cleaned up. Storj needs it because its nodes are untrusted, far apart and often slow. It becomes worth it for Forge as the network opens to more operators.
- [ ] The Hilt grants for the two new commands, and which S3 actions need them.

Set aside:

- **Coding on `/blob/add`, with a blob digest D over the chunk's bytes.** D can be reported by the client and checked by nobody, which also needs a closing invocation under the client's own authority, because the `/http/put` keys are public. Or D can be derived from per-cell values reported by the storage nodes: BLAKE3 chaining values, the cell-level nodes of the piece CID tree, or a set hash such as LtHash. Each of those changes the allocation, the storage node's hashing or the accept receipt.
  - A contiguous layout does not bring D back. BLAKE3 mixes each 1 KiB chunk's position into its hash, so piece digests combine into the chunk's digest only if the storage node hashes each piece from its offset in the chunk and reports a chaining value, which changes the allocation and the accept receipt. Pieces also have to be whole subtrees: a piece size of a power of two times 1 KiB and k a power of two. In the interleaved layout no tree hash can work, because a piece holds every k-th cell. The Filecoin piece CID does combine from aligned pieces, but storage nodes compute it after accept, and it forces piece sizes of 127/128 of a power of two.
- **Contiguous layout with parity sent in step with the last piece.** Considered on 27 November 2026 and kept as the alternative to the interleaved layout, in case measuring the interleaved read cost shows its fan-out hurts.
  - Writing: data pieces stream one after another, each PUT opened when its first byte arrives. While pieces 1 to k − 1 pass through, the client adds each into m parity buffers. Parity byte i is finished when byte i of piece k arrives, so the m parity PUTs open with piece k, send each byte as it is finished, and end with it. No PUT sits idle and the write ends with the last piece.
  - Reading: a range usually falls inside one piece, at the same offsets shifted by the piece's start. A healthy read is one fetch, close to today's blob read. A degraded read and the partial-range check cost the same as in the interleaved layout.
  - Costs: peak memory is m pieces of parity, reached when piece k starts. For a 256 MiB chunk with RS 4+2 that is 128 MiB per upload. A smaller chunk size lowers it, and spooling to disk bounds it. Data reaches one node at a time, so a chunk uploads at one node's ingest rate unless several chunks upload in parallel. The chunk size must be known before the first byte, which S3 provides for a PUT or a part.

### Stripe record encoding

- **Encode the stripe record as a keyed union:** a single-entry CBOR map whose key is a type and version string naming the payload's format. This is the pattern Ingot uses for catalog value blocks, for example `/objectmanifest/1` and `/blobextent/0` (`ValueUnion` and `BlobExtentUnion` in Ingot's `bucket` package). A format revision adds an arm under a new key and old records keep decoding.
- Decode through a wrapper that fails when no known key is present. The decoder cbor-gen generates skips unknown keys silently, which would turn a record in a newer format into an empty one.
- **One arm per scheme.** The union key names the scheme and its version, so each scheme carries its own fields and the union is the list of schemes a reader supports. Copies is an arm like any other.
- [ ] Choose the key names, and say which fields every arm must carry (chunk size, piece digests in slot order).

## Accounting

- [x] How stored data is recorded: without parity bytes. Ingot counts logical stored data and reports it with `/s3/usage/report`. Decided on 1 December 2026.
- [x] How egress is recorded: without parity bytes. Decoded egress, the bytes served to the S3 client, is reported through `/s3/usage/report`. Decided on 1 December 2026.

## Write path

- [x] Whether piece uploads are raced, as Storj does: send more pieces than needed and stop once enough have landed. No. A write needs all n pieces, so there is nothing to race. Over-allocation, which would make racing possible, is recorded as the alternative to retrying with the failed node excluded: see [Protocol](#protocol).
- [x] Whether erasure coding fits the existing blob protocol or needs a different one. It needs two new commands at the upload service, and storage nodes keep the blob protocol: see [Protocol](#protocol).
- [x] Piece layout and how the encoder streams. Interleaved, one row at a time. Pieces can stream to nodes before their digests are known: see [Protocol](#protocol). See also [Streaming](./how-reed-solomon-works.md#streaming).
- [ ] Where the coding code lives, so that clients other than Ingot can reuse it. A shared library is the likely home.
- [x] How a read finds the stripe record. The catalog holds the record's digest: see [Protocol](#protocol).
- [ ] Where the stripe record lives. Every read needs the record, healthy or degraded. Candidates: the upload service's own store, a blob of its own, or the index of the data, meaning the structure that `/index/add` references and the indexer fetches and caches. The index may be where it ends up, so the first home should not rule that out. A multipart object has at least one stripe per part, so a full read of a 10,000-part object fetches at least 10,000 records before any piece. That favours a home where one object's records can be fetched together or cached.
- [ ] Multipart: each part is coded alone, as one or more stripes. For the MVP there is no minimum piece size, so every part is coded. If a minimum is set later, parts smaller than k times the minimum need copies or a smaller k. This overlaps with the small data question below.
- [x] Memory held while encoding one chunk. One row of k + m cells, set by the cell size.
- [ ] Read cost of the interleaved layout. A read longer than one cell holds up to k fetches open at once and runs at the pace of the slowest node. Measure it against today's read path for the cell sizes under consideration. If the fan-out hurts, the contiguous layout under [Set aside](#protocol) is the fallback.
- [ ] Cost of a degraded read. Every byte position decodes on its own, so a reader fetches only the piece offsets the range needs, from k surviving pieces, and decodes those. Rebuilding the missing bytes costs k times their size. Say whether a reader asks for parity only for rows that touch a missing piece, or fetches parity before it knows a piece is missing.
- [ ] Checking a partial range. A piece digest covers the whole piece, so with SHA-256 a range read cannot check what it fetched unless it fetches the whole piece. BLAKE3 piece digests with a Bao outboard would let each range be checked on its own, as in the BLAKE3 shard digest draft. This bears on which digest function pieces use.
- [ ] The changes to Ingot's read path to resolve stripes.
- [x] When a PUT is acknowledged relative to piece durability. After all n pieces are accepted: see [Protocol](#protocol).

## Repair

- [ ] Design the repair protocol: how a missing or wrong piece is found, who rebuilds it, where the rebuilt piece is placed, and how placement is updated. Placement is kept apart from the stripe record, so a repair does not change S.
- [ ] Whether repair needs a command of its own. Add one only if the design requires it.
- [ ] Degraded reads as repair hints. A reader that finds a piece missing or wrong can report it. A hint is not trusted: whoever receives it checks the piece before acting, and then schedules the repair. Hints cannot be the primary mechanism, because data that is never read would never be repaired.
- [ ] Proactive checks as the primary mechanism: testing pieces on a schedule whether or not they are read. This needs pieces addressable by their own digest. They are ordinary blobs, so they are already content addressed. Say what does the testing, how often, and whether existing proofs of storage on the nodes cover it. Those proofs show a node holds a piece. They do not show the piece can be fetched in time, or that its stripe still has k good pieces.

- [ ] Balancing pieces across nodes. New pieces should go where there is space, and existing pieces should move as nodes are added, fill up or leave, while each stripe keeps its pieces in separate failure domains. Say what decides a move, what carries it out, and how fast it runs next to repair traffic. Each move is a write on the new node and a removal on the old one, which lands on chain. Removing a piece that was folded into a PDP aggregate costs a compaction of that aggregate. Like repair, a move changes placement and does not change S.
- [ ] Sprue must store the site and enclosure of every piri node, so that it can place a stripe's pieces in separate failure domains when it allocates them for `/stripe/add`. They are provided when the node registers with sprue. Say how they change if a node moves, and whether sprue trusts them as given. The staged plan has stage 1 record these labels. Stage 2 spreads a stripe across enclosures within a site, and stage 3 across sites.
- [x] Placement is recorded: a coordinator picks the nodes for each stripe's pieces and stores where they went. Decided on 1 December 2026. Computed placement, where a piece's location is derived from a hash over the cluster map as in Ceph's CRUSH or MinIO's erasure sets, is set aside. Forge is already built around recorded placement, and in a network of independent operators nodes come and go often enough that every change to the map would move data in bulk.
- [ ] Record placement outside Ingot, so the network can check pieces and repair stripes without Ingot. The staged plan keeps placement in Ingot's Postgres, so the RFC has to say why it departs from that. Repair also needs the stripe record, to know the scheme and the other pieces' digests, so wherever placement lives, the stripe record has to be readable from there too. See where the stripe record lives, under [Write path](#write-path). Candidates include the upload service and the indexer. Say who may update placement, since repair and balancing both change it.

## Metadata durability

- [ ] How the stripe record is protected. Losing it loses the data, because the pieces cannot be reassembled without it.
- [ ] Erasure code the catalog block shipments. Ingot batches each bucket's new MST nodes and manifests into CAR segments and ships each one to piri as a blob, so the catalog can be recovered. Losing a segment can lose part of a bucket's namespace, which is as bad as losing data, so segments need the same protection as object bodies. A segment seals at 64 MiB or after 5 seconds, so most are small, which ties this to the minimum piece size and the small-data path. Catalog blocks are read by byte range inside a segment (`shard_inclusions` maps a block to its segment and range), so those reads go through the stripe range-read path, and blocks are small enough that most reads stay within one cell. The sharded-dag-index blob shipped with each segment for `/index/add` needs the same treatment.

## Coexistence and upgrades

- [x] Whether plain blobs and erasure-coded data are both supported at once. Yes. Plain blobs stay on `/blob/add` and coded data uses `/stripe/add`.
- [ ] Upgradability: a later move to a different coding technique should be possible. A new scheme is a new arm of the stripe record. Re-encoding a chunk changes its stripe digest, so say whether a move updates the catalog or leaves a redirect from the old digest.

## Carried over from the staged plan RFC

- [ ] The open questions in Hannah's [staged plan](https://github.com/fil-one/RFC/pull/39), including how to handle small data.
- [x] MVP: no minimum piece size. Decided on 1 December 2026.
  - Every chunk is coded, whatever its size. The decision can be reversed: each stripe record names its scheme, so stripes written now stay readable after a minimum or a copies arm is added, and only new writes follow the new rule. Small stripes written now keep their small pieces. If their removal cost matters once the aggregation threshold is lowered, they can be re-encoded, which changes their S.
  - Small chunks get small cells, by the cell size rule under [Protocol](#protocol).
  - A zero-byte object has no chunk and no stripe. Its catalog entry has an empty body.
  - Measure throughput on many small objects. Each becomes n allocations, PUTs and accepts plus a stripe record, and the result decides when copies or inline objects are worth building.
- [ ] Whether every piece must be its own PDP piece. The staged plan keeps pieces at or above 8 MiB, which it takes from piri's aggregation threshold ([FIL-1656](https://linear.app/filecoin-foundation/issue/FIL-1656)). That threshold applies to all blobs: a blob at or above it becomes its own PDP piece, and a smaller one is folded into a shared aggregate. Ingot's architecture doc (section 6) sets it for deletion cost. A blob that is its own PDP piece is deleted in one on-chain step. Deleting an aggregated blob means compaction: the aggregate is removed and its surviving blobs are re-hashed into a new one and registered again. A lower threshold means more PDP pieces on chain, so the doc proposes 8 MiB, with 16 to 32 MiB as a fallback if transaction counts or fees bite. It is not deployed: piri still runs at 128 MiB.
  - If every piece must be its own PDP piece, the smallest coded chunk is k times the threshold: 64 MiB for RS 8+4 at 8 MiB, 256 MiB at 32 MiB. Smaller data takes the small-data path.
  - If not, small pieces go into aggregates and each removal costs a compaction. Pieces are removed more often than ordinary blobs, by stripe removal, repair, balancing and re-encoding, so measure that cost against the removal rate.
  - Either way the limit comes from PDP aggregation, not from the code, and the RFC depends on where FIL-1656 lands.
  - Piri accepts blobs up to about 254 MiB, so a piece can be no larger and a chunk is at most about k × 254 MiB.
- [x] Small data: aggregating several requests into one stripe, so that small multipart parts or small PutObject bodies together reach the minimum size for coding. Considered on 25 November 2026 and unlikely to be pursued. Record it in the RFC as an alternative, with these reasons:
  - A request is acknowledged before its aggregate is full, so it needs a wait or a temporary copy.
  - One stripe holds several bodies, so a catalog entry has to name a range inside a stripe.
  - Deleting one body leaves dead bytes in the stripe until every body in it is gone or it is rewritten.
  - Multipart parts are no easier than unrelated objects. A part can be replaced, left out of the completed upload or never sent, and an abandoned upload leaves an aggregate open.

- [ ] Very small objects stored in the catalog. A tiny object's manifest names its body with an identity multihash that holds the encrypted body itself, so the body is never a blob. Storj stores segments under about 4 KiB inline in its metadata in the same way. Manifests are separate blocks from MST nodes, so only the manifest grows. The body is as durable as the catalog, which is erasure coded with the catalog shipments, and needs no stripe, pieces or `/blob/add`. A GET is served from the manifest. To settle:
  - The embedded bytes are the encrypted envelope, exactly as a blob would hold them, so the catalog never carries plaintext.
  - The size limit. Storj uses about 4 KiB. Every version writes a new manifest, and every manifest is shipped, cached and read.
  - Deleting the object does not free its bytes until the catalog segment holding them is compacted. Say whether that is acceptable when a delete must remove data promptly.
  - Stored data and egress accounting must count inline bytes, which never pass through `/blob/add`.
  - Everything that resolves a blob digest (Ingot's locator, the indexer, future clients) must recognise an identity digest and decode it, never fetch it.
  - This covers only the smallest objects. Objects between the inline limit and the smallest coded chunk still need coding with small pieces or copies.

## Research

- [x] Survey existing erasure coding techniques: [erasure-coding-survey.md](./erasure-coding-survey.md).
