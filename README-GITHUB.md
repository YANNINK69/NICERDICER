# Motivwürfel – Veröffentlichung mit GitHub Pages

Diese Dateien sind die fertige Web-App. Die vorhandenen Motive, das Layout und die Favoriten-Funktion in `index.html` bleiben erhalten. `sw.js` stellt den Offline-Cache bereit.

## 1. GitHub-Repository anlegen

1. Bei https://github.com anmelden.
2. Oben rechts auf **+** → **New repository** klicken.
3. Als Repository-Namen zum Beispiel `motivwuerfel` eintragen.
4. **Public** auswählen und **Create repository** anklicken.

## 2. Dateien hochladen

1. Im neuen Repository **Add file** → **Upload files** wählen.
2. Alle sechs App-Dateien aus diesem Paket direkt hochladen:
   - `index.html`
   - `manifest.webmanifest`
   - `sw.js`
   - `icon-192.png`
   - `icon-512.png`
   - `apple-touch-icon.png`
3. Wichtig: Die Dateien müssen direkt im Hauptverzeichnis des Repositorys liegen – nicht in einem zusätzlichen Unterordner.
4. Unten **Commit changes** anklicken.

## 3. GitHub Pages einschalten

1. Im Repository **Settings** öffnen.
2. Links unter **Code and automation** → **Pages** öffnen.
3. Bei **Build and deployment** als Source **Deploy from a branch** auswählen.
4. Branch **main** und Ordner **/(root)** einstellen.
5. **Save** anklicken.
6. Warten, bis GitHub die Seite veröffentlicht hat. Die Adresse lautet normalerweise:
   `https://DEIN-GITHUB-NAME.github.io/motivwuerfel/`

## 4. Auf dem iPhone installieren

1. Die veröffentlichte Adresse in **Safari** öffnen.
2. Auf das Teilen-Symbol tippen.
3. **Zum Home-Bildschirm** wählen.
4. Namen bestätigen und **Hinzufügen** tippen.

Danach lässt sich der Motivwürfel über das Icon wie eine App starten. Die App muss mindestens einmal online geladen worden sein, damit die Offline-Dateien im Cache liegen. Google Fonts werden beim ersten Online-Aufruf geladen und – sofern der Browser sie erfolgreich zwischenspeichert – ebenfalls offline verfügbar.

## 5. Spätere Änderungen veröffentlichen

Die bearbeiteten Dateien erneut ins Repository hochladen und die vorhandenen Dateien ersetzen. Wenn du `index.html`, Manifest oder Icons änderst, erhöhe zusätzlich in `sw.js` die Cache-Version, zum Beispiel von `motivwuerfel-v2` auf `motivwuerfel-v3`. Danach die Änderungen committen. Beim nächsten Online-Aufruf lädt die App den neuen Stand.

## Hinweise

- GitHub Pages benötigt HTTPS; das wird automatisch bereitgestellt.
- Favoriten werden lokal im Browser über `localStorage` gespeichert. Sie werden nicht automatisch zwischen Geräten synchronisiert.
- Die App ist eine PWA (Progressive Web App), keine native App aus dem App Store.
