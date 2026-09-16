# Doomsday Radio Deck (Archiv)

Interaktiver Audioplayer und Radio-Deck für das Archiv und die Musik aus der Welt von Doomsday Radio.

Die Oberfläche bietet:
- Oszilloskop- und Wellenformanzeige auf CRT-Bildschirm (Canvas mit Audio-Visualisierung)
- Physische Transport-Steuerung (Play/Pause, Vor/Zurück, Seekbar, Volume-Drehregler)
- Hardware-Schalter für Shuffle, Repeat und Display
- Now-Playing-Anzeige mit Cover-Art, Zonen-Metadaten und LED-Kette
- Playlist-Deck mit synchronisierten Timed Lyrics und Track-Beschreibungen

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
