# Building from Source

The source is a single C program plus small libraries (`psk31.c`, `pskdx.c`, `pskrep.c`). The same source builds for Linux and Windows.

## Linux
```
sudo apt install build-essential libx11-dev libasound2-dev
make
```

## Windows exe from Linux
With mingw-w64 or llvm-mingw:
```
sudo apt install mingw-w64 make
make windows
```
With llvm-mingw you can set `WINCC` and `WINDRES`, for example `make windows WINCC=x86_64-w64-mingw32-gcc WINDRES=x86_64-w64-mingw32-windres`.

Note: the 0.6 source archive does not link with the MinGW-w64 of Ubuntu 24.04 (`undefined reference to __imp__set_fmode`). This is fixed on the `main` branch.

## Windows exe on Windows (MSYS2 MinGW64)
```
pacman -S mingw-w64-x86_64-gcc make
make windows WINCC=gcc WINDRES=windres
```

## Structure
- `digipan_next_ui_stream.c`: the main program, UI, receive and transmit
- `psk31.c/h`: BPSK31 modem
- `pskdx.c/h`: PskDX modem
- `pskrep.c/h`: PSK Reporter
- `lookup.c/h`: HamQTH callsign lookup (runs curl)
- `xwin.c/h`, `alsa_win.c/h`, `winport.c/h`: thin Windows layers (Xlib on GDI, ALSA on WinMM, process and serial helpers),
  so the main code stays the same on both systems
- `tools/`: test and simulation scripts

License: GPLv3 or later.