# Doomsday Radio Deck (Archiv)

## Die Doomsday-Welt

**Doomsday Radio ist eine Sendestation aus dem Jahr 2222** — Radio, Geschichten
und Signale aus einer Zukunft, die noch verhindert werden kann. Ein unabhängiges
Online-Radio als zusammenhängende Welt: automatisierte Sendungen, Musik,
Hörspiele, Spiele und Werkzeuge. Jede Komponente ist ein eigener Sender im
Netzwerk — dieser Service ist einer davon.

```text
SOURCE MATERIAL  --->  PRODUCTION  --->  TRANSMISSION  --->  YOU
      lore            services          radio/CDN         [::]
```

`NO SIGNAL IS EVER TRULY LOST // EST. 2222`

## Archivdeck

Interaktiver MP3-Player und Radio-Deck für die Musik aus der Welt von Doomsday
Radio. Die Oberfläche bietet Oszilloskop- und Wellenformanzeige, Hardware-
Transportsteuerung, Shuffle/Repeat, Cover-Art und synchronisierte Lyrics. Die
EPUB-Bibliothek ist in das separate Repository `doomsdayradio/bibliothek`
ausgelagert.

## Lokal starten

Die Anwendung lädt die Playlist per `fetch()` und muss über einen lokalen Webserver geöffnet werden:

```bash
python3 -m http.server 8000
```

Anschließend ist das Radio Deck unter <http://localhost:8000> erreichbar.

## Inhalte pflegen

- `mp3/playlist.json` enthält die Liste aller Tracks, Metadaten, Beschreibungen und Lyrics (auch `lyrics_timed`).
- `mp3/` enthält die lokalen MP3-Audiodateien.
- `assets/` enthält grafische Komponenten und Sprites (Logo, Chimaeren-Sprite, Texturen).
- `logbuch/` enthält Transkripte und Episodentexte (z. B. `folge-01-funktionstest.md`).

## Projektstruktur

```text
index.html    Einstiegspunkt der Web-App (Radio Deck & Audiosteuerung)
design-system.css  zentral ausgelieferte Doomsday-Radio-Designausgabe
assets/       Bilder und Texturen
mp3/          MP3-Dateien und playlist.json
logbuch/      Transkripte und Episoden-Skripte
```
