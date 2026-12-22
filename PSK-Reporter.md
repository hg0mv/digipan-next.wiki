# PSK Reporter

Open the **PSK Reporter** button at the top.

## Upload spots
The program looks for the pattern "... de CALLSIGN" in the decoded text. When it has decoded the same callsign twice it uploads a reception report to
[pskreporter.info](https://pskreporter.info) (UDP/IPFIX).

- At most one packet every 5 minutes, and the same callsign only once in 10 minutes.
- Only in **BPSK31** mode. PskDX is not a standard mode and is not reported.
- You need your **locator** (for example `KN07sp`). The callsign comes from the Radio window.
- The frequency is read from the radio (CAT). Without CAT type it in the **Dial MHz** field (USB).

## Who heard me
Shows who heard you in the last 30-360 minutes: callsign, locator, distance in km, SNR and frequency.
It needs `curl` (on Windows the built-in `curl.exe` of Windows 10/11 is used).
PSK Reporter asks for at most one query every 5 minutes. The optional **Contact** field (your e-mail address) is sent to the service as contact information.

The **Map** button (not yet in the 0.6 download) shows those receivers on the program's own offline map: azimuthal around your locator with distance rings, or a world map. One dot per receiver, coloured by SNR; point at it for distance, bearing, SNR, frequency and time. The wheel zooms, dragging moves, **Fit** shows everything, Esc closes. Map data: Natural Earth (public domain).

## Test mode
Put `pskrtest=1` in the config file. The reports go to the same server with the test flag and are **not** stored in the database.
You can see them at <https://pskreporter.info/cgi-bin/psk-analysis.pl>. The page matches your public IP address, and the program sends over IPv4 only,
so open the page over IPv4 (for example `curl -4 -s https://pskreporter.info/cgi-bin/psk-analysis.pl`).
Set `pskrtest=0` for normal operation.