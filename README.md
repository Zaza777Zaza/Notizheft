# Notizheft

Handschriftliche Notiz-App fürs Surface (PWA). Alles wird lokal im Browser gespeichert, nichts geht in eine Cloud.

## Auf GitHub Pages bringen

```bash
git init
git add .
git commit -m "Notizheft v1"
git branch -M main
git remote add origin https://github.com/Zaza777Zaza/Notizheft.git
git push -u origin main
```

Auf GitHub: **Settings → Pages → Source: Deploy from a branch → main / (root)**.
Die App läuft dann unter `https://Zaza777Zaza.github.io/Notizheft/`.

## Auf dem Surface installieren

1. Die URL in **Edge** öffnen.
2. In der Adressleiste auf das App-Symbol klicken (oder **⋯ → Apps → Diese Website als App installieren**).
3. Fertig: Die App startet in einem eigenen Fenster, hat ein Taskleisten-Symbol und funktioniert offline.

## Update einspielen

Neue `index.html` committen und pushen. Wenn du `sw.js` änderst, erhöhe dort `notizheft-v1` → `notizheft-v2`.

## Bedienung

| Aktion | So geht's |
|---|---|
| Schreiben | Stift (Finger scrollt, Handballen wird ignoriert) |
| Radieren | Radier-Ende vom Surface Pen oder Werkzeug „Radierer“ (ganze Striche / genau) |
| Zoomen | Zwei Finger, Strg + Mausrad oder Strg + / Strg − / Strg 0 |
| Rückgängig | Zwei-Finger-Tipp, Strg+Z, Strg+Y |
| Lasso | Seitentaste am Stift gedrückt halten oder Werkzeug „Lasso“. Mit Auswahl ändern Farben und Strichstärken oben in der Leiste direkt die Auswahl. Einkreisen → verschieben, Punkt unten rechts skaliert, Menü: Kopieren / Ausschneiden / Duplizieren / Löschen / Farbe |
| Seiten | Seitenleiste: drehen, Papier ändern, duplizieren, verschieben (Griff ziehen), löschen |
| Formen | Linie, Kurve, Rechteck, Dreieck, Kreis oder Ellipse zeichnen und den Stift kurz halten → wird sauber; weiterziehen ändert die Größe |
| Import | „PDFs importieren“: mehrere PDFs oder eine ZIP voller PDFs auf einmal, oder einfach in die Bibliothek ziehen. Goodnotes: vorher als PDF exportieren. Handschrift aus Goodnotes-PDFs wird automatisch zu bearbeitbaren Strichen (abschaltbar in der Bibliothek unter ⋯) |
| Suche | Strg+F: Textfelder und importierte PDFs |
| Werkzeuge | P Stift · H Marker · E Radierer · L Lasso · T Text |

Ordner-Sicherung (Edge/Chrome): Bibliothek → **⋯ → Automatisch in Ordner sichern …** – jedes Notizbuch landet als `.notizheft.json` (PDF-Seiten unter `bilder/`) im gewählten Ordner und wird bei jeder Änderung aktualisiert. Wiederherstellen: **⋯ → Aus Ordner wiederherstellen …**

PDF-Spiegel fürs Handy: Zusätzlich landet jedes Notizbuch als PDF im Unterordner `PDF\` (beim Verlassen eines Notizbuchs, beim Schließen der App und spätestens 2 Minuten nach der letzten Änderung). Liegt der Sicherungsordner in OneDrive, kann man die PDFs in der OneDrive-App am Handy lesen, ohne dass sie Speicher belegen.

Backup: in der Bibliothek über **⋯ → Backup exportieren** (JSON-Datei mit allem, inkl. PDFs).
