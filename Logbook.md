# Logbook

The log bar at the bottom of the window stores your QSOs in an **ADIF** file.

- Default file: `~/digipan_log.adi` (Linux), `%USERPROFILE%\digipan_log.adi` (Windows). Change it with `-l file`.
- Fields: **Call**, **Name**, **QTH**, **S** and **R** reports (default 599), **MHz**.
- UTC date and time are filled in automatically, the mode is taken from the current mode.
- The frequency comes from the radio through CAT. Without CAT type it in the **MHz** field.
- Call, name and QTH can be filled from the received text. A click on a callsign in the received text puts it into **Call**, and **Lookup** fetches name and QTH from the HamQTH callbook, see [Callsign Lookup](Callsign-Lookup).
- A dupe check warns you if you already worked the station.
- **Log QSO** saves, **Clear** empties the fields, **List** opens the list of logged QSOs (scroll with Up/Down, Page Up/Down or the wheel; Esc closes).

The ADIF file can be imported into any logging program. Please check that the frequency, mode and band are correct and report problems.