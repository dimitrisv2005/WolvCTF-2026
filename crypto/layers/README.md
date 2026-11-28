# Layers

**Category:** Crypto
**Flag:** `wctf{onions-have-layers}`

## The challenge

You're handed an opaque string and told, essentially, that it's been wrapped a few times. Onions have layers — peel them.

## The solve

The string decodes in three stacked layers:

1. **Base64** → a run of hex bytes:
   `62 61 76 62 61 66 2d 75 6e 69 72 2d 79 6e 6c 72 65 66`
2. **Hex → ASCII** → `bavbaf-unir-ylref`
3. **ROT13** → `onions-have-layers`

Each layer is a reversible, keyless encoding — Base64, then hex, then ROT13 — so you just unwrap them in order. The flag itself describes the trick.

```
wctf{onions-have-layers}
```

## Takeaway

When a blob is "obviously encoded but not encrypted," walk the usual ladder: recognizable charset/length → Base64; pairs of `[0-9a-f]` → hex; alphabetic-only with preserved punctuation → a Caesar/ROT variant. CyberChef's "Magic" or a three-line Python script peels all of it.
