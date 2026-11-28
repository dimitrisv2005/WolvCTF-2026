# Motor City Search

**Category:** Forensics (automotive / CAN bus)
**Flag:** `wctf{Y0U_C4N_D0_1T_9d4427e73ff7}`

## The challenge

A capture of a car's internal network ([`capture.log`](capture.log)). Each line is one CAN message in `candump` format:

```
(1730000000.263000) can0 7E0#10123695C46E7DB3
                ^timestamp     ^ID  ^8 data bytes
```

A car's internal network is a **CAN bus** — little controllers (ECUs) chatting over a shared two-wire bus. Most of the IDs (`0C9`, `1A0`, `18FEF100` …) are normal background engine chatter — noise. The flashing happens on two IDs: **`7E0`** is the programming tool talking *to* the ECU, and **`7E8`** is the ECU answering. Step one is to throw everything else away and keep `7E0`.

## How firmware gets flashed (UDS + ISO-TP)

CAN frames only hold 8 bytes, but firmware is kilobytes. Two protocols stack on top to deal with that:

- **ISO-TP** glues small frames into bigger messages. A message starts with a "First Frame" (`1x…`) that says how long it'll be, followed by "Consecutive Frames" (`2x…`) carrying the rest. Reassemble those into whole messages.
- **UDS** is the diagnostic language on top. The flashing ritual is always: `0x34` *RequestDownload* ("I'm about to send N bytes at address 0x400000"), then hundreds of `0x36` *TransferData* chunks (16 bytes of firmware each, with a counter byte), then `0x37` *TransferExit* ("done").

So the firmware is just all the `0x36` chunk payloads stitched together in order.

## The "out of order" trick

The log had been chopped into ~64-line chunks and **shuffled**. The saving grace: every frame kept its **original timestamp**. So instead of trusting line order, sort by timestamp, which puts the real sequence back together. The `0x36` chunk counter wraps around at 256 (there were ~500 chunks), so the timestamp is the only thing that can tell an early chunk from a late one unambiguously.

## Two traps

1. There was an **aborted first attempt** — a `RequestDownload`, ~30 chunks, then it gave up and started over. Those early chunks had to be dropped (everything before the *second* `RequestDownload` at t≈0.263).
2. An easy filtering bug: comparing full Unix timestamps (`1730000000.26…`) against `0.26` is *always* true, so it filters nothing. Use the real cutoff.

## The nested payload (the fun part)

Reassembled correctly, the firmware wasn't readable — it was **zlib-compressed** (the `78 da` header giveaway). Decompress it and you get a fake bootloader image:

```
WOLVSEC IMMO BOOTLOADER v3 :: image continues past this header…
```

Buried inside *that* was a **ZIP file** holding `immo_key.bin`, itself deflate-compressed. Inflate that last layer and out drops the token:

```
wctf{Y0U_C4N_D0_1T_9d4427e73ff7}
```

## Takeaway

For CAN/UDS forensics: filter to the flashing pair of IDs, reassemble ISO-TP, concatenate the `0x36` TransferData payloads **in timestamp order**, and then treat the result as an onion — `78 da` → zlib, `PK\x03\x04` → zip. The flag (`Y0U_C4N_D0_1T`) is a pun on the CAN bus.

```
wctf{Y0U_C4N_D0_1T_9d4427e73ff7}
```
