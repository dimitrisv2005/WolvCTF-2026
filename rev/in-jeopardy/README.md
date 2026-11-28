# In Jeopardy!

**Category:** Reverse Engineering
**Flag:** `wctf{Ch411Eng35-f0R_tW0-HUNDR3D}`

## The challenge

A statically-linked ELF binary presented as a "Jeopardy" game. Run it, it asks a question, and it wants your answer.

> Inspecting an untrusted executable with standard tools (`strings`, a disassembler, running it in a disposable sandbox) is ordinary CTF reverse-engineering — which is what this is.

## The solve

The program is a C++ "Jeopardy" game. In Jeopardy you phrase your response **as a question**, and this one literally checks your input against the string `"What is " + key()`. The `key()` function builds its secret by appending one byte at a time — and those bytes spell out `the flag?!`.

So the password is:

```
What is the flag?!
```

Entering it reveals the flag:

```
wctf{Ch411Eng35-f0R_tW0-HUNDR3D}
```

## Notes

The "dig" hint pointed at the binary's internals — it's **not stripped** and ships with debug symbols, so disassembling `main` and `key()` shows the whole check in the clear. Load it in Ghidra/IDA (or even `strings` + a glance at `main`), read how `key()` assembles its bytes, prepend the Jeopardy-style `"What is "`, and you're done. Nice easy rev.

```
wctf{Ch411Eng35-f0R_tW0-HUNDR3D}
```
