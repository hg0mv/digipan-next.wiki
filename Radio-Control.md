# Radio Control (CAT / PTT)

DigiPan Next controls the PTT of the radio through **Hamlib**. The program starts and stops `rigctld` by itself,
you do not need to start it manually.

## Settings
Click the **Radio** button. **CAT** and **PTT** are separate settings.

1. Enter your callsign.
2. **CAT**: *On (Hamlib rigctld)* to control the radio and read its frequency, or *Off*.
3. Find your radio in the list. Typing filters the list, for example `ft-891`.
4. **Port**: the serial port, for example `/dev/ttyUSB0` on Linux or `COM5` on Windows.
   The **Next** button steps through the ports that were found.
5. **Baud**: *Default* lets Hamlib use the radio's own rate. A number must match the radio menu.
6. **PTT**: how the radio is switched to transmit, see the table below.
7. **Keep on: DTR +V / RTS +V**: for CAT interfaces that are powered from the DTR or RTS line. The PTT line itself cannot be kept on.
8. Press **Apply**. The status line reports whether the radio answers, for example *CAT OK, 14.0700 MHz*.
9. **Test PTT (1 s)** keys the radio for one second.

| PTT | CAT | What happens |
|---|---|---|
| VOX | On or Off | the program switches nothing; with CAT On it still reads the frequency |
| CAT | On | PTT by CAT command through `rigctld` |
| RTS / DTR | On | Hamlib switches the line on the CAT port |
| RTS / DTR | Off | the program opens the serial port and switches the line (simple PTT interface) |

The settings are stored in the config file.

## Example: Yaesu FT-891
- Hamlib model: **1036** (type `891` in the list)
- Radio menu **05-06 CAT RATE**: factory setting 4800, a higher value such as 38400 also works. Use the same value in the program, or *Default*.
- Mode: **DATA-USB** (or USB) with speech processor, compressor and equalizer off.
- Linux port permission: `sudo usermod -aG dialout $USER`, then log out and in again.
- The program reads the frequency from the radio. It is used in the log and for PSK Reporter.

## Without CAT
Set **CAT** to *Off* and **PTT** to *VOX*, *RTS* or *DTR*; you can also press PTT by hand. Starting with `-r none` disables PTT control.
Then type the frequency in the MHz field of the log bar.

## External rigctld
`digipan -r host:port` connects to a `rigctld` that is already running (for example on another computer).

## Safety
- PTT must never stick: Esc stops the transmission at once and releases the PTT.
- Test with a dummy load first.