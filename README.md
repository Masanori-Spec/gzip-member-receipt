# GzipMemberReceipt v1.0

[配布ZIPをダウンロード](./GzipMemberReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Free offline CLI for reviewing gzip concatenated-member changes when the entire inflated byte sequence is unchanged. Restore selected old member wires exactly, keep disjoint candidate members byte-for-byte, explicitly reframe only remaining fragments of intersected candidate members, and reverse to the exact candidate file.

## Why

Some batch exports concatenate separately gzipped records or chunks. Recompression into one gzip member can preserve all logical bytes while losing batch boundaries, per-member names, metadata, and exact wire bytes. Counting decoded records or verifying the aggregate checksum cannot establish member identity.

RFC 1952 defines successive gzip members, each with its own header, deflate stream, CRC32 and ISIZE. GNU gzip's documentation explains that gzip --list reports uncompressed size and CRC of the last member of a concatenated file, whereas decompression consumes all members. The zlib inflate API returns end-of-stream at the first gzip member unless the caller resets and processes the residual input. Our GNU gzip 1.13 and Python/zlib probes confirm these distinctions; across 649 native validations per runtime, 491 multi-member payload sizes differed from the last-member list size, and 491 differed from one wrapped inflate's first-member size. GNU gzip also accepted trailing zero padding in a synthetic negative probe; this strict profile refuses bytes not constituting complete members.

GzipMemberReceipt adds the member wire/payload coordinates and digests, strict per-member header and trailer validation, selected old exact wire restoration on equal aggregate payload, explicit fragment consent, all unrelated candidate member wires preserved, and reversible escrow. It is not a decompression utility replacement or a guarantee that custom member metadata has no external meaning.

Primary sources:
- RFC 1952, sections 2.2–2.3 and compliance: https://www.rfc-editor.org/rfc/rfc1952
- RFC 1951 stored DEFLATE block format: https://www.rfc-editor.org/rfc/rfc1951
- GNU gzip manual, Advanced usage (concatenation and --list): https://www.gnu.org/software/gzip/manual/gzip.html
- zlib manual (inflate gzip member boundaries): https://www.zlib.net/manual.html

## Run

Python 3.12+ standard library only; zlib module required. No network or external CLI necessary for the main tool.

    python gzipmember.py scan examples/overlap_allowed/old.gz
    python gzipmember.py compare examples/overlap_allowed/old.gz examples/overlap_allowed/candidate.gz
    python gzipmember.py plan examples/overlap_allowed/old.gz examples/overlap_allowed/candidate.gz examples/overlap_allowed/contract.json
    python gzipmember.py apply examples/overlap_allowed/old.gz examples/overlap_allowed/candidate.gz examples/overlap_allowed/contract.json reviewed
    python gzipmember.py undo examples/overlap_allowed/old.gz reviewed/restored.gz reviewed/receipt.json original-candidate.gz
    cmp original-candidate.gz examples/overlap_allowed/candidate.gz

Native gzip validation on the new output:

    gzip -t reviewed/restored.gz
    gzip -dc reviewed/restored.gz > decoded.bin
    cmp decoded.bin examples/overlap_allowed/candidate-payload.bin

Scan validates the header, raw DEFLATE stream boundaries, optional header CRC and each trailer. It reports 1-based member number, zero-based half-open compressed wire and logical payload byte ranges, wire/payload hashes, CRC, flags, MTIME, XFL, OS, extra field IDs/length/hash, name/comment length/hash and header hash. It does not decode names or extract files. Compare reads both valid streams and reports whether all inflated bytes are exactly equal and both member boundary lists. It never emits a corrected stream.

Contract JSON:

    {
      "format": "gzipmember.contract",
      "version": 1,
      "old_sha256": "<old compressed file digest>",
      "candidate_sha256": "<candidate compressed file digest>",
      "select": [{"member": 2, "wire_sha256": "<old member 2 wire digest>"}],
      "allow_reframe": true
    }

Select identifies old member indices and exact wire hashes from the inventory. Both source file hashes bind the full version, not a guessed duplicate payload. Empty selection explicitly means no requested restorations, not permission to alter unrelated members. An input with different complete inflated bytes, any empty member, or any BGZF BC field marker is held rather than interpreted. This is a conservative nonempty generic-member boundary profile, not an inability of gzip to represent empty members. Compare still reports valid inputs including empty members and BGZF markers.

For each selected old payload interval, copy that old compressed member's entire original wire (header, deflate stream and trailer). All candidate members with no overlap remain byte-identical. A fully consumed candidate member is replaced by selected old member wire(s). If a candidate member partly overlaps and has uncovered bytes, default allow_reframe=false causes a hold. When explicitly true, each uncovered contiguous fragment of that affected candidate member becomes a fresh generic gzip member: zero MTIME, no optional header fields, OS 255, deterministic uncompressed stored DEFLATE blocks of at most 65,535 bytes, correct CRC32 and ISIZE. This intentionally avoids compression-version-dependent output. It can significantly increase wire size and removes affected fragment metadata; report contains each affected member, intervals and output size delta. It never re-encodes other whole candidate members.

Example: old boundaries at 0,9,18,27, candidate one interval 0–27 and selected old middle 9–18. With explicit consent the result is stored fragment 0–9, exact old wire 9–18, stored fragment 18–27. Without consent it holds. If both selections and candidate boundaries align, no fragments need recompression. Adjacent selected old members remain distinct. If selected wire already equals candidate wire at the same interval, reuse mapping preserves exactly the same original bytes.

Plan exits 0 when ready or 2 on hold (JSON on stdout). Apply writes only a new directory when ready: restored.gz, plan.json, receipt.json. Invalid controls, malformed gzip, or I/O error refuse with status 2 and short stderr. No existing paths overwritten. Abrupt termination during writes may leave partial new files.

Receipt reverses exactly to candidate using retained output members plus canonical base64 escrow of candidate member wires consumed or split. It includes the full contract and output/member maps, source/output/report SHA. Undo requires old gzip file, verifies output member CRC and digests, reconstructs candidate byte for byte, reruns the same restoration and checks exact output and receipt before writing a new file. SHA-256/CRC are integrity consistency checks, not sender authentication or digital signatures. Receipt contains original compressed bytes and may include private header material; handle like source. Included tests and examples use only fictional strings/bytes and have no personal information or secrets.

## Scope

Generic RFC 1952 complete gzip members only: raw DEFLATE method 8, valid flags, bounded FEXTRA subfield lengths/IDs, bounded FNAME/FCOMMENT terminators, optional FHCRC, trailer CRC32/ISIZE, no bytes between/before/after members. Trailing zero padding and junk refused. Input/output wire <=24 MiB, aggregate decoded payload <=16 MiB, max 128 members, header <=128 KiB, name/comment <=8,192 bytes, controls <=40 MiB. No streaming beyond bounds, corruption salvage, BGZF or external index preservation (BC marker held), arbitrary metadata editing, other formats, cross-aggregate content migration, semantic role guessing, or interpreting vendor-defined extra fields. Explicit reframing loses optional metadata of replaced fragments and writes uncompressed stored blocks; it is not a better compression method. Other consumers' chunk semantics or random-access indexes are not certified. A gzip wire may contain arbitrary data; use approved local input only, never run decoded contents. No real business logs were used.

## Verification

    python -B tests/oracle.py
    python -B tests/guards.py
    python -B tests/fixtures.py

Move examples aside before regenerating; fixture generation refuses reused case directories. Verification uses installed GNU gzip 1.13, independent known member construction, byte-owner interval oracle, separate wrapped zlib decoding and Python gzip decoding. GNU gzip -t/-dc/-lv validate each input/output; native gzip verbose list can report that extra fields were ignored (success with informational notice). Each Python 3.12.16/zlib 1.4 and 3.13.5/zlib 1.3.1: 225 contracts, 199 ready/26 held; 1,812 input members, 2,642 wrapper member checks, 649 actual gzip test/decode/list calls each, 327 exact selected old wires, 431 retained candidate wires, 98 stored fragments covering 207,536 payload bytes, 199 exact candidate reconstructions. Also 114 public CLI tests, CRC/field/limit/digest/receipt refusals and 18 fictional examples. Native GNU gzip generated compression bytes, stored fragments are deterministic independent of zlib compression versions. No production corpus, BGZF reader, other OS/consumer or performance benchmark verified.

MIT License. No affiliation with GNU or zlib.
