# Split Directory

**Category:** Web
**Flag:** `wctf{the_directory_was_only_one_view}`

## The challenge

A "document exporter" accepts a ZIP upload, records a receipt when the archive is approved, then streams back a document. The public catalog holds `public/welcome` and `public/rules`; the flag lives in the protected document `sealed/report`. See [`handout.md`](handout.md) for the full upload spec; a ready-made exploit archive is in [`exploit.zip`](exploit.zip).

The handout pins the upload format down hard: a `ZIP_STORED` (uncompressed) archive with exactly two entries in order — `archive.note` then `manifest.txt` — no comments, extra fields, data descriptors, or prepended/trailing bytes, one central directory covering both local records, at most 8192 bytes total and 128 bytes per entry.

The manifest's first line must read `EXPORT public/<name>`, where `<name>` is 1–16 chars of `[a-z0-9-]`. Everything after the newline is an opaque receipt note. The goal: make the exporter return `sealed/report`, even though that grammar only lets you name things under `public/` (no slash, no `..` — path traversal is dead on arrival).

## Recon: three endpoints, one gate

The workflow is three calls:

- `POST /api/upload` with `Content-Type: application/zip` and the raw ZIP as the body → returns an upload id.
- `POST /api/approve/<id>` → approved.
- `GET /api/export/<id>` → the document's bytes.

Export returns document contents directly — a normal welcome archive came back as `Welcome to the archive.` — so exporting `sealed/report` should just hand over the flag.

Probing with deliberately malformed archives located the gate exactly:

- **Upload** runs only a structural compact check. It cheerfully accepts an archive whose manifest literally says `EXPORT sealed/report` (201); it never reads the manifest text, and it tolerates a local header whose name disagrees with its central-directory entry.
- **Approve** is where `EXPORT public/<name>` is enforced (a direct `sealed/report` yields `422 approval rejected`) and where the receipt — the manifest's uncompressed length and CRC32 — is bound.
- **Export** checks that receipt, then streams whatever document *its own* read of the manifest names.

Approve and export both read `manifest.txt`, but only approve validates it. Make the two reads disagree — approve sees a `public/` manifest, export sees `sealed/report` — and the flag drops out, as long as the receipt still matches.

## The bug: a ZIP has two name tables

A ZIP stores every entry's name twice. Each file's data is preceded by a **local file header** (name, size, CRC32), and at the very end of the archive a **central directory** lists every entry again (name, size, CRC32, and the byte offset of its local header). The central directory is literally "the directory" — the authoritative index that `unzip` tools read first. The two copies are *supposed* to agree, but nothing in the format makes them.

Two styles of parser therefore disagree about which physical record is `manifest.txt`:

- A **central-directory parser** (Python's `zipfile`, and most libraries) reads the directory at the end and, for `manifest.txt`, seeks to the offset that entry lists.
- A **streaming parser** walks the local headers front-to-back, taking each entry's name from the local header as it passes.

The server's behaviour matched this split exactly: **approve** reads through the central directory; **export** streams the report, reading local headers in order. That is the "split" in Split Directory.

## A dead end: overlapping records

The first instinct is the classic overlap: point `manifest.txt`'s central-directory offset into the middle of `archive.note`'s data, where a second local header holding `EXPORT sealed/report` has been planted.

Upload rejected it: `422 compact ZIP required`. The compact check canonicalizes layout — it pins each central-directory offset to the real, contiguous local-record positions and rejects gaps and overlaps. So the offset trick is out.

## The exploit: swap the names, not the bytes

The compact check fixes *where* the records live, but (as the probes showed) it never checks that a local header's name matches its central-directory entry. That is the whole lever. Build two 48-byte records and cross the two name tables:

| Record (offset) | Local-header name | Central-dir name | Contents |
|---|---|---|---|
| A @ 0 | `manifest.txt` | `archive.note` | `EXPORT sealed/report\n…` |
| B @ 1 | `archive.note` | `manifest.txt` | `EXPORT public/welcome\n…` |

- **Approve** (central directory) resolves `manifest.txt` → record B → `EXPORT public/welcome`. Validation passes, and it binds B's length + CRC32 as the receipt.
- **Export** (streaming local headers) resolves `manifest.txt` → record A → `EXPORT sealed/report`, and serves it.

The last obstacle is the receipt: approve binds the length and CRC32 of the record it calls the manifest (B), and export checks them against the record *it* calls the manifest (A). So A and B must share an identical length and an identical CRC32. I padded both manifests to 48 bytes, then appended a 4-byte tail to the sealed one chosen to force its CRC32 to equal the public one's — **CRC32 is affine over GF(2)**, so solving a 32×32 linear system yields the exact four bytes. Every length and CRC field in the archive is then identical, so the receipt matches no matter which header the server reads it from. The finished archive is 318 bytes with 48-byte entries — inside every handout limit.

## Result

Either parser could be approve and either could be export, so I built both orientations and fired them. The one where the central directory sees `public/` (approve) and the local headers see `sealed/report` (export) won:

```
upload  → 201
approve → 200 approved
export  → 200 wctf{the_directory_was_only_one_view}
```

The mirror-image archive failed at approve (422), which confirms the assignment: **approve = central-directory parser, export = streaming local-header parser** — exactly what the "streams a report" wording hinted, and what the flag text (*the directory was only one view*) spells out.

## Fix and takeaway

The root cause is parsing the same bytes twice with parsers that resolve names differently, then trusting a receipt to bind the two reads together — while the receipt covers only length and CRC32, which a forge makes identical.

Canonicalize once and parse once: decode the archive a single time into a normalized object, reject any entry whose local header name/size/CRC32 disagrees with its central-directory record, and have approve and export both operate on that one decoded object. Whenever two components parse the same attacker-controlled container independently, assume they can be driven to disagree. Structural "compact" validation is not canonicalization.

```
wctf{the_directory_was_only_one_view}
```
