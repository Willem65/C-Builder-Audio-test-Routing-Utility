# C-Builder-Audio-test-Routing-Utility

MambaNet-testprogramma voor de D&R Axum. Het programma meldt zich via UDP-poort 34848 bij de Axum-engine aan als surface-node ("Test Node Utility", Axite-producttype 0x22) met faders, monitor-potmeters, module-knoppen en VU-meters. Daarnaast heeft het knoppen om PuTTY, FileZilla en Advanced IP Scanner te starten.

## Direct gebruiken

De map **`Werkend`** bevat een kant-en-klare versie:

- `VuMeter.exe`: losstaande build, heeft geen C++Builder-runtime (`vcl280.bpl`, `rtl280.bpl`, `borlndmm.dll`, `cc32c280mt.dll`) meer nodig
- `mbn.dll`: de MambaNet-bibliotheek
- `settings.txt`: het IP-adres van de Axum-engine, de standaardstand van de monitor-potmeters en faders, en de UniqueID van de node
- `info.txt`: notities over het maken en terugzetten van een backup van de Axum-database

Wil je de knoppen voor PuTTY, FileZilla en de IP-scanner gebruiken? Kopieer dan uit `Win32\Debug` ook `PUTTY.EXE` en de mappen `filezilla`, `ADVIPSCN` en `resources` naast de exe.

Zet het juiste IP-adres in `settings.txt`, start `VuMeter.exe` en klik op **Start**. De node verschijnt dan in de engine. Zolang je hem in de surface-configuratie niet aan functies koppelt, doet hij nog niets.

## Zelf bouwen

Hiervoor heb je C++Builder 11 (RAD Studio 22.0) nodig. Voer `build.bat` uit; dat bouwt via msbuild een losstaande Release-exe naar `Win32\Release\VuMeter.exe`, zonder runtime packages en zonder dynamische RTL. Na het bouwen zet `build.bat` met `embed-manifest.ps1` het Windows-manifest (`app.manifest`) in de exe. De opdrachtregel-build van C++Builder slaat dat over, en zonder manifest tekent Windows de oude, blokkerige stijl (gesegmenteerde meterbalkjes in plaats van doorlopende).

## Wijziging (november 2026)

De oude Debug-exe in `Win32\Debug` start alleen met exact dezelfde versie van de C++Builder-runtime. Aan de broncode is niets veranderd; alleen de build-instellingen zijn anders.
