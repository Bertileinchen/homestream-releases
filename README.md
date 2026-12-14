# Homestream

**Spotify vom eigenen PC aufs Handy streamen – werbefrei, im WLAN und unterwegs.**

Homestream besteht aus zwei Teilen:

- **PC-Programm (Windows 11):** steuert ein Spotify-Desktop im Hintergrund und streamt nur dessen Ton ans Handy, ohne Systemtöne.
- **Android-App:** Player, Bibliothek und Suche mit einer übersichtlichen mobilen Oberfläche.

## Download

| Datei | Für | Link |
|---|---|---|
| `Homestream.exe` | Windows-PC (Setup) | [Neueste Version herunterladen](https://github.com/Bertileinchen/homestream-releases/releases/latest/download/Homestream.exe) |
| `Homestream.apk` | Android-Handy | [Neueste Version herunterladen](https://github.com/Bertileinchen/homestream-releases/releases/latest/download/Homestream.apk) |

Alle Versionen findest du unter [Releases](https://github.com/Bertileinchen/homestream-releases/releases).

## Funktionen

- Streaming aufs Handy im WLAN und unterwegs über Mobilfunk (Portfreigabe per UPnP)
- Kopplung pro Handy: Geräte in einer Liste, einzeln umbenennen oder trennen, Profil zuordnen
- Spotify läuft unsichtbar im Hintergrund, startet bei Bedarf und beendet sich nach Leerlauf (Standard: 30 Minuten)
- Mehrere Profile: je eigene Spotify-Instanz mit eigenem Konto, laufen unabhängig parallel
- App: Player, Bibliothek, Suche, Suche in der aktuellen Playlist und in Listen
- Auto-Update für PC-Programm und App

## Voraussetzungen

- Windows-11-PC, der während der Nutzung eingeschaltet ist
- Router mit aktiviertem UPnP (nur für die Nutzung unterwegs nötig)
- Android-Handy
- Ein Spotify-Konto pro Profil

## Installation

### 1. PC-Programm

1. `Homestream.exe` herunterladen und ausführen.
2. Das Setup richtet Spotify (mit SpotX), Spicetify und die Homestream-Brücke ein.
3. **Windows Defender:** Falls der Echtzeitschutz SpotX blockiert, den Echtzeitschutz für die Installation kurz deaktivieren und danach wieder einschalten. Den Spotify-Ordner als Ausnahme eintragen, damit spätere Updates nicht blockiert werden.
4. Homestream startet danach im Infobereich (Tray). Über das Symbol öffnest du das Hauptfenster.
5. Beim ersten Start mit deinem Spotify-Konto anmelden.

### 2. Android-App

1. `Homestream.apk` auf dem Handy herunterladen.
2. Installation aus unbekannten Quellen für den Browser bzw. Dateimanager erlauben, wenn Android danach fragt.
3. App installieren und öffnen.

### 3. Handy koppeln

1. Handy und PC müssen beim ersten Koppeln **im selben WLAN** sein.
2. Im Hauptfenster am PC die Kopplung starten und in der App bestätigen.
3. Danach funktioniert die App auch unterwegs über Mobilfunk.

## Hinweise

- **PC-Lautsprecher:** Spotify spielt am PC weiter über das normale Ausgabegerät. Die Lautsprecher können optional automatisch stummgeschaltet werden.
- **PC ohne Lautsprecher (z. B. Mini-PC als Server):** Windows braucht ein aktives Ausgabegerät, sonst spielt Spotify nicht. Abhilfe: [VB-CABLE](https://vb-audio.com/Cable/) installieren und als Ausgabegerät wählen.
- **S/PDIF als stummer Ausgang** funktioniert nicht zuverlässig: Spotify stoppt, sobald am PC ein Video läuft.
- **Updates:** PC-Programm und App aktualisieren sich selbst. Die Homestream-Brücke wird nach Spotify-Updates automatisch neu eingespielt.

---

Privates Projekt für den Eigengebrauch. Nicht mit Spotify verbunden oder von Spotify unterstützt.
