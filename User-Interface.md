# User Interface

## Header
Program name and version, the current mode (BPSK31, PskDX, PskDX-deep) and a status lamp: **RX** (green, lit when audio is running) or
**TX** (red, transmitting). A **PSKR** lamp shows that PSK Reporter upload is on.

The title strip also has two buttons (not yet in the 0.6 download):
- **Size**: switches the interface between 100 % and 150 % (larger font, buttons and waterfall). The default is 150 % on a screen of at least 1400x1000 (config `uiscale`).
- **TX level**: transmit audio level, see [Audio Setup](Audio-setup).

## Top row
| Item | Function |
|---|---|
| Audio input | opens the list of audio devices: **INPUT (RX)** and **OUTPUT (TX)** columns |
| Refresh | scans the audio devices again |
| Colors | waterfall colour map: Vivid, Classic, Heat |
| Mode | cycles BPSK31 - PskDX - PskDX-deep |
| PSK Reporter | opens the [PSK Reporter](PSK-Reporter) window |
| TUNE | the tuned audio frequency in Hz, on an amber seven-segment display |

## Waterfall
- **Left click**: tune to the signal. You can drag to fine tune.
- **Ctrl + left click** or **middle click**: add a new channel at that frequency (maximum 8).
- **Mouse wheel**: zoom the frequency axis in and out.
- **Left / Right arrow keys**: tune by 1 Hz.
- The red line marks the tuned frequency.
- **Phase scope** (BPSK31, top right corner of the waterfall): the last symbol decision points of the active channel. A clean signal gives two clusters on the horizontal axis; a smeared or round cloud means noise or an overdriven, distorted signal. Under the scope a bar shows the AFC offset in Hz (green below 5 Hz, yellow below 12 Hz, orange above).

## Button row under the waterfall
| Button | Function |
|---|---|
| Auto RX | automatic BPSK31 signal search and channel opening |
| Add ch | adds a receive channel |
| Macros | opens the [macro editor](Macros) |
| Radio | opens the [radio settings](Radio-Control) |
| TX | start / stop transmission (turns red while transmitting) |
| AFC | automatic frequency control on / off |
| SNAP | saves the waterfall picture as a BMP file (`digipan_snap_<date>_<time>.bmp`) in your home folder |
| Auto TX | switch TX off automatically when the text is sent |

Keys that switch something on and off have a lamp that lights green when on.

The status line shows the centre frequency, the span and the radio state.

## Text area
- **RX lines**: one line per channel with its frequency, decoded text and signal level in dB. Left click on a channel selects it,
  right click (or the x at the right end) removes it. Each line has a **Clear** button.
- **Click on a callsign** in the received text: it is copied to the **Call** field of the log bar (see [Callsign Lookup](Callsign-Lookup)).
- **TX line**: type the text to send. A red frame around the area means that the program is transmitting.
  **Esc** aborts the transmission.

## Log bar
Fields **Call**, **Name**, **QTH**, **S** and **R** (reports), **MHz**, the UTC clock, and the buttons **Lookup**, **Log QSO**, **Clear**
and **List**. See [Logbook](Logbook).

## Macro bar
Eight buttons F1-F8, see [Macros](Macros).

## Status bar
Current mode and baud rate, audio status and the decoder in use.

## Editing text fields
All input fields (Radio, Macros, PSK Reporter windows and the log bar) work like normal text boxes:

| Key / mouse | Function |
|---|---|
| Left / Right | move the cursor |
| Home / End | jump to the start / end of the text |
| Backspace | delete the character before the cursor |
| Delete | delete the character after the cursor |
| typing | inserts at the cursor |
| click in a field | puts the cursor at the clicked character |
| Tab | next field |

The TX line is different: text typed there is transmitted at once, so it cannot be edited afterwards.