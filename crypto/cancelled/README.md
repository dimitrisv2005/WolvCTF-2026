# Cancelled

**Category:** Crypto / Audio
**Flag:** `wctf{h41l_t0_w0lvs3c_1w9pyrhf2uEirv}`

## The challenge

Two WAV files, `wav1.wav` and `wav2.wav`, same length and sample rate (44.1 kHz, mono, ~2m11s each). On their own, each one just sounds like the same noisy cover track. The title — **"Cancelled"** — is the hint.

Spectrograms of the two tracks look almost identical:

| wav1 | wav2 |
|---|---|
| ![wav1 spectrogram](wav1-spectrogram.png) | ![wav2 spectrogram](wav2-spectrogram.png) |

## The idea: destructive interference

"Cancelled" points straight at **phase cancellation**. The two recordings share a common cover signal (the loud music that fills both spectrograms), but one of them has a second, quiet signal mixed in. If you align the two tracks and **subtract** one from the other (equivalently, invert one and sum), the shared cover music cancels out and only the *difference* — the hidden signal — survives.

Because the files are already sample-aligned and equal length, the subtraction is trivial:

```python
import wave, numpy as np

def read(p):
    w = wave.open(p, "rb")
    return np.frombuffer(w.readframes(w.getnframes()), dtype=np.int16).astype(np.float64)

a = read("wav1.wav")
b = read("wav2.wav")
diff = a - b                      # shared music cancels, hidden signal remains

diff = diff / (np.abs(diff).max() + 1) * 32767
out = wave.open("diff.wav", "wb")
out.setnchannels(1); out.setsampwidth(2); out.setframerate(44100)
out.writeframes(diff.astype(np.int16).tobytes())
out.close()
```

Confirming the two tracks really do differ (so there *is* something to recover): the mean absolute difference is large and ~99% of samples are non-zero — the cover is shared, but a distinct second signal is layered on top.

## The solve

Playing back `diff.wav`, the cancelled-out track reveals a voice reading the flag (a riff on Michigan's "Hail to the Victors" — *hail to WolvSec*):

```
wctf{h41l_t0_w0lvs3c_1w9pyrhf2uEirv}
```

## Takeaway

When you get **two near-identical audio files** and a title like "Cancelled," "Difference," "Phase," or "Stereo," think interference: subtract the channels/files to strip the shared component and expose whatever was hidden underneath. Audacity ("Invert" one track + "Mix and Render") does the same thing without a script.

```
wctf{h41l_t0_w0lvs3c_1w9pyrhf2uEirv}
```
