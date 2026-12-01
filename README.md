# 3D-Druck Kalkulator

Ein Preisrechner für 3D-Drucke, gedacht für kleine private Verkäufe unter Freunden. Läuft im Browser, auch auf dem Handy, ohne Installation.

## Was er kann
- **Slicer-Datei einlesen**: `.gcode`, `.bgcode`, `.gcode.3mf`. Funktioniert mit PrusaSlicer, OrcaSlicer, Bambu Studio, Cura, SuperSlicer, Creality Print, Elegoo/Anycubic Slicer, Simplify3D und ideaMaker. Alle Werte lassen sich auch von Hand eintragen.
- **Filament-Verwaltung**: Preis pro Spule, Restmenge, Verbrauch abbuchen, Lagerwert.
- **Drucker-Verwaltung**: Vorlagen mit ca.-Werten für Stromverbrauch und Preis, Abschreibung und Wartung pro Stunde.
- **Alle Kostenfaktoren**: Material und Ausschuss, Strom (Druck, Aufheizen, Trocknen), Verschleiß, Fehldruck-Risiko, Arbeitszeit, Extras, Verpackung, Versand, Zahlungsgebühren, Aufschlag, Rundung, Preis pro Stück.
- **Preisstufen**: Selbstkosten, Freundschaftspreis, normaler Verkauf.
- **Text für WhatsApp** mit einem Klick kopieren, Verlauf, Backup.

Alle Daten bleiben im Browser des jeweiligen Geräts (localStorage).

## Benutzen
`index.html` im Browser öffnen, oder über GitHub Pages veröffentlichen.
