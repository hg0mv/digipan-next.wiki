# FAQ

**Which radios work?** Every radio that Hamlib supports (several hundred). Without CAT you can use VOX.

**Can I use it without a radio?** Yes. Receive works with any audio source, for example a receiver or a recording played into the sound card.

**Why does PskDX not decode my QSO partner?** PskDX is not a standard mode. Both sides need DigiPan Next, the same mode (DX or DX-deep) and the same audio frequency within about 12 Hz.

**Does Auto RX work in PskDX?** No, only in BPSK31.

**Why are my PSK Reporter spots missing?** Only BPSK31 is reported, a callsign must be decoded twice, you need a locator and the frequency (CAT or the Dial MHz field).
Use `pskrtest=1` to check the upload, see [PSK Reporter](PSK-Reporter).

**The signal on the air is wide or splattered.** The audio level is too high. Lower it until the ALC does not move.

**Do I need an account for the callsign lookup?** Yes, a free HamQTH account (www.hamqth.com). You can use an API key instead of the password, see [Callsign Lookup](Callsign-Lookup).

**Where are the settings?** Linux `~/.config/digipan/config`, Windows `%APPDATA%\digipan\config`.

**Which frequencies are used for BPSK31?** Common calling frequencies are around 3580, 7035-7040, 10142, 14070, 18100, 21070, 24920 and 28120 kHz (USB, dial frequency).
Check the current band plan for your region.

**Is there a macOS version?** No.