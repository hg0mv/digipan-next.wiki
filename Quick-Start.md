# Quick Start

1. **Audio input**: click the *Audio input* field at the top and pick the sound card of your radio
   (for example USB Audio CODEC, Digirig, SignaLink). See [Audio Setup](Audio-Setup).
2. Click the signal on the **waterfall** to tune to it. The AFC follows the station.
3. **Radio** button: switch **CAT** on and choose your radio, serial port and baud rate, choose the **PTT** method (VOX, CAT, RTS or DTR), then *Apply*. **Test PTT (1 s)** checks it.
   Without CAT you can still use VOX or the RTS/DTR line. See [Radio Control](Radio-Control).
4. Enter your callsign in the Radio window (or start with `digipan -c CALL`).
5. **Transmit**: press the **TX** button or an **F1-F8** macro. Type in the TX line.
   **Esc** stops the transmission immediately. With **Auto TX** the program switches TX off when the text has been sent.
6. **Mode** button: BPSK31, PskDX, PskDX-deep. In PskDX modes the text is sent with **Enter**.
7. **Auto RX** (BPSK31 only): the program searches 500-3000 Hz for BPSK31 signals and opens a channel for each one.
   A channel that has been silent for one minute is closed.
8. **Log QSO** saves the QSO to the ADIF log. See [Logbook](Logbook).

**Important:** set the sound level so that the ALC of the radio does not move (the **TX level** button helps, see [Audio Setup](Audio-setup)). Overdriving a PSK signal splatters across the band.

Your first transmission should go into a dummy load.