# Arasaka Terminal: Windows-Version (Live-Hintergrundbild)

Ein flaches, rot-schwarzes Unternehmens-HUD, inspiriert von den Terminals großer Sci-Fi-Konzerne, mit echten, nützlichen Daten. Fanprojekt, das in keiner Verbindung zu Rechteinhabern steht.

## Installation
1. Entpacken Sie die Datei an einem beliebigen Ort.
2. Doppelklicken Sie auf `install.bat`. Dadurch werden die Dateien kopiert, der Player-Helper so eingestellt, dass er mit Windows startet (ohne Fenster), und das Hintergrundbild in [Lively Wallpaper](https://github.com/rocksdanister/lively) (kostenlos) installiert.
3. Falls Lively nicht gefunden wird, ziehen Sie `ArasakaTerminal.zip` in das Lively-Fenster.
4. Aktivieren Sie in den Lively-Einstellungen die Mauseingabe für Hintergrundbilder (erforderlich, um auf die Felder zu klicken).

Deinstallation: `uninstall.bat`. Vorschau ohne Lively: `start.bat` (Edge-Kiosk-Modus, Alt+F4 zum Beenden).

## Was angezeigt wird
Wetter (Open-Meteo, ohne Tastenbelegung), CPU-/GPU-/RAM-Auslastung mit Diagramm, Mediaplayer (Cover, Suchleiste, Zurück/Pause/Weiter, Equalizer: Bassbalken, Mitteltonlinie, Höhenmarkierungen), Kalender mit Tages-Countdown, Internetstatus/Ping/Geschwindigkeitstest, Weltzeituhren, Ereignisprotokoll.
Die Bereiche lassen sich einklappen (Kopfzeile anklicken) und verschieben. Klicken Sie auf das Logo in der Mitte, um die Anmeldeanimation erneut abzuspielen. F = Vollbild.

## Sprache
Englisch oder Russisch, automatisch entsprechend Ihrer Systemsprache ausgewählt. Die Schaltfläche `EN/RU` in der Fußzeile wechselt die Sprache, oder setzen Sie `lang: "en"` im `CFG`-Block am Anfang von `script.js`.

## Hinweise
- CPU/GPU/RAM, Cover-Art und der Equalizer stammen von Lively. Die Suchleiste und die Schaltflächen benötigen das Hilfsprogramm (`media-helper.ps1`, wird automatisch installiert; Windows PowerShell 5.1).
- Wenn ein Player keine Schaltflächen „Weiter“/„Zurück“ hat (z. B. bei einem einzelnen YouTube-Video), springen die Schaltflächen stattdessen um 10 Sekunden weiter.
- Legen Sie Ihre Stadt und Zeitzone in `CFG` (am Anfang von `script.js`) fest. Taskleisten-Versatz: `--taskbar` in `styles.css`. Ihr eigenes Logo: Legen Sie `logo.png` neben `index.html` ab.

## Einstellungsmenü (Schaltfläche „EINSTELLUNGEN“ in der Fußzeile)
- **Sprache:** Русский, English, Español, Deutsch.
- **Farbe:** 6 Voreinstellungen (Rot, Bernstein, Grün, Cyan, Blau, Violett) sowie ein Farbton-Schieberegler.
- **Widgets:** Wetter, PC-Auslastung, Player, Kalender, Internet, Ereignisprotokoll, Weltzeituhren, Logo ein- oder ausblenden.
- **Einheiten und Format:** °C / °F, Wind in m/s, km/h oder mph, 24-Stunden- / 12-Stunden-Format, Woche beginnt am Montag oder Sonntag.
- **Stadt:** Geben Sie eine beliebige Stadt ein (Open-Meteo-Geokodierung) und das Wetter wird angezeigt. Es stehen drei Weltzeituhren zur Auswahl.
- **Effekte:** Scanlinien, Sweep-Linie, Anmeldeanimation ein/aus. Zurücksetzen-Schaltfläche.

Die Einstellungen werden im Browserspeicher abgelegt. Lively behält sie möglicherweise nicht über Neustarts hinweg bei; sollte dies der Fall sein, legen Sie die Standardwerte oben in `script.js` (`CFG`) fest.
So fügen Sie eine Sprache hinzu: Fügen Sie ein Objekt zu `TR` und dessen Code zu `LANGS` in `script.js` hinzu (die Schlüssel sind die russischen Zeichenfolgen). Spanisch und Deutsch wurden von einer KI übersetzt: Eine Überprüfung durch Muttersprachler ist willkommen.

Übersetzt mit DeepL.com (kostenlose Version)
