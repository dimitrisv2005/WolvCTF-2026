# Maize Poster

**Category:** Crypto
**Flag:** `wctf{r0t13_1n_th3_blu3}`

## The challenge

A two-colour "maize" poster ([`poster.png`](poster.png)). It looks like flat Michigan-colours artwork — but something is hidden in the pixels.

## Investigation

The poster uses only two colours:

- maize `(255, 203, 5)`
- blue `(0, 39, 76)`

…**except** for **103 blue pixels that are off by one**: `(0, 39, 77)` instead of `(0, 39, 76)`. One step in the blue channel — invisible to the eye.

## The solve

1. **The off-by-one pixels.** 103 pixels are `(0, 39, 77)` instead of `(0, 39, 76)`. The only thing that differs is the **least-significant bit of the blue channel**.
2. **Where they are.** All of them sit in the first **184 pixels of the top row**, inside the dark border. Classic LSB steganography: blue value `76` is even → bit `0`, `77` is odd → bit `1`.
3. **Bits to text.** Reading the blue LSB across those 184 pixels gives 184 bits = 23 bytes, which spell `jpgs{e0g13_1a_gu3_oyh3}`.
4. **ROT13.** Shifting each letter by 13 gives `wctf{r0t13_1n_th3_blu3}` — the flag literally names the trick: ROT13 in the blue channel.

A minimal extractor:

```python
from PIL import Image
import codecs
px = Image.open("poster.png").convert("RGB").load()
bits = [px[x, 0][2] & 1 for x in range(184)]   # blue LSB, top row
by = bytes(int("".join(map(str, bits[i:i+8])), 2) for i in range(0, 184, 8))
print(codecs.encode(by.decode(), "rot13"))      # -> wctf{r0t13_1n_th3_blu3}
```

```
wctf{r0t13_1n_th3_blu3}
```

## Takeaway

When an image is supposedly "only two colours," count the distinct colours. A palette that is *almost* 2 but has a cluster of off-by-one neighbours is LSB stego hiding in a single channel. The remaining ROT13 is just the final wrapper.
