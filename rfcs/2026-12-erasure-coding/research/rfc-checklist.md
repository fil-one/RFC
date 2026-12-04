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
  /stripe/add     scheme and its parameters, chunk size, digest code, nonce
                    rs:     k, m, cell size
                    copies: c
                  -> n allocations, n /http/put tasks, n /blob/accept tasks

  client streams the n pieces and concludes the n /http/put receipts
                  -> the n /blob/accept receipts, as for plain blobs

  upload service  once all n pieces are accepted, encodes the stripe record
                  from the piece digests and stores it

  client          computes S from the digests it hashed while streaming

  /stripe/remove  S
                  -> removes the record and every piece
  ```

- **The client learns the stripe is complete from the n `/blob/accept` receipts.** They come back in the `/ucan/conclude` responses, as they do for plain blobs. The client needs nothing else from the upload service: it hashed every piece as it streamed, so it has every digest and computes S itself. A `/stripe/accept` effect that returns the record and S was considered on 2 December 2026 and is not needed.
- **A client failure after the pieces are accepted leaks the stripe.** If the client fails before writing S into its catalog and has lost the digests, the stripe is stored and nothing names it. The S3 client retries and the retry writes a new stripe. A plain blob accepted just before such a failure is orphaned in the same way today, so whatever handles orphaned blobs covers stripes too.

- **Storage nodes keep the blob protocol.** Each piece is an ordinary blob with an ordinary digest, handled through the existing allocate and accept calls. Each node's place in the failure domains comes from the routing policy, not from the node: see [Placement](#placement).
- **Pieces stream to storage nodes before any digest is known**, using digest-less allocations from the [trailer hash RFC](https://github.com/fil-one/RFC/blob/main/rfcs/2026-09-trailer-hash.md). The client hashes each piece as it sends, each `/http/put` receipt reports that piece's digest, and each node checks its own computed digest at `/blob/accept`. Piece count and piece sizes follow from the chunk size and scheme.
- **The upload service computes S** when the last piece is accepted. It has every piece digest verified by the nodes, so it encodes the record and hashes it. The client computes the same S locally and writes it into the catalog. Nothing rests on the client's word, and there is no closing message beyond today's `/ucan/conclude`. The encoding must be deterministic, and the hash covers the keyed union wrapper.
- **`/stripe/add` takes a digest code, not digests.** Considered on 2 December 2026: letting it take a digest per slot, as `/blob/add` can, works with the rest of the design, but no scheme needs it. Copies stream digest-less like coded pieces, and the gains (skipping a stripe whose S already exists, not relying on the put receipt for the digest) are near zero while Ingot encrypts each body with a fresh key. Adding it later is additive: exactly one of a digest per slot or a digest code, no mix within a stripe, and a nonce required in both cases so two identical adds never share a task link.
- **One `/http/put` signing key per stripe.** It is derived from the `/stripe/add` task link as in the trailer hash RFC. The n puts differ by the allocation each one names, and no two slots of a stripe are allocated on the same node.
- **The layout is interleaved.** All n pieces stream for the whole upload and the encoder holds one row of k + m cells. Contiguous pieces would hold parity until the last data byte.
- **A failed piece upload fails the request.** The S3 client retries the PUT or the part. A write needs all n pieces accepted, and the client does no rebuilding or repair of its own. One slow or failed node out of n fails the write, which is acceptable while operators are trusted and close together.
- **A client cannot remove a single piece.** Pieces are not the caller's blobs: they are not listed in the space and not counted one by one. A piece is removed only when its stripe is removed, or when repair or re-encoding replaces it. Degraded reads and repair are tested by an operator taking a piece or a node away, never by a client command.
- **S changes if the stripe chunk is re-encoded under another scheme.** Re-encoding writes a new stripe, updates the catalog and removes the old stripe: see [Coexistence and upgrades](#coexistence-and-upgrades).

Open:

- [x] How the upload service keeps pieces apart from the space's blobs, so that `/blob/remove` with a piece digest does nothing to the stripe. Sprue already resolves each concluded `/http/put` to the allocation it fulfils, and the allocation carries a `cause`, the task link of the add that led to it. After accept, sprue lists a blob in the space with that cause. For a piece the cause is the `/stripe/add` task link, which has a pending-stripe row collecting the n piece digests, so sprue records the piece against the stripe and does not list it in the space.
  - Shared digests. Decided on 2 December 2026. Piri keeps one claim per digest and space on each node, and a release deletes it (piri `pkg/ucanhandlers/blob/release.go`). Two things in one space can rely on the same claim: a plain blob with the same bytes as a piece, and two stripes that share a piece, such as the same data written twice by a client that does not encrypt. Both need the same node to hold both, so they are rare, and Ingot's encryption removes them for its own writes.
  - Sprue counts references per space, node and digest, across the space's plain blobs and the pieces of all its stripes. `/blob/remove` and `/stripe/remove` release a node's claim only when no other blob or piece in the space still refers to it. Sprue already holds both sides, the space's blob list and each piece's digest and node from placement, so this is a lookup in its own Postgres. Piri does not change.
  - Preventing the overlap at allocation is not possible, because sprue does not know a piece's digest until it is accepted.
- [x] How a catalog entry tells a stripe digest from a blob digest. Decided on 2 December 2026: a new arm of Ingot's blob extent union, for example `/stripeextent/0` next to `/blobextent/0`, carrying S where a blob extent carries a blob digest, with the same offset and length fields. The entry's type is explicit, old manifests keep decoding, and copies stripes use the same arm because the scheme is in the stripe record. Marking the digest itself (a different multihash code or codec) would make every tool that handles digests learn the convention.
- [x] The MVP scheme. Decided on 2 December 2026: systematic Reed-Solomon, 8 data pieces and 4 parity pieces, over GF(2^8), with a 1 MiB cell cap. It stores 1.5 times the data and survives the loss of any 4 pieces, so three pieces to an enclosure across four enclosures survive losing one. The stripe record names its scheme, so a later change applies to new writes only.
  - Why Reed-Solomon, from the [survey](./erasure-coding-survey.md): it stores the least for a given loss tolerance, survives the loss of any n − k pieces, runs in production at Backblaze, HDFS, Ceph, MinIO and Facebook's f4, and has a fast, maintained Go library in `klauspost/reedsolomon`. Every alternative buys cheaper repair with something else. LRCs give up the any n − k guarantee and have no maintained Go library. Regenerating codes such as Clay need hundreds to thousands of sub-chunks per piece and have no Go library, and Ceph's plugin for them is deprecated. Fountain codes suit transmission, where n is not fixed. Red Stuff costs 4.5× because it assumes a third of nodes may be dishonest.
  - Erasure decoding, not error correction. Every piece has a digest, so a wrong piece is rejected before decoding and treated as missing. An error-correcting decoder such as Storj's `infectious` would spend two spare pieces per wrong piece for nothing.
  - Reed-Solomon's weakness is repair, which reads k pieces to rebuild one. That matters least inside one data center, which is stage 2. Once stripes span data centers at stage 3, an LRC is the alternative to evaluate, as a new arm of the stripe record. The staged plan sets the bar for any code other than systematic Reed-Solomon: a compelling gain and a production-grade Go library.
- [x] Cell size. Decided on 1 December 2026: the cell size is the chunk size divided by k, rounded up, when that is below the cap, and otherwise the cap, 1 MiB to start. It is a field of the scheme arm. Overhead stays at n / k for chunks of any size. Corrected on 3 December 2026: a chunk of (k − 1)² bytes or fewer can still leave data pieces empty (9 bytes with k = 8 gives 2-byte cells and three empty pieces). Alan decided the same day that such a chunk is not coded: `/stripe/add` refuses a Reed-Solomon stripe that would leave a data piece empty, and Ingot stores the chunk as copies, as it does every chunk under 5 MiB. Only unencrypted buckets produce one. With a fixed cell size, a chunk smaller than k cells would leave data pieces empty and store parity as large as its first cell. The cap sets the memory held per upload (one row of n cells, 12 MiB for RS 8+4) and how often a range read stays within one piece. The read-cost measurement below tests 1 MiB against 4 MiB. If pieces use BLAKE3 with a Bao outboard, make the cell size a multiple of the outboard block size, so reads of whole cells fetch nothing extra to check them. The block size does not affect the digest, so it stays out of the stripe record.
- [x] Range reads that fail to decrypt. Decided on 4 December 2026, from review: a failed GCM tag does not say which fetched range was wrong, so the reader falls back to whole pieces for that stripe, checks each against its digest, treats a failing piece as missing, and decodes from k pieces that passed.
- [x] A second add of an S the space already holds. Decided by Alan on 4 December 2026, from review: sprue stores no more copies than it needs. It keeps the record and placement it has, keeps a new piece only where its node already holds that digest for the stripe, and releases every other new piece, subject to the reference count. The space holds S once and one `/stripe/remove` removes it. It follows that Ingot counts the bodies that refer to each S and removes at zero, as `blob_refs` does for blobs, and keeps every location it was given for a piece, trying them in turn, since it cannot tell which write's pieces sprue kept. Only buckets without encryption can produce the same S twice.
- [x] A write of S that overlaps the removal of the last body holding S. Decided on 4 December 2026, from review: Ingot computes S once the pieces are uploaded and records a pending reference to it before concluding the puts, a removal of S does nothing while any reference remains, and for one S Ingot never concludes a write and runs a removal at the same time. Sprue completes and removes one S in one space one at a time, so a remove receipt stays final. Alan may give stripes their own queue in Ingot for this, to be planned with the implementation.
- [x] A policy whose paths do not reach its level. Decided by Alan on 4 December 2026: a new error, since `InvalidCandidates` already means something narrower. `/routing/put` fails with `InvalidPath` when it sets a level and any candidate has no path, or a path with no entry at that index. A policy without a level stays valid and stores no stripes.
- [x] An upper limit on copies. Decided on 4 December 2026, from review: `InvalidScheme` when `copies` is greater than 256, so one `/stripe/add` never makes more than 256 allocations under either scheme.
- [x] The short last row. Decided on 2 December 2026: data cells keep their real length, missing data bytes count as zeros when computing parity, and parity cells are as long as the row's longest data cell, so no padding is stored. Every piece's length follows from the chunk size, k and the cell size, so the client knows each piece's size for its digest-less allocation. Coding libraries that take equal-length shards get the short cells zero-padded in memory, and the decoder trims each rebuilt cell to its computed length. Padding the last row to full cells would store up to k − 1 cells of zeros per stripe for nothing.
- [x] Whether the client keeps a hash of the chunk's bytes, before coding, in its own catalog entry. Decided on 2 December 2026: no. S commits to every piece and each piece is checked on read, Ingot's encryption envelope fails on altered bytes, and the S3 ETag is computed on upload whatever the storage. If a use appears later, the stripe extent arm can gain one.
- [x] Which digest function pieces use. Decided on 2 December 2026: SHA-256, which every implementation already supports for digest-less adds. Each piece digest in the stripe record is a multihash carrying its own code, and `/stripe/add` takes the digest code, so a later move to another function applies to new stripes only and old ones stay readable. Future work: BLAKE3 piece digests, for checking partial ranges (see the partial-range item under [Write path](#write-path)).
- [x] How `/stripe/add` relates to the [multi-blob add](https://github.com/fil-one/RFC/pull/29). Decided on 2 December 2026: `/stripe/add` is the alternative to it, and Forge does not do both. One `/stripe/add` already returns n allocations in one exchange, which is the saving multi-blob add is for, and it carries the grouping of pieces into a stripe that the staged plan wanted multi-blob add to gain. Sprue places the n pieces in separate enclosures when it handles the call. Every coded write, catalog shipments included, goes through `/stripe/add`. If one stripe per call proves too costly for large parts, `/stripe/add` can take a list of stripes.
- [x] What happens when the client cannot reach a node it was allocated. Decided on 2 December 2026, for the MVP: the S3 write fails and the S3 client retries, and the upload service chooses a new set of nodes for the stripe when the retry arrives. In the interleaved layout all n PUTs open at the start, so an unreachable node usually fails before any bytes flow and the retry loses almost nothing.
  - Deferred: steering retries away from a failed node. In a small site a stripe uses almost every node, so a retry is likely to draw the same node again. Reachability depends on both ends, so the upload service cannot confirm a client's report by reaching the node itself. Candidates: the upload service's own view of nodes down for everyone, and a capped, unverified per-request exclusion list for nodes one client cannot reach, with placement rules still enforced and repeated reports raising an alert.
  - Deferred: a site needs more than n nodes to keep accepting writes with a node down, and n plus one enclosure's worth of pieces to keep writing with an enclosure down (15 for RS 8+4 at three pieces per enclosure).
  - Deferred: replacing one slot's allocation within an add, which keeps the other uploads running when a node fails partway through. The replacement put names its new allocation, so it can be signed with the stripe's key. Add it only if failures partway through turn out to be common.
  - Alternative: over-allocation, as Storj does. The client encodes s extra parity pieces, uploads n + s, and keeps the first n to land. The stripe record lists the slots stored, so slot numbers can have gaps. Upload traffic grows from n/k to (n + s)/k times the chunk. The main cost is healthy reads. If a data piece fails and a spare takes its place, the stripe is written already degraded and every healthy read decodes until repair restores the data piece. Covering data slots too means sending a data piece to two nodes, which costs more. Cancelled allocations on the storage nodes have to expire or be cleaned up. Storj needs it because its nodes are untrusted, far apart and often slow. It becomes worth it for Forge as the network opens to more operators.
- [x] Incomplete stripes. Decided on 2 December 2026: if some pieces are accepted and the rest never are, the stripe never completes. Pieces never accepted expire with their allocations. The upload service's pending-stripe row takes the latest allocation expiry, plus a short grace period for accepts in flight, as its deadline. At the deadline, if fewer than n pieces are accepted, the upload service removes the accepted pieces from their nodes, as `/stripe/remove` would, and deletes the row. This cleans up a client that fails partway through an upload. Removal uses the existing blob removal on the storage nodes and shares its limits, including removals that revert on chain until [FIL-1657](https://linear.app/filecoin-foundation/issue/FIL-1657) is fixed.
- [x] How sprue learns the scheme's parameters. Decided on 2 December 2026: the `scheme` argument of `/stripe/add` carries every field of the record arm except the digests, so k, m and the cell size for `/stripe/rs/0`, and c for `/stripe/copies/0`. Sprue computes each piece's length from the chunk size, k and the cell size, allocates the n slots, and fills in the digests to make the record once the pieces are accepted. Deriving the cell size at sprue from the cell size rule was considered: it would put the 1 MiB cap into the protocol, so changing it would need sprue and a new version. The rule stays with the client, and the record carries its result.
- [x] What `/stripe/add` refuses. Decided on 2 December 2026:
  - a scheme key sprue does not know
  - k or m below 1, or n above 256, the limit for GF(2^8); c below 1 for copies
  - a chunk size of 0, since a zero-byte object has no stripe
  - a cell size below 1, or one whose largest piece would exceed piri's blob cap
  - a digest code other than SHA-256
  - a space with no routing policy, or too few failure domains (see [Placement](#placement))

  Sprue does not enforce the cell size rule. It checks only that the pieces fit.
- [x] What `/stripe/remove` does. Decided on 2 December 2026:
  - It is scoped to the space and idempotent. Removing an S the space does not hold, or has already removed, succeeds with nothing to do, as piri's release does.
  - Its receipt is final, as a `/blob/remove` receipt is: sprue has deleted the record and released each node's claim, subject to the reference count for shared digests. The nodes delete the bytes afterwards, as they do for blobs.
  - It cannot remove an incomplete stripe. S does not exist until all n pieces are accepted, so a client has nothing to name, and the deadline cleanup for incomplete stripes is the only path. That is also why there is no `/stripe/abort`.
- [x] A command to list a space's stripes. Not needed: the client finds every stripe through its catalog. Add one only if a job reconciling orphaned blobs and stripes needs it. Decided on 2 December 2026.
- [x] The Hilt grants for `/stripe/add` and `/stripe/remove`. Decided on 2 December 2026: each joins its blob counterpart, and the blob commands stay, since data written as plain blobs must still be released and a space can hold both kinds.
  - `/stripe/add` joins `/blob/add` in the catalog write grants that every catalog-changing S3 action carries, because catalog shipments become stripes.
  - `/stripe/remove` joins `/blob/remove` wherever it is granted: object writes (an overwrite retires the replaced body), object and version deletes, aborting a multipart upload, deleting a bucket, and the cleanup delegations that release blobs after the request.
  - No `/stripe/abort`: the upload service cleans up incomplete stripes at their deadline. Aborting a multipart upload removes the parts whose stripes completed and leaves the rest to that deadline.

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
- [x] Key names and fields. Decided on 2 December 2026.
  - Keys are `/stripe/<scheme>/<version>`: `/stripe/rs/0` for Reed-Solomon and `/stripe/copies/0` for copies. The scheme is what a reader most needs to see.
  - Every arm carries the chunk size (the length of the coded bytes, after encryption).
  - `/stripe/rs/0` adds the piece digests in slot order, as multihashes, k (n is the length of the list and m is n − k) and the cell size used for this chunk.
  - `/stripe/copies/0` adds one digest and the number of copies, c. Each of the c slots holds that digest. Revised on 3 December 2026 from a list repeating the digest once per slot: a single digest cannot hold copies that disagree, so readers have nothing to reject. Added on 4 December 2026, from review: the nodes can still accept copies that disagree, so sprue requires every slot of a copies stripe to be accepted with the same digest, and otherwise treats the stripe as incomplete and releases the accepted pieces at once.
  - The version pins everything needed to reproduce pieces byte for byte, so repair can rebuild them. For `/stripe/rs/0`: the field GF(2^8) and its polynomial, the encoding matrix (the one `klauspost/reedsolomon` uses by default; since 4 December 2026 the RFC defines it in full, with the polynomial `0x11D`, the Vandermonde construction, the RS 8+4 parity rows and a test vector, all checked against v1.14.2 of the library), the interleaved layout and the short-last-row rule. Changing any of these is a new version.
  - The record holds nothing that can change after the write: no S and no placement.

## Accounting

- [x] How stored data is recorded: without parity bytes. Ingot counts logical stored data and reports it with `/s3/usage/report`. Decided on 1 December 2026.
- [x] Record each object's logical size, and add logical stored bytes to the `/s3/usage/report` arguments. Decided on 2 December 2026. The command today carries egress and object counts per space and hour, but no stored bytes. Pieces are not listed in the space, so a count of stored bytes taken from the space's blobs would miss coded data entirely. Each manifest already records the object's byte count, so the catalog has the logical size of every version.
  - Following the object counts, the arguments carry logical bytes added and logical bytes removed per space and hour, as totals that only grow. Stored bytes are added minus removed.
  - Logical bytes are the S3 object size, as AWS bills it. Parity, encryption overhead and the catalog are not counted.
  - Every version counts: added when it is committed, removed when it is deleted. Noncurrent versions count until deleted, as on AWS.
  - All buckets count the same way, whether their data is coded, copies or plain blobs, so Ingot is the one source of stored bytes whatever the scheme.
  - Parts of multipart uploads count from the moment they are uploaded, as on AWS, which bills the parts of incomplete uploads. A part's bytes are added when the part is stored, and removed when the part is replaced, left out at Complete, or dropped by an abort or the abort cleanup. A completed object's bytes are therefore already counted through its parts, and Complete adds nothing.
- [x] How egress is recorded: without parity bytes. Decoded egress, the bytes served to the S3 client, is reported through `/s3/usage/report`. Decided on 1 December 2026.

## Write path

- [x] Whether piece uploads are raced, as Storj does: send more pieces than needed and stop once enough have landed. No. A write needs all n pieces, so there is nothing to race. Over-allocation, which would make racing possible, is recorded as the alternative to retrying with the failed node excluded: see [Protocol](#protocol).
- [x] Whether erasure coding fits the existing blob protocol or needs a different one. It needs two new commands at the upload service, and storage nodes keep the blob protocol: see [Protocol](#protocol).
- [x] Piece layout and how the encoder streams. Interleaved, one row at a time. Pieces can stream to nodes before their digests are known: see [Protocol](#protocol). See also [Streaming](./how-reed-solomon-works.md#streaming).
- [x] Where the coding code lives. Decided on 2 December 2026: a package in libforge, for example `libforge/stripe`, next to the stripe record type and the command definitions. The record's version pins the codec, so the two change together in one module, and Ingot, sprue and guppy already depend on libforge. It adds `klauspost/reedsolomon` to libforge's dependencies, which only programs importing the package build but every libforge user sees in its module graph.
- [x] How a read finds the stripe record. The catalog holds the record's digest: see [Protocol](#protocol).
- [x] Where the stripe record lives. Decided on 2 December 2026: in Ingot's catalog blockstore, as a block the stripe extent links to by S. Ingot has the record in hand when it writes the stripe, so storing it costs no fetch. Reads find it locally, so sprue stays off the read path, and the record ships with the catalog CAR segments, so a catalog rebuilt from its shipments has every record. Sprue also keeps the record it encodes when the last piece is accepted, for repair. That puts each record in two places, at about 500 bytes per stripe for RS 8+4. The record is content addressed, so the two copies cannot disagree.
  - No `/stripe/get` for the MVP, since Ingot never needs to fetch a record. Add one when repair or another client needs records from sprue.
  - Considered: `/stripe/get` with sprue as the only store and an Ingot cache. It is the smaller design, but a read whose record is not cached fails while sprue is down, and a rebuilt catalog has to fetch every record again.
  - Catalog segments are stored as copies, which a reader can fetch by the segment's own digest without a stripe record. See [Metadata durability](#metadata-durability).
- [x] Multipart: each part is coded alone, as one or more stripes. Decided on 2 December 2026. S3 parts are at least 5 MiB except the last, and blobs of 5 MiB and above are coded (see the copies fast follow below), so every part but the last is coded. This departs from the staged plan, which waits for a contiguous run of 64 to 256 MiB of parts and codes the run as one stripe, reusing the part blobs as data pieces. Runs are complicated: S3 clients upload parts out of order and can replace a part that has already been uploaded, so a run can change after it is coded. Complete also has to wait while the last run is coded and stored, which delays finishing the upload. Coding each part on its own avoids all of this, along with the plan's open questions about protecting parts while they wait and stopping a stalled upload. Reusing part blobs as pieces would need the contiguous layout and pieces named by digest, which `/stripe/add` and the interleaved layout rule out.
- [x] What is coded. Decided on 2 December 2026: exactly the bytes Ingot would store as a blob today. Ingot encrypts each stripe chunk with FEE as it would a blob, with its own content key and envelope, and codes the whole envelope, header and ciphertext. The stripe record's chunk size is the envelope's length. The catalog keeps plaintext offsets, as today.
  - Ingot keys its encryption parameters row by S for coded bodies, where it keys a blob by its digest (`blob_encryption_params` in Ingot's `docs/architecture.md`). A range read maps plaintext to an envelope offset through that row, as now, then maps the envelope offset onto pieces through the record. Removing a stripe deletes the row for S, so the crypto-shred works as it does for blobs.
  - Ingot's location rows are keyed by piece digest, since pieces are what it fetches.
  - Terminology: the RFC says "stripe chunk" for the unit coded into one stripe, and "encryption chunk" for the span each GCM tag covers, which FEE's protected header calls its chunk size.
- [x] Chunk size. Decided on 2 December 2026: Ingot cuts each part or PutObject body into chunks of k × `max_blob_size`, just under 2 GiB of plaintext for RS 8+4. This is Ingot configuration, not protocol: each stripe record carries its own chunk's length, and another client may choose differently.
  - Fewest blobs and records. A 5 GiB part becomes 3 stripes, 3 records and 36 pieces, where 256 MiB chunks would make 20, 20 and 240.
  - Pieces of about 254 MiB are well above piri's aggregation threshold, so each is its own PDP piece and is removed in one on-chain step. Only the last chunk of a body and small objects are aggregated.
  - `max_blob_size` sits just under piri's cap of 266,338,304 bytes, leaving room for the encryption envelope, so the ciphertext of a chunk divides into k pieces that each fit. If piri lifts its cap with streaming commP, `max_blob_size` rises and chunks grow with it.
  - Memory is unchanged: the encoder holds one row of n cells, 12 MiB for RS 8+4, and Ingot spools each body to local disk before uploading it (Ingot `docs/architecture.md` section 7.1). A failed node fails the whole S3 request whatever the chunk size, so retries cost the same.
  - Costs: repair rebuilds pieces of up to 254 MiB, at the same k bytes read per byte lost as any chunk size, and a chunk's n uploads stay open longer.
- [x] Memory held while encoding one chunk. One row of k + m cells, set by the cell size.
- [ ] Read cost of the interleaved layout. A read longer than one cell holds up to k fetches open at once and runs at the pace of the slowest node. Measure it against today's read path for the cell sizes under consideration. If the fan-out hurts, the contiguous layout under [Set aside](#protocol) is the fallback.
- [ ] Cost of a degraded read. Every byte position decodes on its own, so a reader fetches only the piece offsets the range needs, from k surviving pieces, and decodes those. Rebuilding the missing bytes costs k times their size. Measuring the latency is still to do.
  - [x] Parity is fetched on demand. Decided on 2 December 2026. A reader fetches parity only after a data piece fails (an error, a digest mismatch or a timeout), and only for the rows the failed piece covers. A healthy read fetches no parity.
  - Hedged reads, which fetch parity up front or when a piece is slow and use the first k pieces to arrive, are considered and not planned. They add bytes to every read.
  - Future work: the reader reports the failed stripe and piece to a repair service. See degraded reads as repair hints, [for the repair RFC](#for-the-repair-rfc).
- [x] Checking a partial range. A piece digest covers the whole piece, so with SHA-256 a range read cannot check what it fetched unless it fetches the whole piece. Range reads of plain SHA-256 blobs have the same limit today, so the MVP accepts it and the RFC says so. Future work: BLAKE3 piece digests with a Bao outboard, so each range can be checked on its own. Decided on 2 December 2026.
- [ ] The changes to Ingot's read path to resolve stripes.
- [x] When a PUT is acknowledged relative to piece durability. After all n pieces are accepted: see [Protocol](#protocol).

## Placement

This RFC fixes what repair builds on. Placement and stripe records live in sprue, and only sprue changes placement. Pieces are ordinary content-addressed blobs, so each can be checked on its own. Moving or rebuilding a piece changes placement and never changes S. Failure domain paths come from routing policies. A read that finds a failed piece fetches parity on demand, so a stale location still serves the read.

- [x] Placement is recorded: a coordinator picks the nodes for each stripe's pieces and stores where they went. Decided on 1 December 2026. Computed placement, where a piece's location is derived from a hash over the cluster map as in Ceph's CRUSH or MinIO's erasure sets, is set aside. Forge is already built around recorded placement, and in a network of independent operators nodes come and go often enough that every change to the map would move data in bulk.
- [x] Failure domains are candidate properties in routing policies. Decided on 2 December 2026. Each candidate in a policy carries an ordered path, region, site, enclosure and disk, as the staged plan asks, so a later stage uses a level that is already recorded. Sprue resolves the space's policy when it allocates for `/stripe/add` and spreads the pieces across the level the tier needs: enclosures at stage 2, sites at stage 3.
  - The routing spec already reserves the candidate value for per-node properties that influence routing, and libforge's `Candidate` is an empty struct for it.
  - The policy manager sets the path, not the node, so sprue does not have to trust a node's own claim. Hilt manages each provider's policy today, through its admin API, which takes a plain list of node DIDs and will need the paths.
  - A node that moves is one `/routing/put` with its new path. Piri and the delegator do not change.
  - A stripe is placed within one policy, so a node's path only has to agree within each policy. A node in two policies may carry different paths, and sprue does not check across policies.
  - Coded writes require a routing policy. Hilt gives each bucket its provider's policy when it creates the bucket, and a provider without one leaves the bucket on default routing, where nodes have no paths. A provider that stores coded data must have a policy.
- [x] The placement rule. Decided on 2 December 2026: at most m pieces of a stripe in any one failure domain at the tier's level, and no two pieces on the same node, so losing any one domain leaves at least k pieces. Sprue spreads pieces as evenly as the domains allow: for RS 8+4 at stage 2, at most 4 to an enclosure, and 3 to each of four enclosures when there are four, which leaves room for one more lost piece. Copies go in c different domains.
  - If the space's policy has too few domains, `/stripe/add` fails: fewer than ⌈n ÷ m⌉ (three enclosures for RS 8+4), or fewer than c for copies. Placing the stripe with less spread would store data that cannot survive the loss its tier promises, with nothing to show it. Failing shows the problem at once, and an operator fixes the policy.
  - Smelt and small sites give each node its own enclosure in the policy, or use a smaller scheme.
- [x] Record placement outside Ingot, so the network can check pieces and repair stripes without Ingot. Decided on 2 December 2026. The staged plan keeps placement in Ingot's Postgres, so the RFC has to say why it departs from that: repair has to work without Ingot.
  - Sprue is the system of record for placement. It chooses the nodes in `/stripe/add`, already holds the allocations, and keeps the stripe record, so repair finds everything it needs in one place.
  - Only sprue changes placement. Repair and balancing run through sprue, or through a service acting with its authority. Ingot never writes placement.
  - Ingot's location table is a cache, filled from the accept receipts when it writes. After a repair or a move, Ingot's entry for the piece is stale, and the read falls back to fetching parity on demand.

## For the repair RFC

Repair is a separate RFC. The MVP repairs nothing, and nothing moves pieces until repair or balancing exists.

- [ ] Design the repair protocol: how a missing or wrong piece is found, who rebuilds it, where the rebuilt piece is placed, and how placement is updated. Placement is kept apart from the stripe record, so a repair does not change S.
- [ ] Whether repair needs a command of its own. Add one only if the design requires it.
- [ ] Degraded reads as repair hints. A reader that finds a piece missing or wrong can report it. A hint is not trusted: whoever receives it checks the piece before acting, and then schedules the repair. Hints cannot be the primary mechanism, because data that is never read would never be repaired.
- [ ] Proactive checks as the primary mechanism: testing pieces on a schedule whether or not they are read. This needs pieces addressable by their own digest. They are ordinary blobs, so they are already content addressed. Say what does the testing, how often, and whether existing proofs of storage on the nodes cover it. Those proofs show a node holds a piece. They do not show the piece can be fetched in time, or that its stripe still has k good pieces.
- [ ] Balancing pieces across nodes. New pieces should go where there is space, and existing pieces should move as nodes are added, fill up or leave, while each stripe keeps its pieces in separate failure domains. Say what decides a move, what carries it out, and how fast it runs next to repair traffic. Each move is a write on the new node and a removal on the old one, which lands on chain. Removing a piece that was folded into a PDP aggregate costs a compaction of that aggregate. Like repair, a move changes placement and does not change S.
- [ ] How Ingot learns that a piece has moved. The deployed topology has no indexing service: Ingot resolves reads from its own location table (Ingot `docs/architecture.md`). One option is to deploy an indexer and an IPNI node, so Ingot follows the location claim the new node publishes. The other is for Ingot to ask sprue for the stripe's current placement, which needs a read command at sprue. The MVP needs neither, because nothing moves pieces until repair or balancing exists.

## Metadata durability

- [x] How the stripe record is protected. Decided on 2 December 2026. Losing it loses the data, because the pieces cannot be reassembled without it.
  - Each record is held twice: in sprue's Postgres, as a new table, and in Ingot's catalog blockstore, which ships to piri with the catalog segments (see where the stripe record lives). Catalog segments are stored as copies, so rebuilding the catalog needs no stripe record first.
  - Sprue's Postgres needs the same replication and backups as the other databases run in infra-central. The RFC adds no protection of its own.
  - A record exists in one place only between the last accept and Ingot committing the manifest. A failure there leaks the stripe, as already accepted under [Protocol](#protocol).
- [x] Protect the catalog block shipments. Decided on 2 December 2026: catalog segments and their index blobs are stored with the copies scheme. Revised on 3 December 2026: from the first implementation, since copies are no longer a fast follow. Each copy holds the whole segment under its own digest, so the indexer's lookup from a block to a byte range inside a segment works unchanged, and reading a segment needs no stripe record. Coding segments would need the indexer to map blocks into stripes, and the record of a segment's stripe could not live in that segment. The cost: a full 64 MiB segment is stored at c times its size.
  - Background: Ingot batches each bucket's new MST nodes and manifests into CAR segments and ships each one to piri as a blob, so the catalog can be recovered. Losing a segment can lose part of a bucket's namespace, which is as bad as losing data, so segments need the same protection as object bodies. A segment seals at 64 MiB or after 5 seconds. Catalog blocks are read by byte range inside a segment (`shard_inclusions` maps a block to its segment and range), which copies serve unchanged. The sharded-dag-index blob shipped with each segment for `/index/add` is stored the same way.

## Coexistence and upgrades

- [x] Whether plain blobs and erasure-coded data are both supported at once. Yes. Plain blobs stay on `/blob/add` and coded data uses `/stripe/add`.
- [x] Which buckets are coded. Decided on 2 December 2026: a region either codes or does not, set by Ingot's scheme setting, as the staged plan has each region store data one way. With the setting, every new write in the region is coded, or stored as copies below 5 MiB once copies land. Without it, writes stay plain blobs as today. There is no per-bucket choice: the plan ties a bucket to its region's kind of storage, and S3 requests have no field to carry one.
  - Ingot does not check routing policies. A coding region whose provider has no policy, or too few domains, has every `/stripe/add` refused by sprue before anything is allocated, and the write fails. That is an operator setup error, reported as such at runtime. Decided on 3 December 2026, after considering three ways to check the scheme against the policy earlier: putting the scheme in the routing policy (rejected, it mixes encoding into routing), a separate encoding policy at sprue (a second policy entity for a problem an error already shows), and a command for Ingot to read a space's policy (sprue still has to check at placement, and Ingot would duplicate the placement rule). No test write before a region starts coding.
  - Existing ZFS regions stay plain. Turning coding on in an existing region would work, since old objects keep their blob extents and new ones get stripe extents, but it mixes both kinds in a bucket, which the plan rules out. Migrating existing data is a later question.
- [x] Upgradability: a later move to a different coding technique should be possible. Decided on 2 December 2026. A new scheme is a new arm of the stripe record. New writes use the new scheme, and existing stripes stay readable as written.
  - Existing data is re-encoded only when its stripes must change, for example when a bucket moves to a tier that survives a site, or to replace small MVP stripes if compaction proves costly. Re-encoding writes a new stripe, updates the stripe extent in the catalog, and removes the old stripe. Future work, and nothing is needed for the MVP.

## Carried over from the staged plan RFC

- [x] The decisions the [staged plan](https://github.com/fil-one/RFC/pull/39) lists to lock, mapped on 2 December 2026:

  | Staged plan decision | Here |
  | --- | --- |
  | Core erasure code | Decided: RS 8+4, see the MVP scheme under [Protocol](#protocol). |
  | Codec output pinned per scheme | Decided: the record's version pins the field, matrix, layout and short-row rule. |
  | Descriptor can name existing blobs as pieces | Departed from: pieces are new, digest-less blobs, and the layout is interleaved. |
  | Failure domains as an ordered path | Decided: a path on each routing policy candidate, see [Placement](#placement). |
  | Small-object approach and threshold | Decided: copies below 5 MiB, in the first implementation. Inline objects are future work. |
  | Multipart run size | Departed from: each part is coded on its own. |
  | One piri per disk, or per enclosure | Out of scope: an operations choice the protocol works with either way. |
  | Off-chain detection of lost pieces | For the [repair RFC](#for-the-repair-rfc), under proactive checks. |
  | Location index across a region, and globally | Stages 3 and 4. Placement starts in sprue. |
  | KEK scope, and multi-site regions in Hilt | Stage 3, out of scope. |
  | Durability target for each tier | For product to set before each tier is sold. |
  | Local bucket moving to Sovereign by re-encoding | Covered by upgradability. |

  - The RFC also departs from the plan in three places, and says why: the catalog changes, with a stripe extent where the plan left the catalog unchanged; the stripe record and placement live in sprue, where the plan kept them in Ingot's Postgres; and `/stripe/add` replaces the multi-blob add.
- [x] MVP: no minimum piece size. Decided on 1 December 2026. Superseded on 3 December 2026 by copies in the MVP, below.
  - Decided on 3 December 2026 by Alan: the copies scheme is built with the rest, not as a fast follow. In a region that codes, Ingot calls only `/stripe/add`, never `/blob/add`: chunks of 5 MiB and above are coded, smaller chunks and catalog segments are stored as copies. The reason: coding every chunk leaves chunks too short to give every data piece a byte, and storing those as plain blobs would mix stripes and blobs in one catalog body. The notes below and elsewhere that call copies a fast follow predate this.
  - Every chunk is coded, whatever its size. The decision can be reversed: each stripe record names its scheme, so stripes written now stay readable after a minimum or a copies arm is added, and only new writes follow the new rule. Small stripes written now keep their small pieces. If their removal cost matters once the aggregation threshold is lowered, they can be re-encoded, which changes their S.
  - Small chunks get small cells, by the cell size rule under [Protocol](#protocol).
  - A zero-byte object has no chunk and no stripe. Its catalog entry has an empty body.
  - Measure throughput on many small objects. Each becomes n allocations, PUTs and accepts plus a stripe record, and the result is the baseline for the copies fast follow and decides when inline objects are worth building.
- [x] Fast follow to the MVP: a copies scheme for blobs below the coding threshold, as in the staged plan. Decided on 2 December 2026. Small data then has three tiers: very small objects inline in the catalog, blobs below the coding threshold as copies, and larger blobs as coded stripes.
  - The coding threshold is 5 MiB: blobs of 5 MiB and above are coded, and smaller blobs are stored as copies. 5 MiB is the smallest S3 part other than the last, so multipart objects are coded whatever part size the client chooses. Decided on 2 December 2026. The staged plan's threshold is k times an 8 MiB minimum piece size, 64 MiB for RS 8+4, which would store most multipart objects as copies, since clients commonly upload 5 to 16 MiB parts. At 5 MiB, RS 8+4 pieces are 640 KiB, below piri's aggregation threshold, so coded pieces are aggregated and each removal costs a compaction.
  - Copies cut a small blob's pieces from n to c (3 copies against 12 pieces for RS 8+4), serve any range from one copy without decoding, and repair by reading one surviving copy.
  - A copies arm of the stripe record holds one digest and the number of copies, and each of the c slots holds that digest, so reads, placement and repair work slot by slot as for coded stripes. Writes use `/stripe/add` with the copies scheme. Ingot sends the bytes to each of the c nodes, and the puts differ by the allocation each names.
  - [x] The number of copies. Decided on 2 December 2026: 3 copies, each in a different enclosure. They survive losing two enclosures, where RS 8+4 at three pieces to an enclosure survives losing one plus one more piece, so copies are at least as safe at the enclosure level that stage 2 targets. Against single losses, 3 copies survive 2 where RS 8+4 survives 4. Matching 4 would take 5 copies, at 5 times the bytes, and pieces are lost mostly with their enclosure. c is a field of the copies arm, so new writes can change it without a protocol change.
  - The durability target for each tier is for product to set before the tier is sold, as the staged plan says. The RFC states the losses each scheme survives and sets no target.
  - [x] Same digest at several nodes in one space. Decided on 2 December 2026: covered by what is already decided. Piri keeps a claim per node, so c copies on c nodes are c separate claims. Sprue records pieces against their stripe and does not list them in the space, so the space's blob list never holds one digest at several nodes. The reference count for shared digests is per node, so it covers copies too. The staged plan's addition to sprue is not needed.
  - [ ] The storage cost: c times the bytes of blobs below the coding threshold. Stage 1's size measurements give the share of bytes this applies to.
  - Copies are still below the aggregation threshold, so each removal costs a compaction per copy: fewer than for small coded pieces, but not none.
  - Replication between storage nodes would save Ingot sending the bytes c times, but adds a second write path. Sprue has disabled code for it. For blobs below the coding threshold the saving is small.
- [x] Whether every piece must be its own PDP piece. Decided on 2 December 2026: no. A piece below piri's aggregation threshold is folded into an aggregate like any small blob, and piri does not change. The staged plan keeps pieces at or above 8 MiB, which it takes from piri's aggregation threshold ([FIL-1656](https://linear.app/filecoin-foundation/issue/FIL-1656)). That threshold applies to all blobs: a blob at or above it becomes its own PDP piece, and a smaller one is folded into a shared aggregate. Ingot's architecture doc (section 6) sets it for deletion cost. A blob that is its own PDP piece is deleted in one on-chain step. Deleting an aggregated blob means compaction: the aggregate is removed and its surviving blobs are re-hashed into a new one and registered again. A lower threshold means more PDP pieces on chain, so the doc proposes 8 MiB, with 16 to 32 MiB as a fallback if transaction counts or fees bite. It is not deployed: piri still runs at 128 MiB.
  - The 5 MiB coding threshold makes RS 8+4 pieces as small as 640 KiB, so requiring every piece to be its own PDP piece would need a threshold below that, or a coding threshold of k times the aggregation threshold: 64 MiB for RS 8+4 at 8 MiB, 256 MiB at 32 MiB.
  - The cost: each removal of an aggregated piece costs a compaction. Pieces are removed more often than ordinary blobs, by stripe removal, repair, balancing and re-encoding, so measure that cost against the removal rate once the 8 MiB threshold is deployed ([FIL-1656](https://linear.app/filecoin-foundation/issue/FIL-1656)). If it proves expensive, re-encode small stripes as copies or tune the threshold.
  - Piri accepts blobs up to about 254 MiB, so a piece can be no larger and a chunk is at most about k × 254 MiB.
- [x] Small data: aggregating several requests into one stripe, so that small multipart parts or small PutObject bodies together reach the minimum size for coding. Considered on 25 November 2026 and unlikely to be pursued. Record it in the RFC as an alternative, with these reasons:
  - A request is acknowledged before its aggregate is full, so it needs a wait or a temporary copy.
  - One stripe holds several bodies, so a catalog entry has to name a range inside a stripe.
  - Deleting one body leaves dead bytes in the stripe until every body in it is gone or it is rewritten.
  - Multipart parts are no easier than unrelated objects. A part can be replaced, left out of the completed upload or never sent, and an abandoned upload leaves an aggregate open.

- [x] Very small objects stored in the catalog. Decided on 2 December 2026: future work, outside the MVP and the copies fast follow. Copies already cover blobs under 5 MiB, so inlining only makes the smallest objects faster, and the small-object throughput measurement decides whether it is worth building. Storj stores segments under about 4 KiB inline in its metadata. Positions for the future design:
  - An inline extent arm, for example `/inlineextent/0`, holds the encrypted envelope directly, exactly as a blob would hold it, so the catalog never carries plaintext. This follows the stripe extent decision: nothing that resolves digests (Ingot's locator, the indexer, other clients) has to recognise an identity digest. Manifests are separate blocks from MST nodes, so only the manifest grows, and a GET is served from it with no stripe, pieces or `/blob/add`.
  - The body is as durable as the catalog, whose segments are stored as copies.
  - Accounting needs nothing more: logical bytes are counted from each version's size, however its body is stored.
  - [ ] Deletion. Catalog segments are never compacted today, so a deleted inline body stays in a shipped segment until catalog GC exists. The bytes are encrypted, so deleting the object's key wrap would make them unreadable. Say whether that meets a delete that must remove data promptly.
  - [ ] The size limit. Storj uses about 4 KiB. Every version writes a new manifest, and every manifest is shipped, cached and read.

## Research

- [x] Survey existing erasure coding techniques: [erasure-coding-survey.md](./erasure-coding-survey.md).
