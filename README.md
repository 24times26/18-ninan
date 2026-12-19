# 🔥 Ninan

**Tür 18** im App-Adventskalender [24times26](https://github.com/24times26/mng-overview) · Freitag, 18. Dezember 2026 · Art

> Knisterndes Lagerfeuer, das mit dem Einschlaf-Timer erlischt.

## MVP / PoC

- [x] Feuer als Shader oder Partikel
- [x] Knistern per WebAudio (Rauschen + zufällige Knacks)
- [x] Timer 10/20/30/60 Min, Glut erlischt langsam, Helligkeit dimmt
- [x] Wake Lock

**Fertig, wenn** Läuft 30 Min ruhig ohne Ruckeln und erlischt sanft.

## Optionale Ziel-Funktionen

- [x] Holz nachlegen per Tipp (Scheit fällt, Funkenflug, Feuer wird grösser)
- [x] Marshmallow-Minispiel (Höhe = Hitze, kann Feuer fangen, Bewertung)
- [ ] Kamin statt Lagerfeuer
- [x] Regen-Geräusch dazu (inkl. Tropfen, Zischen und Dampf)
- [x] Anfachen (Button oder nach oben wischen) und Stochern (ins Feuer tippen)

## Rahmen

- Eine einzelne `index.html`, kein Build-Schritt, läuft im Handy-Browser
- Daten nur lokal (localStorage oder URL), kein Login, kein eigener Server
- Max. 2h aktives Prompting · geschätzt 1h
- Technik: web
- Ähnlichster bekannter Titel: 60% Netflix «Fireplace for Your Home»

## Bauen

Den Inhalt von [`PROMPT.md`](PROMPT.md) in Claude, ChatGPT oder ein anderes Modell geben und das Ergebnis als `index.html` speichern.

## Log

- Modell(e): Vibe Code (mistral-large-4-0), umgesetzt auf Basis von PROMPT.md
- Aktive Prompting-Zeit: 1 Session
- Von Hand korrigiert: nein
- Bester Prompt: PROMPT.md unverändert
- Upgrade 19.12.: Optik neu (Nachthimmel, Bäume, Steinring, Glutbett, Holz mit Glutrissen, Funken, Rauch), Klang neu (Grollen + echtes Knacken), Aktionen
- Link: https://24times26.github.io/18-ninan/
