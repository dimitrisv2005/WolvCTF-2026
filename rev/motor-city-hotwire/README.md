# Motor City Hotwire — UDS SecurityAccess

**Category:** Reverse Engineering (embedded / automotive)
**Flag:** `wctf{5M0OTH_0P3R4TORRRRR_6ef709d1ac21}`

Firmware: [`firmware.bin`](firmware.bin).

## Overview

The challenge binary is a stripped **ARM Thumb** ELF implementing an automotive **UDS SecurityAccess** handler (service `0x27`). The secret flag is released only after a correct seed/key exchange.

The working inputs, as UDS requests:

- `27 01` (requestSeed) → module returns `67 01 1A 2B 3C 4D 5E 6F 77 88`
- `27 02 1B 86 9B C5 8E 96 B9 0B` (sendKey) → module returns `67 02` followed by the flag

## The firmware

A ~7 KB statically-linked ARM Thumb ELF, stripped but with `.persistent`/`.noinit` sections typical of an STM32-style control module. There is no live interface: the "CAN receive" function at `0x8724` is a stub returning 0, and `0x8728` just appends response strings to a buffer. So it is driven by **emulation (Unicorn)**, injecting requests and reading the response buffer.

The dispatcher only handles service `0x27` with two subfunctions:

- `01` **requestSeed** → returns a fixed 8-byte seed `1A 2B 3C 4D 5E 6F 77 88` (hardcoded constants), prefixed with the positive response `67 01`.
- `02` **sendKey** → requires a prior seed request, then emits `67 02` plus a 38-byte payload. Any wrong input still returns `67 02` + garbage (there is **no key comparison**), so the flag is simply what the correct key *decrypts* to.

A negative response `7F 27 35` (NRC `0x35`, invalidKey) is returned only for a malformed request — wrong service, bad subfunction, short key, or sendKey before requestSeed.

## How the unlock works

The 8-byte key you submit drives a keystream that XORs a fixed 38-byte blob in `.rodata`. All inputs are deterministic (the key-schedule PRNG is seeded by fixed constants `C0DE1234` / `A5A5F00D` / `4F6CDD1D` / `08421085`), so the only variable is the key. The pipeline:

1. **`mix(key)`** — a 16-round invertible keyed fold over PRNG-generated tables. Each round applies `F(x, i) = (ROL(sbox_word(w[i]·x), rot[i]) + add[i]) ^ xor[i]`, where `sbox_word` substitutes each byte of a 32-bit word. The two round forms (selected by a fixed flag array) are:

   ```
   flag=1: new_H = L·w          ; new_L = H ^ F(L·w, i)
   flag=0: new_H = (L·w) ^ F(H,i); new_L = H
   ```

2. The hash input is `(mix(key) ^ seed) ‖ key ‖ counter`, run through a custom **SHA-256-CTR** (standard IVs, custom finalization) to produce the keystream.

3. `output = blob ⊕ keystream`. For the designer's key this is the flag; for any other key it is garbage.

Because all 8 key bytes avalanche the output and the space is 2⁶⁴, brute force is infeasible — the key must be **derived**.

## Finding the key

The telling detail is that the hash input begins with `mix(key) ^ seed`. The clean, intended design is the key that makes that term **zero** — i.e. `mix(K*) = seed`. That gives a well-defined target to solve for, instead of a guess.

`mix` is fully invertible: every primitive is reversible — the multipliers `w[i]` are all odd (so invertible mod 2³²), the sbox is a permutation, and rotate/add/xor all reverse. So I inverted the 16-round fold round-by-round:

```
flag=1: t = new_H ; H = new_L ^ F(t, i) ; L = t · w⁻¹
flag=0: H = new_L ; t = new_H ^ F(H, i) ; L = t · w⁻¹
```

Running the fold backward from `(seed_hi, seed_lo)` recovers the initial state, which maps to the submitted key bytes:

- **Key = `1B 86 9B C5 8E 96 B9 0B`**

The method was verified by reimplementing `mix` and `F` in Python and checking them round-by-round against the firmware under emulation before inverting.

## Final exchange

| Step | Request | Response |
|---|---|---|
| 1 | `27 01` | `67 01 1A 2B 3C 4D 5E 6F 77 88` |
| 2 | `27 02 1B 86 9B C5 8E 96 B9 0B` | `67 02` + flag |

The module's full response to the correct exchange:

```
67 02
wctf{5M0OTH_0P3R4TORRRRR_6ef709d1ac21}
```

## Takeaway

When a keyed transform has **no equality check** and simply decrypts a blob, the "key" is whatever makes the decryption clean. Spot the invertible structure (odd multipliers, permutation sboxes, reversible rotate/add/xor), identify the designer's natural choice (`mix(K*) = seed`, zeroing the first hash term), and invert the schedule instead of brute-forcing 2⁶⁴.

```
wctf{5M0OTH_0P3R4TORRRRR_6ef709d1ac21}
```
