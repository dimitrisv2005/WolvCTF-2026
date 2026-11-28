# The Broken Time Capsule

**Category:** Reverse Engineering (bytecode VM)
**Flag:** `wctf{the_clock_keeps_its_secrets_dce922ea}`

Files: the restoration tool `time_capsule` and the backup [`backup.tc`](backup.tc).

## The flag

```
wctf{the_clock_keeps_its_secrets_dce922ea}
```

Recovered by driving the `time_capsule` restoration tool with the correct four-byte "slot" sequence: **`53 167 18 233`**.

## The challenge

We were handed a damaged "time-capsule" backup (`backup.tc`) and a command-line restoration tool (`time_capsule`). Running the tool on the backup just reports `Backup index is damaged; try a different copy.` — but the hint said it "may be waiting for the right sequence."

The binary is a stripped, statically-linked 64-bit ELF. Its real usage, hidden until arguments are supplied, is:

```
./time_capsule <slot-1> <slot-2> <slot-3> <slot-4> <backup>
```

The four "slots" are the sequence the puzzle refers to — four decimal bytes that unlock the backup. Everything hinges on finding them.

## Reversing the binary

Disassembling `main` showed it isn't really a restoration tool at all — it's a small **register-based bytecode virtual machine**, and `backup.tc` is its program. `main` parses the four slot arguments with `strtol` (each must be 0–255), then calls a processing function that loads the backup, validates it, and runs the embedded bytecode.

The backup file follows a **TCAP** container format:

- **Bytes 0–9** — header: magic `TCAP`, version 2, a count of 165 instructions, `P = 10`, a sentinel `0xC3`, and a little-endian data length `D = 42`.
- **Bytes 10–1164** — bytecode: 165 instructions, 7 bytes each (opcode, reg A, reg B, 32-bit immediate).
- **Bytes 1165–1184** — a 20-byte mini-program (2 × P) driving the final decrypt step.
- **Bytes 1185–1226** — 42 bytes of ciphertext (the encrypted message).

The VM has 8 registers. It runs the 165 instructions, must pass **two gate checks**, and only then does a final opcode decrypt and print the message. Wrong slots → a check fails → the "damaged" message.

## The VM instruction set

Each 7-byte instruction is `opcode, A, B, imm32`. Decoding the jump table at `0x408048` recovered the full opcode set:

| Opcode | Meaning |
|---|---|
| `0x10` | `rA = imm32` (set) |
| `0x11` | `rA = slot[B]` (load key byte, B ≤ 3) |
| `0x12` | `rA = rB` (move) |
| `0x20`–`0x23` | `rA += rB`, `rA ^= rB`, `rA *= rB`, `rA -= rB` |
| `0x24` / `0x25` | `rA = rol(rA, imm)` / `rA >>= imm` |
| `0x26`–`0x29` | `rA += imm`, `rA ^= imm`, `rA *= imm`, `rA &= imm` |
| `0x30` / `0x31` / `0x32` | JZ / JNZ / JMP (pc-relative) |
| `0x40` | assert `rA == imm32` (increments a pass counter) |
| `0xFE` | finalize: require counter == 2, decrypt + print |

Execution is step-limited (676 steps) so jumps can't loop forever.

## The two gate checks

The 165 instructions compute two independent avalanche hashes of the four slot bytes — the same mixing style as SplitMix/xxHash (add a constant, xor, rotate, multiply by an odd constant, shift-xor, plus a parity-dependent branch per slot):

- Instructions 0–60 build `r0 = H0(slots)`, checked at instruction 122: `r0 == 0x2EC29234`.
- Instructions 61–121 build `r4 = H4(slots)`, checked at instruction 123: `r4 == 0x04DE2A9C`.

Both hashes consume all four slots in sequence, and the finalize opcode only fires once both checks pass. Four unknown bytes make a 32-bit input space; two independent 32-bit equality checks over that space over-determine it, so the solution is almost certainly unique.

## Brute-forcing the key

Rather than solve the hashes algebraically, I transcribed both `H0` and `H4` directly from the decoded opcodes into C and brute-forced the full 2³² space. Because each hash chains slot-by-slot, the loops are nested so each inner iteration only redoes the last stage:

```c
for (s0=0; s0<256; s0++) {        // stage-0 of both hashes
 for (s1=0; s1<256; s1++) {       // stage-1
  for (s2=0; s2<256; s2++) {      // stage-2
   for (s3=0; s3<256; s3++) {     // stage-3 + check
     if (H0_3(a2,s3) != 0x2EC29234) continue;
     if (H4_3(b2,s3) != 0x04DE2A9C) continue;
     printf("FOUND: %u %u %u %u\n", s0,s1,s2,s3);
   }}}}
```

Compiled with `-O2`, it searched all 4.3 billion combinations and returned a single hit in about 4 seconds:

```
FOUND slots: 53 167 18 233
```

## Recovery

Feeding the recovered sequence to the original tool passes both gate checks, triggers the finalize opcode, and decrypts the 42-byte message:

```
$ ./time_capsule 53 167 18 233 backup.tc
wctf{the_clock_keeps_its_secrets_dce922ea}
```

The "damaged backup" was never damaged — it was a locked VM program waiting for the one four-byte key that satisfies both of its internal hash checks.

## Takeaway

When a "restoration tool" refuses with a vague error, check whether it's actually a **VM interpreting the data file as bytecode**. Recover the opcode table from the dispatch/jump table, find the `assert`-style equality checks that gate the output, and either invert or (when the key space is only 2³²) brute-force the chained hashes directly from the transcribed logic.

```
wctf{the_clock_keeps_its_secrets_dce922ea}
```
