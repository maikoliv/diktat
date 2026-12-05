# Mein Diktat

Diktate mit der eigenen Stimme aufnehmen und auf iPad/iPhone abspielen – als offlinefähige Web-App (PWA).

## So funktioniert es

1. **Lehrkraft:** Die App in Safari öffnen und über *Teilen → Zum Home-Bildschirm* installieren. Unter „Diktat erstellen“ jeden Satz einzeln aufnehmen. Alles wird automatisch auf dem Gerät gespeichert.
2. **Verteilen:** Auf „Diktat teilen“ tippen, die Datei per AirDrop an die Schüler-iPads schicken und dort in der Dateien-App speichern.
3. **Schüler:** Die App ebenfalls installieren, dann unter „Diktat abspielen“ → „Diktat-Datei öffnen“ die Datei auswählen.

Die Aufnahmen verlassen das Gerät nie: Der Webserver liefert nur die App-Dateien aus.

## Dateien

- `index.html` – die komplette App
- `manifest.webmanifest` – App-Name, Icon, Vollbild
- `sw.js` – Service Worker für den Offline-Betrieb
- `icons/` – App-Icons

## Lokal testen

```bash
python3 -m http.server 8765
```

Danach http://localhost:8765 öffnen. Mikrofon und Service Worker funktionieren nur auf `localhost` oder über HTTPS.

## Veröffentlichen (GitHub Pages)

Unter *Settings → Pages*: Source „Deploy from a branch“, Branch `main`, Ordner `/ (root)`.

**Updates:** Nach Änderungen in `sw.js` die `VERSION` hochzählen (z. B. `v2`), damit installierte Apps die neue Version laden.
