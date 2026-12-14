# Homestream

**Musik und Podcasts vom eigenen PC aufs Handy streamen – im WLAN und unterwegs.**

Homestream besteht aus zwei Teilen:

- **PC-Programm (Windows 11):** steuert einen Musik-Client am PC im Hintergrund und streamt nur dessen Ton ans Handy, ohne Systemtöne.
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
- Der Musik-Client läuft unsichtbar im Hintergrund, startet bei Bedarf und beendet sich nach Leerlauf (Standard: 30 Minuten)
- Mehrere Profile: je eigene Client-Instanz mit eigenem Konto, laufen unabhängig parallel
- App: Player, Bibliothek, Suche, Suche in der aktuellen Playlist und in Listen
- Auto-Update für PC-Programm und App

## Voraussetzungen

- Windows-11-PC, der während der Nutzung eingeschaltet ist
- Router mit aktiviertem UPnP (nur für die Nutzung unterwegs nötig)
- Android-Handy
- Ein Konto beim Musikdienst pro Profil

## Installation

### 1. PC-Programm

1. `Homestream.exe` herunterladen und ausführen.
2. Das Setup richtet den Musik-Client und die Homestream-Brücke ein.
3. **Windows Defender:** Falls der Echtzeitschutz Teile des Setups blockiert, den Echtzeitschutz für die Installation kurz deaktivieren und danach wieder einschalten. Den Ordner des Musik-Clients als Ausnahme eintragen, damit spätere Updates nicht blockiert werden.
4. Homestream startet danach im Infobereich (Tray). Über das Symbol öffnest du das Hauptfenster.
5. Beim ersten Start mit deinem Konto beim Musikdienst anmelden.

### 2. Android-App

1. `Homestream.apk` auf dem Handy herunterladen.
2. Installation aus unbekannten Quellen für den Browser bzw. Dateimanager erlauben, wenn Android danach fragt.
3. App installieren und öffnen.

### 3. Handy koppeln

1. Handy und PC müssen beim ersten Koppeln **im selben WLAN** sein.
2. Im Hauptfenster am PC die Kopplung starten und in der App bestätigen.
3. Danach funktioniert die App auch unterwegs über Mobilfunk.

## Hinweise

- **PC-Lautsprecher:** Der Musik-Client spielt am PC weiter über das normale Ausgabegerät. Die Lautsprecher können optional automatisch stummgeschaltet werden.
- **PC ohne Lautsprecher (z. B. Mini-PC als Server):** Windows braucht ein aktives Ausgabegerät, sonst spielt der Musik-Client nicht. Abhilfe: [VB-CABLE](https://vb-audio.com/Cable/) installieren und als Ausgabegerät wählen.
- **S/PDIF als stummer Ausgang** funktioniert nicht zuverlässig: Die Wiedergabe stoppt, sobald am PC ein Video läuft.
- **Updates:** PC-Programm und App aktualisieren sich selbst. Die Homestream-Brücke wird nach Updates des Musik-Clients automatisch neu eingespielt.

---

Privates Projekt für den Eigengebrauch. Steht in keiner Verbindung zu Anbietern von Musikdiensten.
