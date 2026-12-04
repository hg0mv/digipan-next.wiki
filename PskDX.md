# PskDX

PskDX is an **experimental, non-standard** weak-signal mode made for DigiPan Next.
It uses differential BPSK with a strong error-correcting code. It works only between two DigiPan Next programs of the same version.
The protocol is fully public and there is no encryption. Please check the amateur radio rules of your country before you use it on the air.

| | DX | DX-deep |
|---|---|---|
| Symbol rate | 15.625 baud | 7.8125 baud |
| Speed | about 12 characters per 22 s | about 12 characters per 44 s |
| Needed SNR for 10 % frame loss (AWGN, 2500 Hz) | about -22 dB | about -25 dB |

## Use
- Select the mode with the **Mode** button: BPSK31, PskDX, PskDX-deep.
- Both stations must use the same mode and be on the same audio frequency (the receiver locks in within about 12 Hz).
- Type your text and press **Enter** to send it. It is sent in frames of 12 characters.
- The receiver needs the preamble at the start of a transmission to lock on.
- A frame that cannot be decoded shows `[?]`.
- Auto RX works only in BPSK31.

PskDX is slow and meant for short messages when the signal is very weak.

## Protocol summary
Single carrier at 8 kHz sample rate, differential BPSK with raised-cosine amplitude shaping.
A transmission is a 127-bit preamble, then frames of 344 bits (32 sync bits and 312 coded bits), then a ramp-down.
Each frame carries 12 ASCII characters and a CRC-12, coded with a rate 1/3, K=9 convolutional code, interleaved and whitened.
The full specification is in `PSKDX_SPEC.md` in the source package.