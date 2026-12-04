# Callsign Lookup

## Click a callsign
Click a callsign in the received text (the green text of a channel). The word is copied to the **Call** field of the log bar.
Only words that look like a callsign are accepted, other words do nothing. The click also selects that channel.
The fields that were filled automatically for the previous station are cleared (yellow ones), what you typed yourself stays.

## HamQTH lookup
The **Lookup** button next to **Log QSO** asks the free [HamQTH](https://www.hamqth.com) callbook about the station in the **Call** field.
It fills **Name** and **QTH** (shown in yellow: guessed, you can overwrite them), and the status line shows the name, the QTH, the country and the
distance in km (if you have set your locator in the PSK Reporter window).

Accents are removed (Győr becomes Gyor), because the program works with plain ASCII.

### Setting up
You need a free HamQTH account.

1. **Right-click** the **Lookup** button. (The first normal click opens the same window when no login is set yet.)
2. **User**: your HamQTH login (your callsign). Empty means the callsign from the Radio window.
3. **Password**: your HamQTH password, **or an API key** (`hqk_...`). You can create an API key in your HamQTH account settings.
   With a key the password does not have to be stored.
4. **Auto lookup on click**: when ON, a click on a callsign starts the lookup at once.
5. Close the window. The settings are saved.

### Security
- The query uses `curl` (on Windows the built-in `curl.exe`). The password is handed to curl through a private temporary file that is deleted at once, it is never on a command line.
- The password is stored in the config file. On Linux the file is readable only by you (`chmod 600`). On Windows it is in your user profile (`%APPDATA%\digipan\config`). An API key is the safer choice.
- HamQTH asks for a login only to look up callsigns. The program sends only the callsign you are looking up.

### Messages
See [Troubleshooting](Troubleshooting).