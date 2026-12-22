# Installation

## Linux (Ubuntu / Debian)

### Ready-made program (x86_64)
Download `digipan-next-0.7-linux-x86_64.tar.gz` from the [releases](https://github.com/hg0mv/digipan-next/releases) page:

```
sudo apt install libhamlib-utils curl
tar xzf digipan-next-0.7-linux-x86_64.tar.gz
cd digipan-next-0.7-linux-x86_64
./digipan -c HG0MV          # use your own callsign
```

### Building from source
Install the needed packages:

```
sudo apt update
sudo apt install build-essential libx11-dev libasound2-dev libhamlib-utils curl
```

- `libhamlib-utils` provides `rigctl` and `rigctld`. It is only needed for CAT PTT. With VOX you can skip it.
- `curl` is only needed for the PSK Reporter "Who heard me" query.

Build and run:

```
tar xzf digipan-next-0.7.tar.gz
cd digipan-next-0.7
make
./digipan -c HG0MV          # use your own callsign
sudo make install           # optional: installs to /usr/local/bin
```

Uninstall with `sudo make uninstall`.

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