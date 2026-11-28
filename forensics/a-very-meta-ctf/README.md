# A Very Meta CTF

**Category:** Forensics
**Flag:** `wctf{th1s_1s_4_fl4g_IE0j32e}`

## The challenge

> Ten pictures were found on a pirate's computer. Can you recover the message hidden in them?

Ten PNGs named `one.png` … `ten.png`, each showing a single digit. "Meta" is the tell.

## Where the message was hidden

Each PNG carries an `eXIf` chunk. Inside it, the EXIF **`UserComment`** tag (`0x9286`) holds a short hex string. Decoding each file's `UserComment` from hex to ASCII gives a 2-char fragment of the flag:

| file | digit on picture | UserComment (hex) | decoded |
|---|---|---|---|
| eight | 1 | `7763` | `wc` |
| five | 3 | `7466` | `tf` |
| four | 10 | `7b74` | `{t` |
| nine | 8 | `6831` | `h1` |
| one | 9 | `735f` | `s_` |
| seven | 5 | `3173` | `1s` |
| six | 7 | `5f34` | `_4` |
| ten | 2 | `5f66` | `_f` |
| three | 6 | `6c34` | `l4` |
| two | 4 | `675f4945306a3332657d` | `g_IE0j32e}` |

Extract them all with exiftool:

```bash
exiftool -UserComment -s3 -b *.png
```

## Putting the pieces in order (the meta part)

Neither the **file names** nor the **digits drawn on the pictures** give the right order. Sorting by the drawn digit produces garbage (`wc_ftfg_IE0j32e}…`). The order only works one way: the message has to start with `wc` + `tf` to make `wctf{`, and end with the piece carrying the closing `}` (`g_IE0j32e}`). The middle pieces then read as English exactly one way: `th1s_1s_4_fl4g`.

So you reassemble by **content**, not by any label the puzzle hands you — that's the "meta" twist. Concatenated:

```
wc · tf · {t · h1 · s_ · 1s · _4 · _f · l4 · g_IE0j32e}
= wctf{th1s_1s_4_fl4g_IE0j32e}
```

```
wctf{th1s_1s_4_fl4g_IE0j32e}
```

## Takeaway

Always dump metadata (`exiftool`) on image forensics challenges before anything heavier — `UserComment`, `ImageDescription`, and other EXIF text fields are a favourite hiding spot. When ordering is ambiguous, let the known flag format (`wctf{` … `}`) and plain readability drive the reassembly.
