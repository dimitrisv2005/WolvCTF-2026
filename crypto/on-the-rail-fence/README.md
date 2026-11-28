# On the Rail Fence

**Category:** Crypto
**Flag:** `wctf{the-victors}`

## The challenge

The title says it all: a **rail fence** (zigzag transposition) cipher. You're given the scrambled ciphertext and need to reconstruct the plaintext.

## The solve

It's a **3-rail** rail fence cipher. Decoding with 3 rails and re-inserting spaces gives:

> *Hail! to the victors valiant, Hail! to the conqu'ring heroes, Hail! Hail! to Michigan, the leaders and best! …*

That's the University of Michigan fight song, **"The Victors"** (1898). The flag is the song's title:

```
wctf{the-victors}
```

## Notes

- Rail fence has a tiny keyspace — the number of rails. Just try 2, 3, 4, … until readable text falls out (CyberChef's "Rail Fence Cipher Decode", or a quick script).
- This one ties into the event's Michigan/marching-band theme: the first audio challenge's hints (`h41l_t0`, "band kid") were pointing at the same fight song.

```
wctf{the-victors}
```
