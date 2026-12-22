# NierenKlar – Android-Hülle

Diese Android-Hülle lädt die vorhandene GitHub-Pages-Web-App, ohne deren HTML/CSS/JavaScript zu verändern.

## Einbau ins bestehende Repository

Kopiere den Inhalt dieses ZIP-Archivs in das Hauptverzeichnis des bestehenden Repositorys `Kalium-Phosphat-Checker` und lade die neuen Dateien/Ordner zu GitHub hoch. Die vorhandene `index.html`, `manifest.webmanifest` und Grafiken bleiben unverändert.

## APK bauen

1. Im GitHub-Repository den Reiter **Actions** öffnen.
2. Links **Android APK bauen** auswählen.
3. **Run workflow** anklicken und bestätigen.
4. Nach erfolgreichem Lauf unten bei **Artifacts** `NierenKlar-debug-APK` herunterladen.
5. ZIP-Datei entpacken; darin liegt `app-debug.apk`.

Die APK ist eine Debug-APK für die Installation auf dem eigenen Android-Gerät, keine veröffentlichungsfertige Play-Store-Version.

## Hinweise

- Die Oberfläche wird von der bestehenden GitHub-Pages-Adresse geladen.
- JavaScript und lokaler WebView-Speicher (localStorage) sind aktiviert.
- Die Fotoauswahl aus der Galerie ist vorgesehen. Die Fotoanalyse benötigt weiterhin Internet und einen gültigen Gemini-API-Key.
- Dieser erste APK-Schritt garantiert noch keinen vollständigen Offlinebetrieb. Dafür wäre zusätzlich ein Service Worker bzw. ein lokaler App-Cache nötig. Die bestehende Web-App bleibt in diesem ersten Schritt unverändert.
