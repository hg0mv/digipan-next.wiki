# Testing and Feedback

Please report problems and your experience: Linux distribution and version (or Windows version), radio type, sound card or interface
(for example Digirig, SignaLink), and the mode used.

## BPSK31
- [ ] Builds, starts, the audio input can be selected
- [ ] Reception: text is decoded, AFC follows the station, several channels work
- [ ] Radio window: your radio is in the list, the frequency is read through CAT
- [ ] Transmit: PTT on/off is right, TX stops at the end of the text (Auto TX), Esc stops it, PTT **never** sticks
- [ ] Audio level: ALC does not move, the signal is clean on another receiver
- [ ] Macros and clear buttons work, the ADIF log imports into your logging program with the right frequency, mode and band

## PskDX (between two DigiPan Next only)
- [ ] Both sides in the same mode and on the same audio frequency
- [ ] Transmit with Enter, the other side decodes, what SNR is shown?
- [ ] Weak signals: at which SNR do DX and DX-deep still decode? Compare with BPSK31 on the same path
- [ ] How often does `[?]` appear, and is there false locking on noise (the output must stay empty)?

## PSK Reporter
- [ ] Locator set, Upload spots on, first try with `pskrtest=1`
- [ ] Your reports appear on the analysis page, with the right callsign, frequency (dial + audio) and SNR
- [ ] In live mode (`pskrtest=0`) you show up as a receiver on the pskreporter.info map
- [ ] Who heard me lists stations with realistic distances
- [ ] Wrong callsigns caused by badly decoded text? Please tell what they were

## Windows
- [ ] `digipan.exe` starts (SmartScreen: More info - Run anyway)
- [ ] Microphone access is on, the radio's sound card is in the list, the waterfall is alive
- [ ] Reception, Auto RX
- [ ] Transmit into a dummy load: the audio goes to the **correct** output (the radio reacts); the end of the transmission is not cut off
- [ ] Radio: model list loads, COM port found, "CAT OK" after Apply, PTT works, `rigctld.exe` does not stay in the Task Manager after exit
- [ ] The picture is sharp at your screen resolution and scaling
- [ ] Please add the Windows version, audio device name and COM port chip (Silicon Labs, FTDI ...)

## Not yet released (build from `main`)
- [ ] TX level, Manual: the tone keys the radio, the slider changes the drive, ALC / power / SWR are shown with CAT
- [ ] TX level, Automatic: at the found level the radio's ALC meter does not move
- [ ] Esc, closing the dialog and the 60 s limit all release the PTT
- [ ] Apply keeps the level after a restart
- [ ] The Size button switches between 100 % and 150 %
- [ ] PSK Reporter → Map: the receivers are in the right place; zoom, drag, world map, Esc

## New in 0.6
- [ ] The *Audio input* menu has an OUTPUT (TX) column; a chosen output is used for TX and kept after a restart
- [ ] Unplugged output: "Not found: ..." and the radio is not keyed
- [ ] CAT On with PTT CAT, RTS and DTR: **Test PTT (1 s)** keys the radio
- [ ] CAT Off with PTT RTS/DTR: the line is high only while transmitting
- [ ] Keep on DTR/RTS with an interface powered from that line: the radio answers
- [ ] Baud *Default* and a fixed baud both work; the window stays responsive if the radio does not answer
- [ ] SNAP saves a BMP that opens in an image viewer

## New in 0.5
- [ ] A click on a callsign in the received text fills Call; other words do nothing
- [ ] Lookup with a HamQTH login or API key fills Name and QTH (yellow), and shows country and distance
- [ ] Wrong password, no network and unknown callsign give a clear message
- [ ] Phase scope: two clusters on the horizontal axis for a clean BPSK31 signal
- [ ] The Colors button changes the waterfall and the choice is kept after a restart
- [ ] Text fields: arrows, Home/End, Delete and clicking work

## Known limits
- Esc stops a PskDX transmission abruptly
- Automatic signal search works only for BPSK31
- Clock error above +-100 ppm is untested
- Only 8 kHz audio (use a `plughw:` device on Linux)

Feedback: qsl@hg0mv.hu