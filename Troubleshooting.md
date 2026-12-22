# Troubleshooting

## Linux
| Problem | What to do |
|---|---|
| `alsa/asoundlib.h: No such file` | `sudo apt install libasound2-dev` |
| `X11/Xlib.h: No such file` | `sudo apt install libx11-dev` |
| "Device runs at ... Hz, need 8000" | choose a `plughw:` device |
| "No model list: rigctl not found" | `sudo apt install libhamlib-utils` |
| "PTT FAILED" | wrong port, baud or radio type, or the CAT menu of the radio is not set; try **Test PTT** |
| "PTT = CAT needs CAT: On" | switch CAT on, or choose VOX, RTS or DTR |
| The radio does not answer although the settings look right | the CAT interface may be powered from DTR: **Keep on: DTR +V** |
| "TX out: Not found: ..." | the chosen output is unplugged: plug it in and press **Refresh**, or choose another |
| "Permission denied" on the port | `sudo usermod -aG dialout $USER`, then log out and in |
| No reception | is the audio input selected? Check the recording level in `alsamixer` |
| Odd look under Wayland | use the "Ubuntu on Xorg" session |

## Windows
| Problem | What to do |
|---|---|
| Empty waterfall, "Audio OK" shown | microphone access is off (see [Windows](Windows)), or you chose another device |
| "capture setup failed" / no audio device | another program (WSJT-X, fldigi ...) uses the device exclusively; close it or switch off exclusive mode |
| No audio into the radio when transmitting | wrong output: check the **OUTPUT (TX)** column of the *Audio input* menu, or the system volume is zero |
| "rigctld.exe not found" | keep `hamlib\bin` next to `digipan.exe`, or put the Hamlib `bin` folder in PATH |
| "rigctld failed: ..." | wrong COM port, baud or model, or another program (for example the radio's own software) holds the port |
| Text is small or blurry | with 125-150 % Windows scaling the picture is scaled by the system; this is normal |

## Callsign lookup
| Message | Meaning |
|---|---|
| "HamQTH login needed" | enter your HamQTH user and password (or API key) with a right click on **Lookup** |
| "wrong user name or password" | check the login; after several wrong passwords HamQTH blocks logins for a while |
| "X is not in the HamQTH callbook" | the station has no entry, nothing is filled |
| "cannot run curl" | Linux: `sudo apt install curl`; Windows needs Windows 10/11 |
| "no network?" | check the internet connection |

## Radio does not answer
After **Apply** the status line in the Radio window tells why `rigctld` did not start or why the radio is silent.
Check the port, the baud rate (must equal the radio menu) and the radio model. If the message says `rigctld runs but the radio does not answer`,
check the cable and the CAT settings of the radio.