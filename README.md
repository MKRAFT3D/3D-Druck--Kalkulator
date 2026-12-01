# 3D-Druck Kalkulator

Ein Preisrechner für 3D-Drucke, gedacht für kleine private Verkäufe unter Freunden. Läuft im Browser, auch auf dem Handy, ohne Installation.

## Was er kann
- **Schnell-Schätzung**: Größe antippen oder Gramm und Zeit eintippen, und du hast in Sekunden drei Preise (Selbstkosten, Freunde, Verkauf).
- **Slicer-Datei einlesen**: `.gcode`, `.bgcode`, `.gcode.3mf`. Funktioniert mit PrusaSlicer, OrcaSlicer, Bambu Studio, Cura, SuperSlicer, Creality Print, Elegoo/Anycubic Slicer, Simplify3D und ideaMaker. Alle Werte lassen sich auch von Hand eintragen.
- **Filament-Verwaltung**: Preis pro Spule, Restmenge, Verbrauch abbuchen, Lagerwert.
- **Drucker-Verwaltung**: Suche in fast 100 Druckermodellen mit ca.-Werten für Stromverbrauch und Preis, Abschreibung und Wartung pro Stunde.
- **Material-Vorlagen**: Über 60 Filamente. Technische Filamente (ABS, ASA, PA, PC) rechnen automatisch mehr Strom ein, Carbon/Glasfaser mehr Düsenverschleiß.
- **Alle Kostenfaktoren**: Material und Ausschuss, Strom (Druck, Aufheizen, Trocknen), Verschleiß, Fehldruck-Risiko, Arbeitszeit, Extras, Verpackung, Versand, Zahlungsgebühren, Aufschlag, Rundung, Preis pro Stück.
- **Preisstufen**: Selbstkosten, Freundschaftspreis, normaler Verkauf.
- **WhatsApp-Nachricht** schön formatiert (fett, Emojis) mit Vorschau, direkt über das Teilen-Menü verschicken. Dazu Verlauf und Backup.

Alle Daten bleiben im Browser des jeweiligen Geräts (localStorage). Auf dem iPhone am besten über Safari → Teilen → „Zum Home-Bildschirm“ hinzufügen, dann läuft der Kalkulator wie eine App und die Daten bleiben erhalten.

## Benutzen
`index.html` im Browser öffnen, oder über GitHub Pages veröffentlichen.
