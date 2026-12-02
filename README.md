# 3D-Druck Kalkulator

Ein Preisrechner für 3D-Drucke, gedacht für kleine private Verkäufe unter Freunden. Läuft im Browser auf Handy, Tablet und PC, ohne Installation.

**Direkt benutzen:** https://mkraft3d.github.io/3D-Druck-Kalkulator/

## Was er kann
- **Schnell-Schätzung**: Größe antippen oder Gramm und Zeit eintippen, und du hast in Sekunden drei Preise (Selbstkosten, Freunde, Verkauf).
- **Genaue Kalkulation**: Gramm und Druckzeit aus dem Slicer abtippen, fertig. Eine Datei braucht es dafür nicht.
- **Slicer-Datei (optional)**: Wer mag, lädt die `.gcode`-, `.bgcode`- oder `.gcode.3mf`-Datei, dann wird alles automatisch eingetragen. Funktioniert mit PrusaSlicer, OrcaSlicer, Bambu Studio, Cura, SuperSlicer, Creality Print, Elegoo/Anycubic/QIDI Slicer, Simplify3D und ideaMaker.
- **Filament-Verwaltung**: Preis pro Spule, Restmenge, Verbrauch abbuchen, Lagerwert.
- **Drucker-Verwaltung**: Suche in über 130 Druckermodellen mit ca.-Werten für Stromverbrauch und Preis, Abschreibung und Wartung pro Stunde.
- **Material-Vorlagen**: Über 60 Filamente. Technische Filamente (ABS, ASA, PA, PC) rechnen automatisch mehr Strom ein, Carbon/Glasfaser mehr Düsenverschleiß.
- **Alle Kostenfaktoren**: Material und Ausschuss, Strom (Druck, Aufheizen, Trocknen), Verschleiß, Fehldruck-Risiko, Arbeitszeit, Extras, Verpackung, Versand, Zahlungsgebühren, Aufschlag, Rundung, Preis pro Stück.
- **WhatsApp-Nachricht** schön formatiert (fett, Emojis) mit Vorschau, direkt über das Teilen-Menü verschicken.
- **Hilfe**: Willkommens-Nachricht, Checkliste „Erste Schritte“ und eine ausführliche Anleitung.

## Wo sind die Daten?
Alle Daten bleiben **nur auf dem jeweiligen Gerät**, im Browser (localStorage). Nichts wird ins Internet geschickt.

- **Handy:** Am besten als App auf den Home-Bildschirm legen (iPhone: Safari → Teilen → „Zum Home-Bildschirm“). Dann bleiben die Daten sicher erhalten.
- **PC:** Die Daten gehören zum Browser, mit dem man die Seite öffnet. Ein anderer Browser oder ein Inkognito-Fenster startet leer.
- **Mitnehmen (Handy ↔ PC):** Unter „Mehr“ → **Alle Daten exportieren** entsteht eine Datei. Die auf dem anderen Gerät unter „Mehr“ → **Daten importieren** öffnen, dann wählen: hinzufügen oder ersetzen.
