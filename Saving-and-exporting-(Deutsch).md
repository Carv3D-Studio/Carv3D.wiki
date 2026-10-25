[English](Saving-and-exporting) · **Deutsch**

Was du speichern, was du exportieren und was du hineinholen kannst.

## Die kurze Regel

**Speichere das `.carv`-Projekt. Exportiere für alles andere.** Die `.carv`-Datei ist deine bearbeitbare Masterdatei. Netzexporte (STL, 3MF) sind nicht als Master gedacht; behalte die Projektdatei also auch nach dem Export.

## Projekte (`.carv`)

- **Datei → Projekt speichern** schreibt eine bearbeitbare `.carv`-Datei mit exakter Geometrie, Körpernamen, Farben, Skizzen, Pfaden, Konstruktionsebenen, Darstellungen und dem Druckerprofil. Dein Browser legt die Datei in seinem Download-Ordner ab.
- **Datei → Projekt öffnen …** öffnet eine `.carv`-Datei; das geht auch per Ziehen auf das Fenster. Das Öffnen ersetzt das aktuelle Dokument.
- Ältere Projektdateien lassen sich in neueren Versionen weiter öffnen. Ein Projekt aus einer neueren Version verlangt, die App zu aktualisieren.

## Automatische Sicherung

Carv3D sichert deine Arbeit automatisch im Speicher des Browsers. Nach einem Absturz oder einem versehentlich geschlossenen Tab fragt der nächste Start **Arbeit wiederherstellen?**, mit Uhrzeit und Zahl der Körper. **Wiederherstellen** macht dort weiter, **Neu beginnen** fängt von vorn an.

Diese Sicherung liegt nur in diesem Browser. Sie ersetzt **nicht**, das Projekt als Datei zu speichern. In einer frühen Beta lässt sich Datenverlust nicht ausschließen: Behalte bei wichtiger Arbeit `.carv`-Dateien und eine zusätzliche Kopie als STEP oder 3MF.

## Export

**Datei → Als STL exportieren …**, **Als 3MF exportieren …** und **Als STEP exportieren …** (und der Knopf **Export STL**) schreiben alle **sichtbaren** Körper. Ausgeblendete Körper werden nicht exportiert.

| Format | Wofür |
| --- | --- |
| **3MF** | Bevorzugt für aktuelle Slicer: Millimeter, Z oben, mit Farben und Körpernamen. Mehrfarbige Dateien tragen eine Farbe je Körper und je gefärbter Fläche. |
| **STL** | Das am weitesten verstandene Netzformat (binär, Z oben). |
| **STEP** | Exakte Volumengeometrie für andere CAD-Programme. Netzkörper lassen sich nicht als STEP exportieren. |

Farben in 3MF: Für Slicer derselben Familie (Bambu Studio, OrcaSlicer, Anycubic Slicer Next) schreibt die Datei zusätzlich die Filamentnummer je Objekt. Bestätigt wurde das Ergebnis am Bildschirm nur in Anycubic Slicer Next. Prüfe die Farben in deinem Slicer, bevor du mehrfarbig druckst. Einzelheiten: [Farben und Materialien](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/USER_MANUAL.de.md#8-farben-und-materialien).

## Import

**Datei → Modell importieren (STL, OBJ, 3MF, STEP, SVG, DXF) …**, oder ziehe eine Datei auf das Fenster.

| Format | Was du bekommst |
| --- | --- |
| **STEP** (`.step`, `.stp`) | Jeder Volumenkörper wird ein exakter Körper; Bohrungen und Rundungen bleiben glatt. Einheiten werden nach mm umgerechnet. Bis zu 50 Körper. |
| **STL**, **OBJ** | Ein geschlossenes Netz wird ein Körper, den du bohren, runden und verbinden kannst. Bis zu 60 000 Dreiecke je Bauteil. |
| **3MF** | Jedes Bauteil der Bauplatte wird ein eigener Körper mit Lage und Einheit. Gleiche Grenze. |
| **DXF** (ASCII) | Eine **Skizze** auf der Grundebene: Kreise, Ellipsen sowie Linien oder Bögen, die sich zu geschlossenen Umrissen verbinden. Formen in Formen werden Löcher. |
| **SVG** | Gefüllte Formen werden zu einem Körper extrudiert, 3 mm hoch und 60 mm breit, mittig auf dem Bett. |

Netze müssen geschlossen sein. Ein offenes oder fehlerhaftes Netz wird mit Hinweis abgelehnt; repariere es zuerst in deinem Slicer. Dichte Netze brauchen lange zum Einlesen.

## Nach der Beta-Zeit

Das Bearbeiten in der Beta ist befristet: **30 Tage ab dem ersten Start** (auf Anfrage verlängerbar), für persönlich eingeladene Frühtester bis einschließlich **31. März 2027**. Danach öffnet und speichert dein Build weiterhin Projekte und exportiert STEP, STL und 3MF. Die Bearbeitung wird nach einer Verlängerung, mit einer aktuellen Beta oder mit einer lizenzierten Version fortgesetzt.

## Mehr

[Dateien: Projekte, Import und Export](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/USER_MANUAL.de.md#13-dateien-projekte-import-und-export) im Handbuch · [Arbeitsablauf zum 3D-Druck](3D-printing-workflow-%28Deutsch%29) · [Problemlösung](Troubleshooting-%28Deutsch%29)
