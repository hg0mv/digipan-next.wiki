# DigiPan Next - magyar összefoglaló

A **DigiPan Next** ingyenes BPSK31 és PskDX adó-vevő program Linuxra és Windowsra (C nyelven, GPLv3). Vízesés, többcsatornás dekódolás, AFC,
CAT PTT (Hamlib rigctld, a program maga indítja), makrók, ADIF napló és PSK Reporter.

> **0.7-es verzió.** Letöltés: [releases](https://github.com/hg0mv/digipan-next/releases). Az első adást műantennára végezd. Saját felelősségre használható.

## Telepítés
**Linux (Ubuntu/Debian):**
```
sudo apt install build-essential libx11-dev libasound2-dev libhamlib-utils curl
make
./digipan -c HG0MV
```
**Windows 10/11:** a zip kicsomagolása után a `digipan.exe` indítható, telepítés nincs. A `hamlib\bin` mappa maradjon mellette (CAT-hoz).
SmartScreen: *További információ - Futtatás mégis* (a program nincs aláírva). Windows alatt kapcsold be a **mikrofon-hozzáférést**
az asztali alkalmazásoknak, különben a vízesés üres marad.

## Használat röviden
1. **Audio input**: válaszd ki a rádió hangkártyáját.
2. Kattints a vízesésen a jelre, az AFC követi az állomást.
3. **Radio** gomb: **CAT** On, rádiótípus, soros port (Linux `/dev/ttyUSB0`, Windows `COM5`), sebesség (**Default** is lehet), **PTT**: VOX, CAT, RTS vagy DTR, majd **Apply**. A **Test PTT (1 s)** ellenőrzi. Hamlib modell FT-891-hez: 1036.
4. **TX** gomb vagy F1-F8 makró az adáshoz, **Esc** azonnal leállítja. Az **Auto TX** a szöveg végén kikapcsolja az adást.
5. **Mode** gomb: BPSK31, PskDX, PskDX-deep. PskDX-nél az **Enter** küldi a szöveget.
6. **Auto RX** (csak BPSK31): 500-3000 Hz között magától keres jeleket és csatornát nyit nekik.
7. **Log QSO**: ADIF naplóba ment (`~/digipan_log.adi`, Windows: `%USERPROFILE%\digipan_log.adi`).
8. **Hangszint**: úgy állítsd, hogy a rádió ALC kijelzője ne mozduljon (ebben a **TX level** gomb segít). Túlvezérlés esetén a jel szétfröccsen a sávban.

## Újdonságok a 0.7-ben
- **TX level** gomb (felső sáv): a kimenő hangszint beállítása, hogy a rádió ALC-je ne működjön. **Automatic** (CAT kell): folyamatos hanggal lépésenként emeli a szintet, és az ALC, teljesítmény, SWR alapján áll meg. **Manual**: csúszkával. A talált szintet az **Apply** menti. Esc, 3 feletti SWR vagy 60 s leállítja a hangot. Először műterhelésen próbáld ki.
- **Size** gomb: 100 % vagy 150 % méret (nagyobb betűk és gombok).
- **Térkép** a téged hallókról: PSK Reporter ablak, **Map** gomb. Saját, offline térkép a lokátorod körül (vagy világtérkép), a pontok színe az SNR; görgő: nagyítás, húzás: mozgatás, Esc: bezárás.
- **Auto RX**: keskeny vevőszűrő mellett már nem nyit csatornát a zajra.

## Újdonságok a 0.6-ban
- **Külön TX hangkimenet**: az *Audio input* menü **OUTPUT (TX)** oszlopában.
- **Független PTT és CAT**: PTT VOX, CAT, RTS vagy DTR; **Test PTT (1 s)**; **Keep on: DTR/RTS +V** az ezekről a vonalakról táplált illesztőkhöz.
- **SNAP** gomb: a vízesés képét BMP fájlba menti a saját mappádba.
- **Új, előlap-stílusú megjelenés** borostyánszínű frekvenciakijelzővel és állapotlámpákkal.
- A teljes újrarajzolás már nem villog.

## Újdonságok a 0.5-ben
- **Kattintás a hívójelre** a vett szövegben: bekerül a Call mezőbe.
- **Lookup gomb**: a HamQTH-ból kitölti a nevet és a QTH-t, kiírja az országot és a távolságot. Ingyenes HamQTH-fiók kell, a beállítás a Lookup gomb jobb kattintásával nyílik. Lásd: [Callsign Lookup](Callsign-Lookup).
- **Fázisszkóp** a vízesés jobb felső sarkában: tiszta jelnél két pont-felhő a vízszintes tengelyen; alatta az AFC eltérés.
- **Colors gomb**: három vízesés-színskála (Vivid, Classic, Heat).
- Szövegmezőkben nyilak, Home/End, Delete és kattintás működik.

## Makrók
`%M` saját hívójel, `%C` a másik hívójele, `%N` saját név, `%Q` saját QTH, `%O` a másik neve, `%L` a másik QTH-ja, `\n` új sor. Lásd: [Macros](Macros).

## PskDX
Nem szabványos, kísérleti mód: csak két azonos verziójú DigiPan Next között működik. Nagyon lassú (12 karakter 22 s, deep módban 44 s),
nagyon gyenge jelhez való, rövid üzenetekre. A leírás nyilvános, titkosítás nincs. A használata előtt nézd meg a saját országod rádióamatőr szabályait. Lásd: [PskDX](PskDX).

## Fájlok
- Linux beállítások: `~/.config/digipan/config`
- Windows beállítások: `%APPDATA%\digipan\config`

## Visszajelzés
A Windows-verziót valódi Windowson (hangkártya, soros port) még nem próbálták ki, ezért különösen hasznos a visszajelzés: [Testing and Feedback](Testing-and-Feedback).
Cím: qsl@hg0mv.hu - 73 de HG0MV