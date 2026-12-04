# Radio Control (CAT / PTT)

DigiPan Next controls the PTT of the radio through **Hamlib**. The program starts and stops `rigctld` by itself,
you do not need to start it manually.

## Settings
Click the **Radio** button.

1. Enter your callsign.
2. Set PTT to **CAT (Hamlib rigctld)**.
3. Find your radio in the list. Typing filters the list, for example `ft-891`.
4. **Port**: the serial port of the radio, for example `/dev/ttyUSB0` on Linux or `COM5` on Windows.
   The **Next** button steps through the ports that were found.
5. **Baud**: the CAT speed of the radio. It must be the same as in the radio menu.
6. Press **Apply**. The program starts `rigctld` and reports whether the radio answers, for example *CAT OK, 14.0700 MHz*.

The settings are stored in the config file.

## Example: Yaesu FT-891
- Hamlib model: **1036** (type `891` in the list)
- Radio menu **05-06 CAT RATE**: factory setting 4800, a higher value such as 38400 also works. Use the same value in the program.
- Mode: **DATA-USB** (or USB) with speech processor, compressor and equalizer off.
- Linux port permission: `sudo usermod -aG dialout $USER`, then log out and in again.
- The program reads the frequency from the radio. It is used in the log and for PSK Reporter.

## Without CAT
Use VOX or press PTT by hand. Start the program with `-r none` or leave PTT on the non-CAT setting.
Then type the frequency in the MHz field of the log bar.

## External rigctld
`digipan -r host:port` connects to a `rigctld` that is already running (for example on another computer).

## Safety
- PTT must never stick: Esc stops the transmission at once and releases the PTT.
- Test with a dummy load first.