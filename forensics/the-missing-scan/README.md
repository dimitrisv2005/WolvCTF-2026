# The Missing Scan

**Category:** Forensics
**Flag:** `wctf{d3l3t3d_scan_7f2a91}`

## The challenge

A 1.44 MB floppy-style disk image ([`card.img`](card.img)) from a camera/scanner card. A scan has been "cleared" from it — recover the missing one.

## First look

`file card.img` reports a FAT12 filesystem (a 1.44 MB image is the classic FAT12 floppy size). **"Cleared"** means *deleted* directory entries — and on FAT, deleting a file does **not** wipe its data. So the scan almost certainly still lives in the data area; I just have to find and carve it.

## How FAT deletion works

When a file is deleted on FAT12/16:

- the first character of its **directory entry** filename is overwritten with `0xE5` (the "deleted" marker), and
- its clusters are released in the FAT,

but **the file data itself is left untouched**.

The directory still held a ghost entry `?CAN0003.PNG` (originally `SCAN0003.PNG` — the `S` wiped to `0xE5`), pointing at **cluster 2**, size **1020 bytes**.

## The solve

Read the directory entry to get the starting cluster and size, then carve those bytes straight from the data area:

```bash
# inspect the filesystem and the deleted entry
fls -r -p -o 0 card.img          # or: mmls / fsstat / istat via Sleuth Kit

# carve 1020 bytes from cluster 2's data offset
dd if=card.img of=scan.png bs=1 skip=<cluster2_offset> count=1020
```

The carved bytes are a valid PNG — the `IEND` chunk lands at offset 1012 (+8 = 1020, matching the recorded size exactly), so nothing is truncated. Opening it shows a 700×118 scan labelled **CARD 03 / SCAN 003** containing the flag:

```
wctf{d3l3t3d_scan_7f2a91}
```

## Takeaway

"Deleted" ≠ "gone" on FAT. The directory entry keeps the starting cluster and exact size even after deletion, so you can carve the original bytes precisely instead of blind file-carving. Sleuth Kit (`fls` / `icat`) or even `photorec` recovers it in seconds; here the size field let us cut an exact, uncorrupted PNG.

```
wctf{d3l3t3d_scan_7f2a91}
```
