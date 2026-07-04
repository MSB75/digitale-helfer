# Digitale Helfer – GitHub-Pages-Paket

Dieses Paket enthält alles, was für die Veröffentlichung als GitHub-Pages-Web-App benötigt wird.

## Enthaltene Dateien

- `index.html` – fertige Startseite
- `manifest.json` – Web-App-Konfiguration
- `service-worker.js` – einfache Offline-/Cache-Funktion
- `apple-touch-icon.png` – iPad-/iPhone-Appsymbol
- `icon-192.png` und `icon-512.png` – PWA-Icons
- `favicon-16.png` und `favicon-32.png` – Browser-Favicons
- `original-icon.png` – hochgeladenes Originalicon als Sicherung

## Veröffentlichung auf GitHub

1. Neues Repository bei GitHub erstellen, z. B. `digitale-helfer`.
2. Alle Dateien aus diesem Ordner in das Repository hochladen.
3. Die Startdatei muss exakt `index.html` heißen.
4. In GitHub öffnen: `Settings` → `Pages`.
5. Bei `Build and deployment` auswählen:
   - Source: `Deploy from a branch`
   - Branch: `main`
   - Folder: `/ (root)`
6. Speichern.

Die Seite ist anschließend unter folgender Adresse erreichbar:

`https://msb75.github.io/digitale-helfer/`

Falls das Repository anders heißt, ändert sich der letzte Teil der Adresse entsprechend.

## Auf dem iPad als App speichern

1. Die veröffentlichte Seite in Safari öffnen.
2. Teilen-Symbol antippen.
3. `Zum Home-Bildschirm` wählen.
4. Namen prüfen und hinzufügen.

Das Icon `apple-touch-icon.png` wird dann als Appsymbol verwendet.


Hinweis: Die Datei `.nojekyll` deaktiviert Jekyll, damit GitHub Pages die HTML-Datei unverändert ausliefert.
