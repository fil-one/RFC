# RFC: Erasure Coding

Status: Experimental

## Authors

- [Alan Shaw](https://github.com/alanshaw)

## Motivation

The [staged plan for erasure coding](https://github.com/fil-one/RFC/pull/39) sets out how Forge moves from data protected by ZFS inside one disk enclosure to data that survives losing an enclosure, then a data center, then a region. Stage 2 is the first stage that codes data: a stripe of pieces spread across the enclosures of one site, so that losing a whole enclosure loses nothing.

This RFC specifies the protocol and the first implementation for that stage. It adds three commands to the upload service, `/stripe/add`, `/stripe/accept` and `/stripe/remove`, and changes one thing on the storage nodes: what they take as the reason to release a piece. Each piece of a stripe is an ordinary blob, uploaded without a known digest as the [trailer hash RFC] allows, and accepted by its storage node as any blob is. The upload service records which pieces form a stripe, places them across failure domains, and identifies the stripe by the digest of a small record listing its pieces.

Erasure coding is switched on for a whole region at a time. Where it is on, Ingot stores everything as stripes. Data of 5 MiB and above is coded, using systematic Reed-Solomon with 8 data pieces and 4 parity pieces. This stores 1.5 times the data and survives the loss of any 4 pieces, so three pieces in each of four enclosures survive losing an enclosure and one more piece. Smaller data is stored as 3 full copies in 3 enclosures.

The code and its parameters can change as measurements, network layouts and requirements do. Every stripe records the scheme it was written with, so a new scheme applies to new writes and existing stripes stay readable.

Repair is the subject of a separate RFC. This one fixes what repair builds on.

## Terms

- **Enclosure:** a disk enclosure, one chassis of disks that fails as a unit, such as a JBOD shelf. It is the failure domain that stage 2 spreads a stripe across.
- **Stripe chunk:** the bytes coded into one stripe. Ingot cuts each object body or multipart part into stripe chunks, as it cuts bodies into blobs today.
- **Piece:** one of the n blobs a stripe chunk is coded into: k data pieces holding the stripe chunk's bytes, and m parity pieces computed from them.
- **Cell:** the run of bytes dealt to one data piece before moving to the next. A **row** is one cell for each of the n pieces.
- **Stripe:** the n pieces a stripe chunk is coded into, with their record, as in the staged plan. Systems that cut data into cells, such as HDFS and Ceph, use "stripe" for what this RFC calls a row.
- **Stripe record:** the record listing a stripe's scheme and the digest of each piece, in slot order.
- **S:** the CID of the stripe record, which identifies the stripe.
- **Scheme:** the code and its parameters, such as Reed-Solomon with k = 8 and m = 4. Full copies are a scheme too.
- **Encryption chunk:** the span of ciphertext covered by one GCM tag in Ingot's encryption envelope. It is unrelated to a stripe chunk.

## Overview

```mermaid
flowchart TB
  subgraph catalog["Catalog: one object body"]
    e1["stripe S1, offset 0"]
    e2["stripe S2, next stripe chunk"]
  end

  e1 --> r1["Stripe record S1<br/>RS 8+4, cell size, chunk size<br/>12 piece digests in slot order"]
  e2 --> r2["Stripe record S2"]

  subgraph encA["Enclosure A"]
    direction TB
    p1["piece 1"] ~~~ p2["piece 2"] ~~~ p3["piece 3"]
  end
  subgraph encB["Enclosure B"]
    direction TB
    p4["piece 4"] ~~~ p5["piece 5"] ~~~ p6["piece 6"]
  end
  subgraph encC["Enclosure C"]
    direction TB
    p7["piece 7"] ~~~ p8["piece 8"] ~~~ p9["piece 9 (parity)"]
  end
  subgraph encD["Enclosure D"]
    direction TB
    p10["piece 10 (parity)"] ~~~ p11["piece 11 (parity)"] ~~~ p12["piece 12 (parity)"]
  end

  r1 --> encA & encB & encC & encD

  classDef parity fill:#fde68a,stroke:#b45309,color:#1f2937
  class p9,p10,p11,p12 parity
```

A write cuts the body into stripe chunks, encrypts each one, and codes the encrypted bytes into n pieces. The client calls `/stripe/add`, streams the n pieces to the n nodes the upload service allocated, and concludes the n `/http/put` receipts. The upload service then has every node accept its piece, stores the stripe record, and issues a `/stripe/accept` receipt that tells the client the stripe is stored. The client computes S from the piece digests it hashed while streaming, and writes S into its catalog.

A healthy read fetches only data pieces, and only the byte ranges it needs. A read that finds a data piece missing or wrong fetches parity for the rows that piece covers, and decodes.

## Coding a stripe chunk

### The scheme

The scheme for this RFC is systematic Reed-Solomon over GF(2^8). A region that codes uses k = 8 and m = 4. The protocol allows other values, and the stripe record carries them.

The code is defined as follows, and [`klauspost/reedsolomon`] in its default configuration implements it:

- The field is $GF(2^8)$ with the reducing polynomial $x^8 + x^4 + x^3 + x^2 + 1$ (`0x11D`). Addition is XOR.
- $V$ is the $n \times k$ Vandermonde matrix with $V_{r,c} = r^c$, where $r$ is the row number taken as a field element and $0^0 = 1$.
- The encoding matrix is $E = V \cdot T^{-1}$, where $T$ is the top $k$ rows of $V$. The top $k$ rows of $E$ are then the identity, and its last $m$ rows give the parity.
- With $D_i$ for data piece $i$ and $P_p$ for parity piece $p$, byte $j$ of a parity piece is:

$$P_p[j] = \sum_{i=0}^{k-1} E_{k+p,i} \cdot D_i[j]$$

For RS 8+4 the parity rows of the encoding matrix are, in hex:

```
1a 84 ba 33 e7 10 c6 27
84 1a 33 ba 10 e7 27 c6
ba 33 1a 84 c6 27 e7 10
33 ba 84 1a 27 c6 10 e7
```

As a test vector, eight data pieces of four bytes each, holding the bytes `01` to `20` in order (`01020304`, `05060708` and so on to `1d1e1f20`), give the parity pieces `21222399`, `2526272a`, `292a2bd7` and `2d2e2f8e`. An implementation of `/stripe/rs/0` MUST reproduce them.

Systematic means the k data pieces hold the stripe chunk's bytes unchanged, so a healthy read does no decoding. Reed-Solomon stores the least for a given loss tolerance, and survives the loss of any m pieces. Its cost is repair, which reads k pieces to rebuild one, and that cost matters least inside one site. See [Alternatives considered](#other-codes) for the other codes surveyed.

Decoding treats a wrong piece as a missing one. Every piece has a digest, so a reader rejects a wrong piece before decoding.

### The interleaved layout

This layout is usually called striped, after its rows. This RFC calls it interleaved, since a stripe here is the whole set of n pieces. [How Reed-Solomon works](./2026-12-erasure-coding/research/how-reed-solomon-works.md#streaming) compares it with the contiguous layout.

The stripe chunk is dealt out to the k data pieces one cell at a time: the first c bytes to data piece 1, the next c to data piece 2, and so on, returning to data piece 1 after data piece k. Each row of k data cells produces m parity cells, one for each parity piece.

![A stripe chunk of nine and a half cells dealt across four data pieces and two parity pieces, one row at a time](./2026-12-erasure-coding/interleaved-layout.svg)

The diagram shows a stripe chunk of nine and a half cells with RS 4+2. Each row is coded on its own, which is why the encoder needs only one row in memory. The last row is short, as described under [The short last row](#the-short-last-row).

The encoder reads one row at a time, so it holds one row of n cells in memory, 12 MiB for RS 8+4 with 1 MiB cells. All n pieces grow together, and all n uploads run for the whole write.

A byte at offset o in the stripe chunk is at:

- row = o ÷ (k × c)
- data piece = (o mod (k × c)) ÷ c
- offset in the piece = row × c + (o mod c)

A read of a byte range maps to at most one contiguous range in each data piece.

### Cell size

The cell size c is the stripe chunk's length divided by k, rounded up, when that is less than the cap, and the cap otherwise. The cap is 1 MiB.

A stripe chunk smaller than k times the cap is coded in a single row. Each parity piece is then one cell long, so the stored size stays within m bytes of n ÷ k of the stripe chunk, however small it is.

A stripe chunk can be coded only when every data piece gets at least one byte, which is when (k − 1) × c is less than its length. A shorter one would leave data pieces empty, and an empty piece cannot be allocated, so `/stripe/add` refuses it. This affects only stripe chunks of (k − 1)² bytes or fewer, 49 bytes for k = 8. Ingot stores stripe chunks that small as [copies](#small-data).

The rule is the client's: `/stripe/add` carries the cell size, and the stripe record records it.

The cap trades memory against how many nodes a read touches. The encoder holds one row of n cells, so a 1 MiB cap holds 12 MiB per upload for RS 8+4, and 100 concurrent uploads hold about 1.2 GiB. A larger cell keeps more reads within one piece, so they fetch from fewer nodes, and a smaller one spreads even short reads across all k data pieces. HDFS uses 1 MiB cells for the same layout. The cap is a starting point: measuring reads with 1 MiB and 4 MiB cells decides whether it changes, and Ingot can bound memory by limiting how many stripes it uploads at once.

### The short last row

The last row may be short. Its data cells keep their real lengths, and bytes past the end of the stripe chunk count as zeros when parity is computed. Each parity cell in the last row is as long as the row's longest data cell. No padding is stored.

Every piece's length follows from the stripe chunk's length L, k and c. With R = L ÷ (k × c) full rows and r = L mod (k × c) bytes in the last row:

- data piece i, counting from 0, is R × c + min(c, max(0, r − i × c)) bytes
- every parity piece is R × c + min(c, r) bytes

Libraries that need equal-length inputs get the short cells zero-padded in memory, and a decoder trims each rebuilt cell to its computed length.

## The stripe record

### Encoding

The stripe record is a keyed union: a single-entry CBOR map whose key names the scheme and its version, following the pattern Ingot uses for its catalog blocks. A reader MUST decode through a wrapper that fails when no known key is present, so a record in a format the reader does not know fails to decode instead of decoding as empty.

```ipldsch
type StripeRecord union {
  | ReedSolomonStripe "/stripe/rs/0"
  | CopiesStripe      "/stripe/copies/0"
} representation keyed

type ReedSolomonStripe struct {
  size     Int          # length of the stripe chunk in bytes, after encryption
  k        Int          # data pieces; m is the length of pieces less k
  cellSize Int
  pieces   [Multihash]  # piece digests in slot order, data then parity
}

type CopiesStripe struct {
  size   Int        # length of the blob in bytes, after encryption
  digest Multihash
  copies Int        # c, one slot for each copy
}

# A multihash: the hash function's code, the digest length and the digest.
type Multihash bytes
```

The record is encoded as DAG-CBOR. S is the CID of the encoded record, with the DAG-CBOR codec and a SHA2-256 multihash, and covers the union key. Two parties that encode the same record get the same S.

The record holds nothing that can change after it is written. It does not contain S, and it does not say where pieces are stored, because repair and balancing move pieces without changing S.

### What a version pins

A version of a scheme pins everything needed to reproduce every piece byte for byte, so that repair can rebuild a piece identical to the one lost. For `/stripe/rs/0` that is the field and its polynomial, the encoding matrix, the interleaved layout, the cell order within a row and the short last row. Changing any of them is a new version, and readers support each version they may find.

### Where the record is kept

The upload service stores each stripe record when every piece is accepted, as the system of record for repair. Ingot also stores each record in its catalog block store, as a block the catalog entry links to by S. Ingot has the record in hand when it writes, so the read path never fetches a record from the upload service, and the record ships with Ingot's catalog segments. DAG-CBOR gives every record one encoding, and the record is content addressed by it, so the two copies cannot disagree.

## `/stripe/add`

An authorized agent MAY invoke `/stripe/add` on a space to store a chunk of data as a stripe. The response carries an allocation, an `/http/put` task and a `/blob/accept` task for each slot, and one `/stripe/accept` task for the stripe, where `/blob/add` carries one allocation, one put and one `/blob/accept`.

### Arguments

```ipldsch
type AddArguments struct {
  scheme     Scheme  # the scheme and its parameters
  size       Int     # length of the stripe chunk in bytes, after encryption
  digestCode Int     # multihash code every piece is hashed with
}

type Scheme union {
  | ReedSolomonScheme "/stripe/rs/0"
  | CopiesScheme      "/stripe/copies/0"
} representation keyed

type ReedSolomonScheme struct {
  k        Int
  m        Int
  cellSize Int
}

type CopiesScheme struct {
  copies Int
}
```

The `scheme` argument uses the same keys as the stripe record and carries the scheme's parameters. The upload service computes each piece's length from `size` and the scheme, so it can make digest-less allocations before any byte is sent.

The invocation MUST contain a unique nonce. The `/http/put` key is derived from the task link, as in the trailer hash RFC, and two stripe chunks of the same size and scheme would otherwise share it. An invocation without a nonce MUST fail with the error name `MissingNonce`.

The invocation MUST expire, at most an hour after the upload service receives it. The same invocation can be sent again until it expires, and the upload service keeps what it needs to answer it for that long. An invocation that has no expiry, or a later one, MUST fail with the error name `InvalidExpiration`. An upload service MAY allow a minute for an issuer whose clock runs ahead.

A client that loses the response sends the same invocation again. The upload service MUST answer it with the tasks it first issued and allocate nothing new, for as long as the stripe is pending. Once the `/stripe/accept` task has run, it MUST also answer with that task's receipt and what the receipt names, until the invocation expires. An invocation that failed is tried again when it is sent again.

The invocation MUST fail with:

1. `UnsupportedScheme` if the scheme key is not one the upload service supports.
1. `InvalidScheme` if k or m is less than 1, if k + m is greater than 256 (the limit for GF(2^8)), if `copies` is less than 1 or greater than 256, or if the cell size is less than 1.
1. `InvalidSize` if `size` is 0, or if a Reed-Solomon scheme would leave any data piece empty. A zero-byte body has no stripe, and data too short to code is stored as copies.
1. `PieceTooLarge` if the largest piece would exceed the largest blob the storage nodes accept.
1. `UnsupportedDigestCode` if `digestCode` is not SHA2-256 (`0x12`). Implementations MUST support SHA2-256.
1. `NoRoutingPolicy` if the space has no routing policy, or refers to one that no longer exists.
1. `InsufficientFailureDomains` if the space's routing policy sets no `level`, or its candidates cannot satisfy the [placement rule](#placement).
1. `CandidateUnavailable`, the error name `/blob/add` uses, if the policy's candidates can satisfy the placement rule but too few of them are taking data.

The upload service does not check the cell size rule. It checks only that the pieces fit.

### Allocations and puts

The upload service chooses n storage nodes by the [placement rule](#placement) and invokes `/blob/allocate` on each, without a digest, with `blob.digestCode` and the slot's piece length as `blob.size`, as the trailer hash RFC specifies. The `cause` of every allocation is the `/stripe/add` task link.

A node may refuse its allocation, or fail to answer in time. The upload service then keeps the allocations that succeeded, leaves that node out, and chooses a node for each failed slot by the placement rule, counting the nodes that hold slots. It repeats this until every slot is allocated. When no node is left that the rule allows, the invocation fails with `CandidateUnavailable`, and the upload service invokes `/blob/reject` for each allocation it made, so the nodes do not hold room for a stripe that will not come.

All n `/http/put` tasks share one subject: the [`did:key`] of the Ed25519 key whose seed is the last 32 bytes of the multihash of the `/stripe/add` task link. The tasks differ by the allocation each names in `destination`. No two slots of a stripe are allocated on the same node.

### Receipt

```ipldsch
type AddOK struct {
  site Promise  # await/ok on the /stripe/accept task
}
```

The container carries the n `/blob/allocate` invocations and receipts, the n `/http/put` invocations, the n `/blob/accept` invocations, and the [`/stripe/accept`](#stripeaccept) invocation.

### Keeping pieces apart from blobs

Pieces are not the space's blobs. When a concluded `/http/put` resolves to an allocation the upload service made for a `/stripe/add`, it records the put against that stripe. It does not accept the piece as a blob and does not list it in the space. `/blob/remove` with a piece's digest does nothing to the stripe, and a client cannot remove a single piece.

A storage node keeps one claim for each digest and space. Two things in one space can rely on the same claim on the same node: a plain blob with the same bytes as a piece, or two stripes that share a piece. The upload service counts references for each space, node and digest across the space's blobs and the pieces of its stripes, and releases a node's claim only when nothing else in the space refers to it.

## `/stripe/accept`

`/stripe/accept` is the task that completes a stripe. The upload service issues the invocation when it answers `/stripe/add`, and runs it itself once the client has concluded every `/http/put`. Its receipt tells the client what became of the stripe, whatever the outcome.

Accepting a stripe as a whole, and no piece before the last put is concluded, means a stripe that cannot complete has nothing accepted on any node. Its allocations are dropped with `/blob/reject`, which needs no word from the space.

```ipldsch
type AcceptArguments struct {
  space   DID
  _accept [Promise]  # await/ok on each slot's /blob/accept task, in slot order
}

type AcceptOK struct {
  stripe Link    # S
  site   [Link]  # the location commitment for each slot's piece, in slot order
}
```

The upload service is the issuer, audience and subject of the invocation. Each slot's `/blob/accept` task awaits the slot's `/http/put`, and the upload service fixes both when it answers `/stripe/add`. It sends the `/blob/accept` to the slot's node later, when it runs this task. The accept promises make the task unique to its `/stripe/add`, and let a node tell which stripe a piece was accepted for: a node records the `/blob/accept` task that made each of its claims.

### Running the task

The client streams each piece to its slot's address, hashing it as it sends, and concludes the `/http/put` receipts with `/ucan/conclude`, as for a digest-less blob. It MAY conclude them one at a time or several in one invocation. It MUST send each `/http/put` invocation alongside its receipt, so the upload service can find the slot the put filled without looking the invocation up. The upload service records each concluded put and the digest its receipt reports, and accepts nothing yet.

When the last of the n puts is concluded, the upload service has a digest for every slot, and runs the task:

1. If the scheme is copies and the reported digests differ, the client sent different bytes to different nodes, and no record can describe the result. The task fails with `DigestMismatch`.
1. It encodes the stripe record from the reported digests and computes S. If the space [already holds S](#a-stripe-the-space-already-holds), the task succeeds with the stripe the space holds.
1. Otherwise it invokes each slot's `/blob/accept` on its node, built as the trailer hash RFC specifies for a digest-less blob, with the slot's put receipt as evidence. Each node checks the digest it computed against the receipt, as it does for any digest-less blob.
1. When all n pieces are accepted, it stores the record and the node of each slot, and the task succeeds with S and the n location commitments.

Every digest in a stored record is one a storage node computed and verified, so nothing in the record rests on the client's word.

The task MUST fail with:

1. `PutFailed` if the client concludes any `/http/put` with a failure.
1. `DigestMismatch` if the copies of a copies stripe were put with different digests.
1. `PieceNotAccepted` if a storage node refuses to accept a piece, as it does when the bytes it received do not match the digest in the put receipt, or does not answer.
1. `StripeExpired` if the [deadline](#incomplete-stripes) passes before the stripe completes.
1. `StripeExists` if the space came to hold S, from another add of the same data, after nodes had begun to accept the pieces of this one.

When a node cannot be reached, the upload service tries its `/blob/accept` again for a short time, a few minutes at most, and then fails the task. The accept is idempotent. Any failure a node returns fails the task at once: the client retries the write, and the upload service does not retry it on the client's behalf.

When the task fails, the upload service invokes `/blob/reject` for every allocation that was not accepted. The stripe is no longer pending and has no S, and the client fails the write. The S3 client retries it, and the retry is a new `/stripe/add` with nodes chosen afresh.

A task can fail with `PieceNotAccepted`, `StripeExpired` or `StripeExists` after some nodes accepted their pieces, when a node fails, misbehaves or cannot be reached between the last put and its accept. The upload service then invokes `/blob/release` on each node of the stripe, subject to the reference count, with this task as the [cause](#releasing-a-piece). This add stored no S for the space to remove, so the failed task is the reason the node is given.

### The receipt

The upload service issues the receipt. When the `/ucan/conclude` that delivers the last put completes the stripe, its response carries the receipt, the n `/blob/accept` receipts and the location commitments they name. Otherwise the client fetches the receipt by the task link, as it fetches any receipt.

The client already holds every digest, because it hashed every piece as it sent it, so it computes S itself and checks it against the receipt. The write is complete only when the receipt is a success.

### A stripe the space already holds

S follows from the scheme, the size and the piece digests, so the same bytes stored twice with the same scheme give the same S. This happens with data stored without encryption. An encrypted envelope differs on every write.

When the reported digests give an S the space already holds, the upload service accepts none of the new pieces. It invokes `/blob/reject` for each new allocation, keeps the record and placement it has, and the task succeeds with S and the location commitments of the pieces the space holds. The space holds S once, however many times it was added, and one `/stripe/remove` removes it.

The upload service may find that the space holds S only after some nodes accepted pieces for this add: a node could not be reached, and another add of the same data completed before the accept was tried again. The task then fails with `StripeExists`, so that the pieces accepted for this add are [released](#releasing-a-piece). The space still holds S, and a client that adds the data again gets the stripe the space holds.

The check uses digests the client reported, and that is safe. A client that reports the digests of a stripe its space holds, having sent other bytes, gets back the stripe the space holds and has its new bytes dropped.

For one S in one space, the upload service accepts a stripe and removes it one at a time. A stripe accepted after a removal of S is stored afresh.

A client that writes the same bytes while it removes them has to order the two itself. If a write of S is accepted just before a removal of S that was decided earlier, the upload service drops the new pieces and then removes the old ones, and the write is left with nothing. Ingot's rule is under [Removing](#removing).

### Incomplete stripes

A stripe whose puts are not all concluded never completes, and has no S. Its pending record takes as its deadline the latest expiry of its allocations, plus a short grace period. At the deadline the task fails with `StripeExpired`, as above, so a client that asks later learns what happened. There is no `/stripe/abort`.

## `/stripe/remove`

An authorized agent MAY invoke `/stripe/remove` on a space to remove a stripe.

```ipldsch
type RemoveArguments struct {
  stripe Link  # S
}

type RemoveOK struct {}
```

The upload service deletes the stripe record from the space and releases each piece's claim on its node, subject to the reference count. The nodes delete the bytes afterwards, as they do for removed blobs.

The space stops holding S at the receipt, and the releases may finish after it. A [release](#releasing-a-piece) needs the stripe record, and only the upload service holds it. So the upload service MUST keep what each release needs until that release has succeeded: the record, the node of the slot, and the `/stripe/remove` invocation with its proofs. A release that fails is then sent again as it was.

A node checks that the removal it is shown is still valid, so a release can be sent again only until the `/stripe/remove` invocation expires. A node that cannot be reached for longer keeps its piece. `/blob/remove` has the same limit today.

The command is idempotent. Removing a stripe the space does not hold, or has already removed, succeeds. A successful receipt is final, as a `/blob/remove` receipt is: afterwards the space holds no stripe S.

An incomplete stripe cannot be removed with this command, because it has no S. Its `/stripe/accept` task ends it.

### Releasing a piece

A storage node releases a space's claim on a blob when the upload service invokes `/blob/release`. The node does not take the upload service's word that the space asked for the removal. Today the release names a `/blob/remove` invocation as its cause, and the node checks that the invocation is rooted at the space and names the digest.

A stripe is removed by S, and S names no digest. So this RFC adds a second cause a node accepts: a `/stripe/remove` invocation. The upload service puts the stripe record in the metadata of the `/blob/release` invocation, under the key `record`, as the record's DAG-CBOR bytes. The node MUST check that:

- the invocation is a valid `/stripe/remove` whose subject is the release's space, with a proof chain rooted at the space
- the release's metadata holds a record whose link is the `stripe` the `/stripe/remove` names
- the record lists the release's digest as one of its pieces

The record comes from the upload service, which the node does not trust to speak for the space. The node needs no such trust: the space signed S, and only the stripe's own record hashes to S. The arguments of `/blob/release` do not change, and a client removing a stripe sends nothing but S.

A stripe that failed after some of its pieces were accepted was never stored, and the space has no S to remove. So a node accepts a third cause: the [`/stripe/accept`](#stripeaccept) task that failed. The upload service sends that invocation, its receipt, and the space's `/stripe/add` invocation with its proofs, with the `/blob/release`. The node MUST check that:

- the `/stripe/accept` and its receipt are signed by the upload service that issued the release, and the receipt is a failure
- the `space` in the task's arguments is the release's space
- the `/blob/accept` task that made the node's claim on the release's digest for the space is one of those the task names
- the allocation that claim accepted names the `/stripe/add` as its cause, and the `/stripe/add` is a valid invocation whose subject is the release's space, with a proof chain rooted at the space

The last two checks tie the release to the space. The `/stripe/accept` is the upload service's own invocation, so the accepts it lists show nothing by themselves: it could list the accept of any blob. The allocation shows what the space asked for, so only a piece allocated for a stripe the space added can be released this way. That the stripe failed is the upload service's to say, and the node takes its receipt for it.

Both invocations are issued when the stripe is added, and the stripe can fail long after they expire. The node validates the `/stripe/add` as of the moment before its expiry, and does not check the expiry of the `/stripe/accept`, whose receipt shows that it ran. The upload service keeps the `/stripe/add` and its proofs with its record of the pending stripe.

A node that holds no accepted claim for the space and digest succeeds and drops nothing.

A release that fails any check fails as a release with a bad `/blob/remove` cause does today.

## Placement

### Failure domains

A storage node's place in the failure domains is a property of its candidate entry in a [routing policy]. The policy's manager sets it, so the upload service does not rely on a node's own account of where it is.

This RFC changes the arguments of `/routing/put` in the [routing protocol]. A candidate, empty today, gains a `path`, and the policy gains a `level`:

```ipldsch
type PutArguments struct {
  candidates CandidateSet
  level      optional Int  # the path level stripes are spread across
}

# The candidate set of a routing policy, keyed by storage node DID.
type CandidateSet { DID: Candidate }

type Candidate struct {
  path optional [String]  # region, site, enclosure, disk, widest first
}

type DID string
```

The `path` names the node's region, site, enclosure and disk, in that order. Recording every level now lets a later stage spread across sites or regions without collecting new labels. A node that moves is one `/routing/put` with its new path, and a node in two policies may carry a different path in each, since a stripe is placed within one policy.

The policy's `level` names how widely its stripes are spread: index 2, the enclosure, for stage 2, and index 1, the site, once stripes span data centers.

When a policy sets a `level`, every candidate needs a `path` that reaches it. A `/routing/put` MUST fail with the error name `InvalidPath` if it sets a `level` and any candidate has no `path`, or a `path` with no entry at that index. A policy without a `level` stores no stripes, and its candidates need no `path`.

### The placement rule

The upload service places a stripe within the space's routing policy so that:

- no two pieces are on the same node
- no failure domain at the policy's level holds more than m pieces
- pieces are spread across the domains as evenly as they allow

For RS 8+4 across enclosures this means at most 4 pieces to an enclosure, and 3 to each of four enclosures when four are available. Losing any one enclosure then leaves at least 8 pieces. Copies go to c different domains.

If the policy's candidates cannot hold the stripe by this rule, `/stripe/add` fails with `InsufficientFailureDomains`. That is the case when the policy has fewer than ⌈n ÷ m⌉ domains at its level, or fewer than c for copies, and also when it has enough domains but too few nodes in them: three enclosures of two nodes each cannot hold the 12 pieces of RS 8+4. A policy without a `level` fails the same way. A stripe placed with less spread could not survive the loss its region is meant to survive, and nothing would show it. Failing shows the setup error on the first write.

The upload service makes this check against every candidate of the policy, whether or not the node is taking data, so `InsufficientFailureDomains` always means the policy needs changing. When the policy could hold the stripe but too few of its nodes are taking data at the time of the write, `/stripe/add` fails with `CandidateUnavailable`, as `/blob/add` does when no candidate can serve it. The upload service never places a stripe with less spread to work around a node that is out of service.

Among the placements the rule allows, the upload service chooses nodes by their weights, as it does for a blob.

Placement is recorded. The upload service records the node of each slot when it allocates, and only the upload service changes placement, through repair or balancing. Ingot keeps the location of each piece it writes, from the `/stripe/accept` receipt, and reads from it. Until repair can tell Ingot that a piece has moved, that record is the only one Ingot has, so Ingot does not discard a location on a node's answer.

## Ingot

### Which regions code

Ingot codes when its scheme setting is set, which makes every new write in its region a stripe. Without the setting, writes stay plain blobs, as today. There is no per-bucket choice: each region stores data one way, as the staged plan has it, and an S3 request has nowhere to carry one. A later stage that offers a tier per bucket needs a scheme setting for each bucket in Ingot and a routing policy for the bucket's space, and no change to the protocol.

Ingot's scheme and the space's routing policy are set separately, and nothing checks that they fit until a write. Sprue refuses `/stripe/add` with `NoRoutingPolicy` or `InsufficientFailureDomains` before it allocates anything, so a mismatch fails the S3 write with no bytes uploaded, and Ingot reports it as a configuration error. `CandidateUnavailable` is a different case: the policy fits and some of its nodes are out of service, so Ingot fails the write as it does when `/blob/add` returns that error, and the S3 client retries.

### Writing

Today Ingot splits any body larger than its `max_blob_size` setting into several blobs. The setting defaults to just under the largest blob a storage node accepts, 266,338,304 bytes (about 254 MiB), leaving room for the encryption envelope. The limit exists because storage nodes build each blob's piece commitment in memory, and may rise if they learn to build it as a stream.

Ingot cuts each PutObject body or multipart part into the largest stripe chunks whose pieces each fit on a node. That is k × `max_blob_size`, just under 2 GiB of plaintext for RS 8+4, and stripe chunks grow if the limit rises. The size holds while the storage node limit is a whole number of cells, as 254 MiB is with 1 MiB cells. With a cell size that does not divide the limit, such as 4 MiB, the first data pieces take a full cell in the last row and pass the limit, so the stripe chunk has to be smaller. A 5 GiB part becomes 3 stripes and 36 pieces. Pieces of a full stripe chunk are large enough to be removed from the chain in one step, and only the last stripe chunk of a body is smaller.

Each multipart part is stored on its own. S3 parts are at least 5 MiB, except the last, so every part but a short last one is coded, whatever part size the client chooses.

A stripe chunk under 5 MiB is stored with the copies scheme, as [Small data](#small-data) describes. Ingot calls `/stripe/add` for everything it stores, and never `/blob/add`.

Ingot encrypts each stripe chunk before coding it, exactly as it encrypts a blob today, and codes the whole envelope. Coding the ciphertext means storage nodes only ever hold encrypted bytes, and **repair can rebuild a piece from k others without the content key**.

For each stripe chunk Ingot encrypts the bytes, codes the envelope with the interleaved layout, calls `/stripe/add`, streams the n pieces, concludes the n puts, and waits for the `/stripe/accept` receipt. With the copies scheme there is no coding, and Ingot streams the envelope to each of the c nodes. When the receipt is a success, Ingot checks its S against the one it computed, stores the stripe record, keys the encryption parameters by S, records the location of each piece from the receipt, and commits the catalog entry. When the receipt is a failure, Ingot fails the write.

A multipart part is acknowledged before its stripes are accepted. UploadPart answers once the pieces are stored on their nodes, as it answers today once a part's blobs are. Ingot then concludes the puts and waits for the receipt in the background, while the client uploads other parts. Complete commits a part only when its stripes are accepted. A part with a stripe that failed is refused at Complete, and the client uploads that part again.

In a bucket without encryption a write can produce an S the bucket [already holds](#a-stripe-the-space-already-holds). The receipt then names the locations of the pieces the space holds, which may be on other nodes than the ones this write sent to, and Ingot records the locations the receipt gives.

### The catalog

A coded body lists its stripes in place of blobs, as a list of S and plaintext offset pairs. Its manifest is written under a new manifest union key, `/objectmanifest/2`, next to `/objectmanifest/1`, and its body holds a stripe list and no blob list. A long list continues in extent blocks under a new extent union key, `/stripeextent/0`, next to `/blobextent/0`.

The union key says which kind of body a catalog entry holds, so old manifests decode unchanged and a reader never has to guess what a digest names. An Ingot that predates stripes fails to decode a coded body's manifest, where a new field on the existing manifest would have it read a body with no blobs.

### Reading

A ranged read finds the stripes that cover the range from their offsets and loads each stripe record from the catalog block store. It maps the plaintext range onto the encryption envelope, as it does for a blob today, then maps the envelope range onto each data piece with the formulas under [The interleaved layout](#the-interleaved-layout). It fetches at most one range from each of the k data pieces, in parallel, and reassembles the cells in order.

A data piece fails when its node does not answer, stalls, answers that it does not hold the piece, or reports an internal error of its own, and when the piece fails a check. The reader then reads the rows that hold the rest of the range from k of the remaining pieces, data pieces before parity, decodes the failed piece's cells, and trims the result. A healthy read fetches no parity. Any other error fails the read as itself, because every node would give the same answer.

Ingot waits 5 seconds for a node's first byte and 15 seconds for a stream that has stopped, and both are settings. It remembers, for the rest of the request, a node that did not answer, stalled or reported an internal error, so the later stripes of a body read around that node's pieces without waiting for it. A node that answers that it does not hold a piece is skipped for that piece only, since it may hold others.

A piece can also fail after part of the response has been sent. Every byte already sent has passed its check, so the reader carries on from the first encryption chunk it has not sent: it asks for the piece from another node that holds it, when there is one, and otherwise reads the rest of the range without that piece. When fewer than k pieces can be read it closes the connection, as a failed blob read does today, and the S3 client retries.

Ingot opens the pieces of the first stripe in the range before it answers. When fewer than k of them can be opened, the read fails with a `ServiceUnavailable` error (503) and no body, which the S3 client retries.

A stripe stored as copies is read from one copy, as a blob is today. The reader takes the copies in a random order for each read, so reads spread across the nodes that hold them. When a copy fails or stalls, it moves to the next and carries on from the byte it reached, and it tries each copy once.

The reader moves to another copy for the same failures that make it read around a piece of a coded stripe, and any other error fails the read. A node that says it does not hold a piece is logged, and Ingot keeps the location it recorded.

A piece digest covers the whole piece, so a range read cannot check what it fetched against the digest unless it fetches the whole piece. Range reads of plain blobs have the same limit today. Ingot's envelope carries a GCM tag for each encryption chunk, so altered bytes fail to decrypt. A bucket without encryption has no such check on a range, as today.

A failed tag says that some fetched range was wrong, and does not say which piece it came from. When an encryption chunk fails to decrypt, the reader first looks for one wrong piece. It fetches one parity piece's cells for the rows that hold the chunk, and decodes those rows with each data piece left out in turn until the chunk decrypts. That is at most k decodes of a few rows, quick enough to finish inside the response. The piece left out when the chunk decrypts is the wrong one. The reader reads the rest of the stripe without it, and does not use that piece's node again in the request. A copy that fails a tag is handled the same way: the reader moves to a copy on another node.

When no choice decrypts, more than one piece is wrong, and the read fails as a blob that returns wrong bytes does today. Finding the wrong pieces then means checking whole pieces against their digests in the stripe record, up to n pieces of about 254 MiB each for a full stripe. That is too much to do inside a response, and it belongs to repair. Ingot logs the stripe as needing repair.

### Removing

Ingot calls `/stripe/remove` wherever it releases a blob today: overwrites, version and object deletes, multipart aborts and bucket deletes. Two bodies in a bucket can hold the same S, so Ingot counts the bodies that refer to each S, as it counts references to a blob's digest today, and calls `/stripe/remove` when the last one goes.

The reference rule is the one for blobs, and stripes are added and released by tasks of their own, on a queue separate from the blob queue. A catalog entry's kind says which queue releases what it lists, so a release never has to work out whether a digest is a blob's or a stripe's. Ingot keeps no count for a piece. It removes S, and the upload service decides what happens to each piece, as [Releasing a piece](#releasing-a-piece) describes.

A write counts as a reference before its stripe exists. Ingot hashes every piece as it streams, and the upload service accepts the stripe only when Ingot concludes the last `/http/put`, so Ingot knows S before the upload service does. It records a pending reference to S before it concludes the puts, and a removal of S does nothing while any reference remains, pending ones included. For one S, Ingot never concludes a write and runs a removal at the same time. It orders the add and release of a blob's digest in the same way today. It deletes the encryption parameters for S, which makes the stripe's bytes unreadable even before the nodes delete them.

### The local cache

Ingot keeps a local copy of each blob a PutObject writes, in a file named by the blob's digest, and a read tries the cache before the network. A cached copy lasts an hour from its last read, or until the cache passes its size budget.

A coded PutObject caches the k data pieces of each stripe, each under its own digest, once the stripe is accepted. Parity pieces are not cached, because a healthy read fetches none. A stripe stored as copies caches one file. A read opens each piece by its digest, so it finds a cached piece as it finds a cached blob. A multipart part keeps no local copy, as today.

When Ingot removes a stripe, it evicts each of the stripe's piece digests from the cache. The eviction leaves a file that something else still names: a piece of another stripe, in any space, or a blob with the same digest. A blob and a piece can share a digest in a bucket without encryption, where a blob written before the region coded and a later stripe of copies of the same bytes have the same one.

### Catalog shipments

Ingot's catalog segments and their index blobs are stored as copies, whatever their size. Each copy holds the whole segment under its own digest, so the existing lookup from a catalog block to a byte range inside a segment works unchanged, and reading a segment needs no stripe record. A full 64 MiB segment is then stored three times.

`/index/add` requires the index to be stored in the space. The upload service accepts an index that is a blob listed in the space, as today, or a piece of a stripe the space holds.

## Accounting

Stored bytes are counted _without_ parity, extra copies or encryption overhead. Egress is the decoded, decrypted bytes served to the S3 client, as `/s3/usage/report` already carries.

Pieces are not listed in the space, so stored bytes cannot be read from the space's blobs. `/s3/usage/report` gains stored bytes, reported as object counts are:

```ipldsch
type ReportArguments struct {
  egress  [SpaceEgress]
  objects [SpaceObjects]
  stored  [SpaceStored]
}

type SpaceStored struct {
  space DID
  hours [HourStored]
} representation tuple

type HourStored struct {
  hour    Int  # start of the hour, Unix seconds
  added   Int  # logical bytes the space has ever gained
  removed Int  # logical bytes the space has ever lost
} representation tuple
```

Logical bytes are the S3 object size, as AWS bills it. Every version counts, from its commit until its delete. Parts of multipart uploads count from when they are stored until they are replaced, left out at Complete, or aborted, so a completed object's bytes are already counted when Complete runs. Ingot counts every region this way, whatever its scheme, so stored bytes have one source.

## Small data

Stripe chunks under 5 MiB are stored as 3 full copies in 3 different enclosures, through `/stripe/add` with `/stripe/copies/0`. Three copies survive losing two enclosures, and serve any range from one copy without decoding. A small body then costs 3 allocations where coding it would cost 12. 5 MiB is the smallest S3 part other than the last, so multipart objects are coded whatever their part size.

The threshold is Ingot's. The upload service accepts either scheme at any size, and refuses only a Reed-Solomon stripe too short to give every data piece a byte.

Small copies are folded into the storage nodes' shared on-chain aggregates, as small blobs are, so each removal costs a compaction of its aggregate.

## End-to-end example

Alice's space stores a stripe chunk of 3,000,000 bytes with RS 2+1, the kind of scheme a local stack runs. Its routing policy puts three nodes in three enclosures and spreads across enclosures.

The cell size is the stripe chunk's length divided by k, 1,500,000 bytes, which is above the 1 MiB cap, so the cell size is 1,048,576 bytes. A row of data is 2,097,152 bytes, so there is one full row and a last row of 902,848 bytes. Data piece 1 is 1,048,576 + 902,848 = 1,951,424 bytes. The last row's data all falls in data piece 1's cell, so data piece 2 is 1,048,576 bytes. The parity piece is as long as the longest data piece, 1,951,424 bytes.

![The three pieces of the RS 2+1 example drawn to scale, with the range read in step 7 at offset 1,451,424](./2026-12-erasure-coding/example-pieces.svg)

> ℹ️ Note: examples show the invocation payload; the enclosing signed envelope is elided. We use `// "/": "bafy.."` comments to denote the task link of the invocation.

### 1. Client invokes `/stripe/add`

```jsonc
{ // "/": "bafy..stripeAdd"
  "iss": "did:key:zIngot",
  "aud": "did:web:upload.example.com",
  "sub": "did:key:zAliceSpace",
  "cmd": "/stripe/add",
  "args": {
    "scheme": {
      "/stripe/rs/0": { "k": 2, "m": 1, "cellSize": 1048576 }
    },
    "size": 3000000,
    "digestCode": 18
  },
  "prf": [{ "/": "bafy..dlgAlice" }],
  "nonce": { "/": { "bytes": "c3RyaXBl" } },
  "exp": 1735689600
}
```

### 2. Upload service allocates the three slots

The upload service resolves the space's routing policy, places one piece in each enclosure, and invokes `/blob/allocate` on each node without a digest. Each allocation carries its slot's piece length and the `/stripe/add` task link as its cause. The allocation for slot 1:

```jsonc
{ // "/": "bafy..alloc1"
  "iss": "did:web:upload.example.com",
  "aud": "did:key:zNodeA",
  "sub": "did:key:zNodeA",
  "cmd": "/blob/allocate",
  "args": {
    "space": "did:key:zAliceSpace",
    "blob": { "digestCode": 18, "size": 1951424 },
    "cause": { "/": "bafy..stripeAdd" }
  },
  "prf": [{ "/": "bafy..dlgNodeA" }],
  "nonce": { "/": { "bytes": "YWxsb2Mx" } },
  "exp": 1735689600
}
```

Slot 2 goes to `did:key:zNodeB` with a size of 1,048,576, and slot 3, the parity piece, to `did:key:zNodeC` with a size of 1,951,424. Each node returns an upload address, as in the trailer hash RFC.

### 3. Upload service builds the put tasks and the accept task

All three `/http/put` tasks share one subject, the key derived from the `/stripe/add` task link. They differ by the allocation each names. The put for slot 1:

```jsonc
{ // "/": "bafy..put1"
  // Ed25519 key derived from the /stripe/add task link
  "iss": "did:key:zStripe...der",
  "aud": "did:key:zStripe...der",
  "sub": "did:key:zStripe...der",
  "cmd": "/http/put",
  "args": {
    "body": { "digestCode": 18, "size": 1951424 },
    "destination": { "await/ok": { "/": "bafy..alloc1" } }
  },
  "meta": {
    "keys": {
      "id": "did:key:zStripe...der",
      "keys": {
        "did:key:zStripe...der": { "/": { "bytes": "gCY...priv" } }
      }
    }
  },
  "prf": [],
  "nonce": { "/": { "bytes": "cHV0MQ" } },
  "exp": 1735689600
}
```

The upload service fixes the `/blob/accept` task of each slot, which awaits the slot's put, and issues one `/stripe/accept` task for the stripe, to itself. It names the three accepts in slot order:

```jsonc
{ // "/": "bafy..stripeAccept"
  "iss": "did:web:upload.example.com",
  "aud": "did:web:upload.example.com",
  "sub": "did:web:upload.example.com",
  "cmd": "/stripe/accept",
  "args": {
    "space": "did:key:zAliceSpace",
    "_accept": [
      { "await/ok": { "/": "bafy..accept1" } },
      { "await/ok": { "/": "bafy..accept2" } },
      { "await/ok": { "/": "bafy..accept3" } }
    ]
  },
  "prf": [],
  "nonce": { "/": { "bytes": "" } },
  "exp": 1735689600
}
```

### 4. Upload service responds to `/stripe/add`

The receipt holds one promise, on the `/stripe/accept` task. The container carries the three allocate invocations and receipts, the three put invocations, the three `/blob/accept` invocations, and the `/stripe/accept` invocation.

```jsonc
{
  "iss": "did:web:upload.example.com",
  "aud": "did:web:upload.example.com",
  "sub": "did:web:upload.example.com",
  "cmd": "/ucan/assert/receipt",
  "args": {
    "ran": { "/": "bafy..stripeAdd" },
    "out": {
      "ok": {
        "site": { "await/ok": { "/": "bafy..stripeAccept" } }
      }
    }
  },
  "iat": 1735689500
}
```

### 5. Client streams the pieces and concludes the puts

The client encodes the stripe chunk one row at a time and streams the three pieces to their addresses at once, hashing each as it sends. It issues a receipt for each put with the digest it computed, and concludes them with `/ucan/conclude`. The put receipt for slot 1:

```jsonc
{
  "iss": "did:key:zStripe...der",
  "aud": "did:key:zStripe...der",
  "sub": "did:key:zStripe...der",
  "cmd": "/ucan/assert/receipt",
  "args": {
    "ran": { "/": "bafy..put1" },
    "out": {
      "ok": {
        "blob": { "digest": { "/": { "bytes": "EiB...p1" } } }
      }
    }
  },
  "iat": 1735689520
}
```

The upload service records each concluded put, and accepts nothing until it has all three.

### 6. The upload service accepts the stripe

With the third put concluded, the upload service encodes the stripe record from the three reported digests in slot order and computes S:

```jsonc
{ // "/": "bafy..S"
  "/stripe/rs/0": {
    "size": 3000000,
    "k": 2,
    "cellSize": 1048576,
    "pieces": [
      { "/": { "bytes": "EiB...p1" } },
      { "/": { "bytes": "EiB...p2" } },
      { "/": { "bytes": "EiB...p3" } }
    ]
  }
}
```

The space does not hold S, so the upload service invokes `/blob/accept` on each of the three nodes with its slot's put receipt. Each node checks the digest it computed against the receipt, accepts the piece and returns a location commitment. The upload service stores the record and the node of each slot, and issues the receipt for the `/stripe/accept` task:

```jsonc
{
  "iss": "did:web:upload.example.com",
  "aud": "did:web:upload.example.com",
  "sub": "did:web:upload.example.com",
  "cmd": "/ucan/assert/receipt",
  "args": {
    "ran": { "/": "bafy..stripeAccept" },
    "out": {
      "ok": {
        "stripe": { "/": "bafy..S" },
        "site": [
          { "/": "bafy..location1" },
          { "/": "bafy..location2" },
          { "/": "bafy..location3" }
        ]
      }
    }
  },
  "iat": 1735689530
}
```

The receipt comes back in the response to the `/ucan/conclude` that delivered the third put. The client holds the same three digests, so it encodes the same record, checks that its S is the receipt's, and writes S into its catalog.

### 7. Reading a range

A read of 1,000 bytes from offset 2,500,000 in the stripe chunk is at row 2,500,000 ÷ 2,097,152 = 1, in data piece (2,500,000 mod 2,097,152) ÷ 1,048,576 = 0, the first data piece, at offset 1 × 1,048,576 + (2,500,000 mod 1,048,576) = 1,451,424. The reader fetches bytes 1,451,424 to 1,452,423 of p1 from `did:key:zNodeA`.

If that fetch fails, the reader needs k = 2 values for each byte position of the range. Data piece 2 has no bytes in the last row, so its share counts as zeros, and the reader fetches the same range from p3, the parity piece, and decodes the row from the two.

### 8. Removing the stripe

```jsonc
{ // "/": "bafy..stripeRemove"
  "iss": "did:key:zIngot",
  "aud": "did:web:upload.example.com",
  "sub": "did:key:zAliceSpace",
  "cmd": "/stripe/remove",
  "args": {
    "stripe": { "/": "bafy..S" }
  },
  "prf": [{ "/": "bafy..dlgAlice" }],
  "nonce": { "/": { "bytes": "cmVtb3Zl" } },
  "exp": 1735776000
}
```

The upload service removes the stripe from the space and invokes `/blob/release` on each of the three nodes, with this invocation as the cause and the stripe record in the metadata of each release. It keeps the record with each release until that release succeeds. The receipt's result is an empty map.

## Rollout

1. libforge: the stripe record and command types, the `/stripe/remove` and `/stripe/accept` causes in `/blob/release`, the coding package, stored bytes in `/s3/usage/report`, and the candidate path in routing policies.
1. The storage nodes: `/blob/release` with a `/stripe/remove` cause, and with the `/stripe/accept` of a stripe that failed.
1. The upload service: `/stripe/add`, `/stripe/accept`, `/stripe/remove`, stripe records and placement, the reference count, the incomplete stripe deadline, `/index/add` for an index stored as a piece, and failure domains in routing policies.
1. Hilt: `/stripe/add` beside `/blob/add` in the catalog write grants, `/stripe/remove` beside `/blob/remove` wherever it is granted, cleanup delegations included, failure domain paths in the admin API that sets a provider's policy, and stored bytes beside object counts.
1. Ingot: writing, reading and removing stripes, and stored bytes, behind the scheme setting, which is off by default.
1. Local and development stacks: enough storage nodes for a smaller scheme, such as RS 4+2, each given its own enclosure in the policy.
1. A region that codes: failure domain paths in its provider's policy, then the scheme setting in Ingot.

The storage nodes change in that one place. They must also accept digest-less allocations at every piece size, down to a single byte, and removals of pieces folded into aggregates must succeed on chain.

## Security considerations

The `/http/put` key of a stripe is derived from the `/stripe/add` task link, so anyone who holds the task link can issue a `/http/put` receipt with a different digest. As in the trailer hash RFC, such a receipt can only make that piece's `/blob/accept` fail with `BlobDigestMismatch`, which fails the `/stripe/accept` task and the write. It cannot make a node commit to data it does not hold.

The upload service stores a record only when the storage nodes have verified every digest in it. A client that writes a different S into its own catalog can only harm its own reads.

A reader checks the stripe record against S, and each fetched piece against its digest when it fetches the whole piece, or through the GCM tags of Ingot's encryption envelope when it fetches a range.

A storage node releases a piece of a stripe only when it has checked a `/stripe/remove` from the space and a record that ties the piece to the stripe removed. The upload service cannot release a piece on its own word, as it cannot release a blob.

One `/stripe/add` makes up to 256 allocations. The upload service sets no limit on a space's allocations, for blobs or for stripes. As with `/blob/add`, the invocation must be authorized and the space provisioned.

Failure domain paths are set by the policy's manager. A node cannot place itself in a different enclosure to attract pieces, which matters more once operators are untrusted.

Removing a stripe deletes Ingot's encryption parameters for it, so its bytes are unreadable from that point, whatever the nodes still hold.

## Relation to the staged plan

This RFC departs from the staged plan in four places.

- **The catalog changes.** The plan codes below the blob digest and leaves the catalog unchanged. A coded write has no blob digest, because no party except the client holds the stripe chunk's bytes, so the catalog names each stripe by S.
- **The stripe record and placement live in the upload service.** The plan keeps them in Ingot's Postgres. Repair has to work without Ingot, so the system of record is the service that places pieces. Ingot keeps its own copy of each record.
- **`/stripe/add` replaces the multi-blob add.** One `/stripe/add` returns n allocations in one exchange, which is what the [multi-blob add] saves, and it carries the grouping of pieces into a stripe that the plan wanted the multi-blob add to gain.
- **Multipart parts are coded one at a time.** The plan waits for a run of 64 to 256 MiB of parts and codes the run. Parts arrive out of order and can be replaced after upload, so a run can change after it is coded, and Complete would wait while the last run is coded. Coding each part needs no waiting.

The plan's other decisions are taken as it states them, or left to later stages: failure domains as an ordered path, systematic Reed-Solomon pinned per scheme, re-encoding when a bucket moves to a wider tier, and the durability target for each tier, which product sets before the tier is sold.

## Alternatives considered

### Accepting each piece as its put is concluded

Each piece could be accepted when its own put is concluded, as a blob is, with the stripe complete when the last accept succeeds. Pieces would then be accepted for stripes that never complete: copies put with different digests, a second write of a stripe the space holds, and stripes that reach their deadline. A node releases an accepted piece only when the space asks for a removal, and none of these has one. Accepting the stripe as a whole leaves nothing accepted in those cases, and gives the client one receipt for every outcome.

### Coding on `/blob/add`

A coded write could stay a blob, named by the digest D of the stripe chunk's bytes, with pieces attached. In a coded write only the client ever holds those bytes, so either the client reports D and nobody can check it, or D is derived from values the storage nodes report about each piece. Every way of deriving it changes the allocation, the storage node's hashing or the accept receipt. A stripe's identity, S, is checkable from what the storage nodes already verify.

### The contiguous layout

Each data piece could hold one contiguous run of the stripe chunk, with parity built up as data passes through, and the parity uploads sent alongside the last data piece. A range read would usually fetch from one piece, close to a blob read today. The cost is holding m pieces of parity in memory, 128 MiB per upload for a 256 MiB stripe chunk with RS 4+2, and uploading data to one node at a time. The contiguous layout is the fallback if measurement shows the interleaved layout's fan-out hurts reads.

### Over-allocation

The client could upload more than n pieces and keep the first n to land, as Storj does. A spare that replaces a failed data piece leaves the stripe written degraded, so every healthy read decodes until repair, and covering data slots means sending data pieces twice. Forge's operators are trusted and close together, so a failed write is retried instead. Over-allocation becomes worth it as the network opens to more operators.

### Aggregating small requests

Several small bodies could share one stripe to reach a minimum size. A request would be acknowledged before its aggregate is full, a catalog entry would name a range inside a stripe, and deleting one body would leave dead bytes until the whole stripe is rewritten. Copies cover small bodies without any of this.

### Records only in the upload service

Ingot could fetch each record from the upload service, through a `/stripe/get` command and a cache. It is a smaller design, but a read whose record is not cached would fail while the upload service is down, and a catalog rebuilt from its shipments would have to fetch every record again.

### Computed placement

Systems such as Ceph and MinIO compute a piece's location from a hash over the cluster map. In a network of independent operators, nodes come and go often enough that every change to the map would move data in bulk. Forge already records placement.

### Hedged reads

A reader could fetch parity up front, or when a data piece is slow, and use the first k pieces to arrive. It adds bytes to every read, and the first implementation fetches parity only when a data piece fails.

### Other codes

The [survey](./2026-12-erasure-coding/research/erasure-coding-survey.md) behind this RFC compared Reed-Solomon with locally repairable codes, regenerating codes, fountain codes and Walrus's Red Stuff. Each buys cheaper repair with something else: locally repairable codes give up surviving any m losses and have no maintained Go library, regenerating codes split each piece into hundreds or thousands of sub-chunks, fountain codes suit transmission, and Red Stuff costs 4.5 times the data because it assumes a third of nodes are dishonest. An error-correcting Reed-Solomon decoder, as Storj uses, spends two spare pieces on each wrong piece, where a digest per piece makes a wrong piece a missing one. Once stripes span data centers, a locally repairable code is worth evaluating, as a new scheme in the stripe record.

## Future work

- **Repair**, in its own RFC: how a lost or wrong piece is found, who rebuilds it, proactive checks of pieces, degraded reads reported as hints, balancing, and how Ingot learns that a piece has moved.
- **Releasing a piece from a node that could not be reached** before the removal of its stripe expired. The same applies to a removed blob.
- **Very small objects stored in the catalog**, in an inline extent holding the encrypted envelope.
- **BLAKE3 piece digests** with a Bao outboard, so a range read can check what it fetched.
- **Steering retries** away from a node one client cannot reach.
- **Re-encoding**, when a bucket moves to a tier that survives a site. It writes a new stripe, updates the catalog and removes the old stripe.
- **Several stripes in one `/stripe/add`**, if one call per stripe chunk proves costly.

## Measurements

- Read latency of the interleaved layout with 1 MiB cells against 4 MiB cells, compared with today's blob reads.
- Degraded read latency.
- Throughput on many small objects, which decides whether inline objects are worth building.
- The cost of compacting aggregates as pieces are removed.

[trailer hash RFC]: ./2026-09-trailer-hash.md
[routing policy]: ./2026-08-routing-policies.md
[routing protocol]: https://github.com/fil-forge/ucan-protocol-specs/blob/main/routing.md
[multi-blob add]: https://github.com/fil-one/RFC/pull/29
[`klauspost/reedsolomon`]: https://github.com/klauspost/reedsolomon
[`did:key`]: https://w3c-ccg.github.io/did-method-key/
