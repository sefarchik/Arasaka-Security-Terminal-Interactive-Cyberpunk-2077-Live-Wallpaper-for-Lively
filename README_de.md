# Arasaka Terminal: Windows-Build (Live-Wallpaper)

Ein flaches, rot-schwarzes Konzern-HUD, inspiriert von den Terminals großer Sci-Fi-Megakonzerne – mit nützlichen Echtzeitdaten. Fanprojekt, das in keiner Verbindung zu den Rechteinhabern steht.

## Installation
1. Archiv an einem beliebigen Ort entpacken.
2. `install.bat` per Doppelklick ausführen. Das Skript kopiert die Dateien, richtet den Player-Helper für den Windows-Autostart ein (im Hintergrund, ohne Fenster) und installiert das Wallpaper in [Lively Wallpaper]([https://github.com](https://github.com/rocksdanister/lively)) (kostenlos).
3. Falls Lively nicht automatisch gefunden wird, zieh `ArasakaTerminal.zip` einfach direkt in das Lively-Fenster.
4. Aktiviere in den Lively-Einstellungen die Mauseingabe für Hintergrundbilder (erforderlich, um die Panels anzuklicken).

Deinstallation: `uninstall.bat`. Vorschau ohne Lively: `start.bat` (Edge-Kiosk-Modus, Alt+F4 zum Beenden).

## Funktionen
Wetter (Open-Meteo, ohne API-Key), CPU-/GPU-/RAM-Auslastung mit Verlaufsdiagramm, Mediaplayer (Cover, Suchleiste, Zurück/Pause/Weiter, Equalizer mit Bassbalken, Mitten-Linie und Höhen-Indikatoren), Kalender mit Tages-Countdown, Internetstatus/Ping/Speedtest, Weltzeituhren, Ereignisprotokoll.
Die Panels lassen sich einklappen (auf die Kopfzeile klicken) und frei verschieben. Ein Klick auf das Logo in der Mitte spielt die Login-Animation erneut ab. F = Vollbild.

## Sprache
Englisch oder Russisch – wird automatisch anhand der Systemsprache gewählt. Über den Button `EN/RU` im Footer lässt sich die Sprache umschalten. Alternativ kannst du `lang: "en"` im `CFG`-Block ganz oben in der `script.js` eintragen.

## Hinweise
- CPU/GPU/RAM, Cover-Art und der Equalizer werden direkt von Lively bereitgestellt. Für die Suchleiste und die Steuerungstasten wird das Hilfsskript benötigt (`media-helper.ps1`, wird automatisch eingerichtet; erfordert Windows PowerShell 5.1).
- Wenn ein Player keine „Weiter“-/„Zurück“-Funktion hat (z. B. bei einem einzelnen YouTube-Video), springen die Tasten stattdessen um 10 Sekunden vor bzw. zurück.
- Deine Stadt und Zeitzonen legst du unter `CFG` (am Anfang der `script.js`) fest. Taskleisten-Versatz: `--taskbar` in der `styles.css`. Eigenes Logo: Lege einfach eine `logo.png` im selben Ordner wie die `index.html` ab.

## Einstellungsmenü (Button „EINSTELLUNGEN“ im Footer)
- **Sprache:** Русский, English, Español, Deutsch.
- **Farbe:** 6 Presets (Rot, Bernstein, Grün, Cyan, Blau, Violett) sowie ein Schieberegler für den Farbton (Hue).
- **Widgets:** Wetter, PC-Auslastung, Player, Kalender, Internet, Ereignisprotokoll, Weltzeituhren und Logo ein- oder ausblenden.
- **Einheiten und Format:** °C / °F, Windgeschwindigkeit in m/s, km/h oder mph, 24h- oder 12h-Format, Wochenstart am Montag oder Sonntag.
- **Stadt:** Gib eine beliebige Stadt ein (Open-Meteo-Geocoding) und die Wetterdaten werden für diesen Ort geladen. Zudem stehen drei Weltzeituhren zur Auswahl.
- **Effekte:** Scanlines, Sweep-Linie und Login-Animation ein-/ausschalten. Reset-Button.

Die Einstellungen werden im Browser-Storage gespeichert. Lively behält diese möglicherweise nicht über Neustarts hinweg bei – falls das passiert, trage deine Standardwerte direkt oben in der `script.js` (`CFG`) ein.
So fügst du eine neue Sprache hinzu: Ergänze ein Objekt in `TR` und den entsprechenden Sprachcode in `LANGS` in der `script.js` (als Keys dienen die russischen Strings). Spanisch und Deutsch wurden per KI übersetzt – Korrekturen von Muttersprachlern sind jederzeit willkommen.
