# Windows

DigiPan Next runs on **Windows 10 and 11 (64 bit)**.

## What is in the zip
- `digipan.exe`: the program, one file, nothing to install.
- `hamlib\bin\`: Hamlib 4.6.5 tools (`rigctl.exe`, `rigctld.exe` and DLLs) for CAT/PTT. The program finds, starts and stops them itself.

## First start
1. Unpack the zip, for example into `C:\Radio\DigiPan`, and run `digipan.exe`.
2. If SmartScreen warns you: **More info - Run anyway**. The program is not code signed.
   A virus scanner may rarely give a false alarm for an unsigned single-file program.
3. Set your callsign in the **Radio** window, or start with `digipan.exe -c HG0MV`.

## Audio
1. **Settings - Privacy and security - Microphone**: allow **desktop apps to access the microphone**.
   If this is off the program receives only silence and the waterfall stays empty. The USB sound card of the radio is a microphone for Windows.
2. Pick the radio's sound card in **Audio input**, for example `Microphone (USB Audio CODEC)`.
3. By default (**Same as input**) transmit audio goes to the matching output, `Speakers (USB Audio CODEC)`; the match uses the name in the last parentheses.
   If it goes to the wrong output, choose it in the **OUTPUT (TX)** column of the *Audio input* menu.
4. Set the output volume in the Windows sound settings so that the ALC of the radio does not move, or use the **TX level** button (see [Audio Setup](Audio-setup)).
   Turn off **Audio enhancements** in the device properties.

## CAT (Yaesu FT-891 example)
1. Connect the radio by USB. The COM port appears in **Device Manager - Ports (COM & LPT)**, for example `COM5`.
2. **Radio**: CAT = *On*, type `891`, pick **Yaesu FT-891**, port `COM5` (the **Next** button steps through the found ports),
   baud *Default* or as in radio menu 05-06, PTT = *CAT*, then **Apply**. See [Radio Control](Radio-Control) for RTS/DTR PTT and *Keep on*.
3. If the Windows firewall asks about `rigctld.exe`: it only talks to 127.0.0.1 on your own computer, allow or deny, both work.

## Files
- Config: `%APPDATA%\digipan\config` (a text file)
- Log: `%USERPROFILE%\digipan_log.adi`

The lookup and the "Who heard me" query use the `curl.exe` that comes with Windows 10/11.

## Known status
The Windows version has been verified under Wine with simulated audio and with the real Hamlib tools, but **not yet on a real Windows
computer with a sound card and a radio**. The first things to check are the audio (WinMM) and the serial port.
Please report your experience, see [Testing and Feedback](Testing-and-Feedback).