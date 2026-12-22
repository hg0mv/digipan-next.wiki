# Installation

## Linux (Ubuntu / Debian)

Install the needed packages:

```
sudo apt update
sudo apt install build-essential libx11-dev libasound2-dev libhamlib-utils curl
```

- `libhamlib-utils` provides `rigctl` and `rigctld`. It is only needed for CAT PTT. With VOX you can skip it.
- `curl` is only needed for the PSK Reporter "Who heard me" query.

Build and run:

```
tar xzf digipan-next-0.6.tar.gz
cd digipan-next-0.6
make
./digipan -c HG0MV          # use your own callsign
sudo make install           # optional: installs to /usr/local/bin
```

Uninstall with `sudo make uninstall`. The compiler warnings (misleading indentation, unused `draw_spectrum`, format truncation) are harmless.

On Wayland the window can look odd. Log in with the **Ubuntu on Xorg** session if you see problems.

### Command line options
| Option | Meaning |
|---|---|
| `-c CALL` | your callsign |
| `-l file` | log file (default `~/digipan_log.adi`) |
| `-r host:port` | use an external `rigctld` |
| `-r none` | no radio control (VOX or manual PTT) |

Settings are saved in `~/.config/digipan/config`.

## Windows 10 / 11 (64 bit)

1. Download the Windows zip from the [releases](https://github.com/hg0mv/digipan-next/releases) page and unpack it into a folder, for example `C:\Radio\DigiPan`.
2. Start `digipan.exe`. No installation is needed.
3. Keep the `hamlib\bin` folder next to `digipan.exe` if you want CAT PTT.

More details are on the [Windows](Windows) page.