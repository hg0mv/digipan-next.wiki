# DigiPan Next

**DigiPan Next** is a free BPSK31 and PskDX transceiver program for Linux and Windows, written in C.
It has a waterfall display, multi-channel decoding, automatic frequency control (AFC), CAT PTT through Hamlib,
TX macros, an ADIF log and PSK Reporter integration.

> **Version 0.7.** Download: [releases](https://github.com/hg0mv/digipan-next/releases). Please try transmitting into a dummy load first. Use at your own risk.
> Hungarian summary: [Magyar összefoglaló](Magyar-osszefoglalo)

## Features
- **BPSK31** receive and transmit, tuned by clicking on the waterfall (500-3000 Hz view)
- **Multi-channel** decoding: up to 8 channels at once, manual or automatic (**Auto RX**)
- **AFC** follows a drifting station
- **PskDX**: an experimental, non-standard weak-signal mode (see [PskDX](PskDX))
- **Phase scope** and AFC indicator for BPSK31, three waterfall colour maps
- **Click a callsign** in the received text, **HamQTH lookup** of name, QTH and distance
- **CAT PTT** with Hamlib `rigctld`, started and stopped by the program itself; PTT also by VOX or the RTS/DTR line
- A separate sound card for transmit audio, if wanted
- **TX level**: sets the transmit audio level so that the ALC does not act, automatically or by hand
- **SNAP**: saves the waterfall picture
- **Macros** F1-F8 with automatic call, name and QTH fill-in
- **QSO log** in ADIF format, with a dupe check
- **PSK Reporter**: uploads your reception reports and shows who heard you, also on an offline map
- Interface size 100 % or 150 %
- Runs on **Linux** (X11 + ALSA) and **Windows 10/11** (single `digipan.exe`)

## Pages
| Page | Content |
|---|---|
| [Installation](Installation) | Linux build and Windows download |
| [Quick Start](Quick-Start) | First reception and first QSO |
| [User Interface](User-Interface) | Every button and field |
| [Radio Control](Radio-Control) | CAT/PTT, Hamlib, Yaesu FT-891 example |
| [Audio Setup](Audio-Setup) | Sound card, levels, ALC |
| [Macros](Macros) | F1-F8 and the % codes |
| [Logbook](Logbook) | ADIF log |
| [Callsign Lookup](Callsign-Lookup) | Click a callsign, HamQTH lookup |
| [PSK Reporter](PSK-Reporter) | Upload and "Who heard me" |
| [PskDX](PskDX) | The weak-signal mode |
| [Windows](Windows) | Windows specific notes |
| [Troubleshooting](Troubleshooting) | Common problems |
| [FAQ](FAQ) | Frequently asked questions |
| [Building from Source](Building-from-Source) | Compile for Linux and Windows |
| [Testing and Feedback](Testing-and-Feedback) | What to check and how to report |
| [Changelog](Changelog) | What changed in each version |

## License
GNU General Public License v3 or later.

## Author
HG0MV. Feedback: qsl@hg0mv.hu