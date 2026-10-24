[English](3D-printing-workflow) · **Deutsch**

Vom fertigen Modell zum guten Druck. Carv3D prüft das Modell gegen **deinen** Drucker, stelle ihn also zuerst ein.

## 1. Carv3D deinen Drucker sagen

**Maker → Mein Drucker …** speichert den Drucker im Projekt: **Drucker** (Profile gängiger Hersteller oder **Eigener Drucker**), **Material** (PLA, PETG, ABS, ASA, TPU 95A, PA6, PA12, PC, PLA-CF, PETG-CF oder eigenes), Druckbett Breite und Tiefe, maximale Höhe, Düse, Schichthöhe, **Schrumpfung** und **Passungszugabe**.

- Die **Passungszugabe** ist zusätzliches Spiel für Löcher. 0,2 mm passt meist.
- Die **Schrumpfung** macht Löcher größer. Im Zweifel 0 lassen; sie ist ein Erfahrungswert, keine Herstellerangabe.

![Der Dialog Mein Drucker](https://raw.githubusercontent.com/Carv3D-Studio/Carv3D/main/docs/media/manual-printer.de.webp)

## 2. Für den Drucker konstruieren

- Setze funktionale Details mit dem Werkzeug **Maker-Bohrung** (**Umschalt + H**): Schraubenbohrungen, Senkungen, Taschen für Gewindeeinsätze, Mutter- und Magnet-Taschen und echte Innengewinde. Maße kommen aus Hardware-Tabellen und deinem Druckerprofil.
- Gewindeeinsätze (Heat-Set) sind unterhalb von M6 meist zuverlässiger als gedruckte Gewinde; ein modelliertes Gewinde beginnt bei M6.
- Nutze **Formschräge** und gerundete Kanten, wo sie dem Druck helfen. Nutze **Maker → Generatoren …** für eine Box mit Deckel, die ohne Stützen druckt.

## 3. Druckbarkeit prüfen

**Maker → Druckbarkeit prüfen …** prüft alle Körper gegen dein Profil und erklärt jeden Befund in Alltagssprache, oft mit einem Knopf **Beheben**:

- Das Teil passt auf das **Bett** und ragt nicht darunter.
- Das Teil **schwebt** nicht über dem Bett.
- **Wände** sind nicht dünner, als deine Düse drucken kann.
- **Überhänge** und **Brücken** werden gemeldet.

![Ein Befund im Dialog Druckbarkeit: Das T-förmige Teil hat Überhänge unter seiner Platte](https://raw.githubusercontent.com/Carv3D-Studio/Carv3D/main/docs/media/manual-check.de.webp)

## 4. Vorschau und Ausrichtung

**Maker → Druckvorschau …** zeigt das Teil, wie es gedruckt würde. Der Regler **Schicht** läuft durch die Schichten, **Überhänge zeigen** färbt Problemstellen, und eine Zeile darunter nennt das geschätzte Filamentgewicht und die Filamentlänge, den Überhangsanteil und die Zahl der Brücken. **Beste Ausrichtung** dreht die Teile so, dass möglichst wenig Stützmaterial nötig ist.

![Die Leiste der Druckvorschau: Schichtregler, rot markierte Überhänge, Filamentschätzung und Slicer-Wahl](https://raw.githubusercontent.com/Carv3D-Studio/Carv3D/main/docs/media/manual-preview.de.webp)

**Teil zu groß fürs Bett?** **Maker → Körper teilen …** schneidet es in zwei Teile, auf Wunsch mit Passstiften, die Spiel bekommen, damit sie gedruckt zusammenpassen. [Körper teilen](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/USER_MANUAL.de.md#515-körper-teilen-mit-passstiften)

## 5. An den Slicer übergeben

Wähle in der Druckvorschau einen Slicer und drücke **In Slicer öffnen**. Die Teile gehen als 3MF an PrusaSlicer, OrcaSlicer, Bambu Studio oder Anycubic Slicer Next. **Nur als Datei speichern** speichert stattdessen die 3MF. Die Datei bleibt auf deinem eigenen Rechner.

Die Übergabe braucht das Startskript des Beta-Pakets (lass dessen Fenster offen). Öffnet sich der Slicer nicht, speichert Carv3D die Datei: Ziehe sie in den Slicer oder öffne sie dort. Du kannst jederzeit auch selbst **Datei → Als 3MF exportieren …** oder **Als STL exportieren …** nutzen. Siehe [Speichern und Exportieren](Saving-and-exporting-%28Deutsch%29).

## 6. Mehrfarbdruck

**Farben & Materialien …** (Menü Ansicht) öffnet die Farbbibliothek und die **Druckfarben (Plan)**: Körper und gefärbte Flächen nach Farbe gruppiert, mit geschätztem Volumen und Filament in Gramm je Farbe. Ein Mehrfarbdrucker lädt je Farbe ein Filament; ohne ein solches System ist die Farbe nur Darstellung. Die Oberflächenwahl (matt, glänzend, Metall, Seide, durchscheinend) ändert nur das Aussehen am Bildschirm. **Gedruckt wird die Farbe.**

## Passungen zum Funktionieren bringen

1. Drucke ein kleines Testteil mit den Löchern, Taschen oder Gewinden, die du brauchst.
2. Klemmen Schrauben oder wackeln sie, ändere die **Passungszugabe** in **Mein Drucker** und drucke noch einmal.
3. Drucke ein Gewinde testweise, bevor du dich darauf verlässt.

## Handbuch

[Druck vorbereiten](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/USER_MANUAL.de.md#12-druck-vorbereiten) · [Mein Drucker](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/USER_MANUAL.de.md#121-mein-drucker) · [Druckbarkeit prüfen](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/USER_MANUAL.de.md#122-druckbarkeit-prüfen) · [Druckvorschau und Ausrichtung](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/USER_MANUAL.de.md#123-druckvorschau-und-ausrichtung) · [Übergabe an den Slicer](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/USER_MANUAL.de.md#124-übergabe-an-den-slicer)
