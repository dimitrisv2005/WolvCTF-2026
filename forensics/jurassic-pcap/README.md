# Jurassic PCAP

**Category:** Forensics
**Flag:** `wctf{th1s_1s_the_fl@g_trust_m3_SJGYBG}`

## The challenge

A packet capture (`jurassic.pcap`) of someone browsing a dinosaur-themed website. The traffic serves a gallery of dinosaur JPEGs. Two of them matter here — [`stegosaurus.jpg`](stegosaurus.jpg) and [`archaeopteryx.jpg`](archaeopteryx.jpg).

## Recon

Carving the HTTP objects out of the pcap (Wireshark → *File → Export Objects → HTTP*, or `tshark`/`foremost`) recovers the site: an `index.html`, `style.css`, `robots.txt`, and a set of dinosaur photos. The images are the payload — this is a **steghide** chain, and the dinosaur names are the clues.

## Layer 1 — the stegosaurus (empty password)

The **stegosaurus** (the "stego" pun — too on-the-nose to ignore) carries a `steghide` payload with an **empty password**:

```bash
steghide extract -p '' -sf stegosaurus.jpg
```

Out drops `hint.txt`:

> *Close, the flag is flown high.*

## Layer 2 — the archaeopteryx (password: wolverine)

*"Flown high"* points at the **archaeopteryx** — the flying dinosaur (and the skeleton "hanging from the ceiling" in the gallery). It has a second steghide payload, and the password is `wolverine`, a nod to WolvCTF / Michigan:

```bash
steghide extract -p wolverine -sf archaeopteryx.jpg
```

That drops the flag:

```
wctf{th1s_1s_the_fl@g_trust_m3_SJGYBG}
```

## Takeaway

- Pull every file out of the pcap first; the challenge's real surface is the *recovered content*, not the packets.
- `steghide` is the default suspect for JPEGs with odd sizes. Always try the **empty password** first, then obvious theme words from the challenge (`wolverine`) — a wordlist like `rockyou` or the one bundled with John the Ripper mops up the rest.
- The dinosaur names were a directed hint chain: **stego**saurus → steghide, **archaeopteryx** ("flown high") → the next hop.

```
wctf{th1s_1s_the_fl@g_trust_m3_SJGYBG}
```
