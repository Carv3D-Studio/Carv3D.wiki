[English](Getting-started) · **Deutsch**

Deine ersten 15 Minuten mit Carv3D: Drucker einstellen, einen Körper anlegen, ihn verändern, prüfen und zum Slicer bringen. Vorkenntnisse im Modellieren brauchst du nicht.

## Bevor du anfängst

Carv3D ist in einer **privaten frühen Beta**. Ausgewählte Tester bekommen ein Paket mit Startskript; Carv3D läuft dann in deinem Webbrowser. Es gibt noch keinen Installer und keinen öffentlichen Test-Download. Du kannst dich [auf der Website bewerben](https://carv3d.de/Beta.html#beta) und sofort eine eingeschränkte Version ausprobieren: siehe [Live-Demo](Live-demo-%28Deutsch%29).

Die Beta ist **30 Tage ab dem ersten Start kostenlos**, mit vollem Funktionsumfang einschließlich Speichern und Export. Persönlich eingeladene Frühtester können bis einschließlich **31. März 2027** modellieren. Endet dein Zeitraum, bleiben Öffnen, Speichern und Exportieren verfügbar; die verbleibenden Tage zeigt **Hilfe → Über Carv3D …**.

## Die ersten 15 Minuten

![Der Arbeitsbereich von Carv3D mit gewählter Fläche, Kontextleiste und Auswahl-Feld](https://raw.githubusercontent.com/Carv3D-Studio/Carv3D/main/docs/media/showcase-2-face-color.de.png)

1. **Mach die geführte Tour.** **Hilfe → Einführung …** führt dich in etwa 15 Minuten durch den Bau einer Getränkedose: Jeder Schritt markiert, was du anklicken sollst, und wartet auf die richtige Eingabe. Geht etwas schief, stellt **Schritt neu starten** den letzten sicheren Stand wieder her.
2. **Stelle deinen Drucker ein.** Öffne **Maker → Mein Drucker …** und trage Druckbett, Düse und Passungszugabe ein. Löcher, Wandprüfung und das Bettraster nutzen diese Werte.
3. **Lege einen Körper an.** **Datei → Neuer Quader** erzeugt einen Quader 50 × 50 × 15 mm auf dem Bett. Doppelklicke ihn und tippe mit **Größe ändern** exakte Breite, Höhe und Tiefe in Millimetern ein.
4. **Ziehe eine Fläche.** Klicke eine ebene Fläche an. Ein orangefarbener Pfeil erscheint. Ziehe ihn, oder tippe einfach eine Zahl und drücke **Enter**: Positiv fügt Material hinzu, negativ nimmt es weg.
5. **Runde eine Kante.** Klicke eine Kante an, wähle in der Leiste **Kante bearbeiten:** **Abrunden (Fillet)** und tippe einen Radius.
6. **Prüfe die Druckbarkeit.** **Maker → Druckbarkeit prüfen …** sagt dir in einfachen Worten, ob das Teil aufs Bett passt, schwebt, dünne Wände hat oder Stützen braucht.
7. **Speichern und exportieren.** **Datei → Projekt speichern** schreibt die bearbeitbare `.carv`-Datei. **Datei → Als 3MF exportieren …** schreibt das Modell für deinen Slicer.

## Das Fenster in 30 Sekunden

- **Menüleiste** (oben): Datei, Bearbeiten, Werkzeuge, Pfade, Maker, Ansicht, Hilfe, Erweiterungen, Einstellungen. Rechts daneben: der Name des Bauteils, der Schalter **Modell | Mesh**, Rückgängig und Wiederholen.
- **Werkzeugleiste** (links): die wichtigen Werkzeuge, gruppiert. Fahre über einen Gruppenknopf, dann klappt seine Liste auf.
- **Ansicht** (Mitte): Das Raster ist dein Druckbett; die Körper stehen darauf. Der Ansichtswürfel sitzt oben rechts.
- **Seitenleiste** (rechts): die Reiter **Verlauf**, **Körper** und **Eigenschaften** und das Feld **Auswahl** mit Farben und Knöpfen wie **Ziehen (Extrude)** und **Größe ändern**.
- **Werkzeugleiste unten:** erscheint, wenn ein Werkzeug Einstellungen braucht, mit **Fertig** oder **Abbrechen**.

Die Einheit ist Millimeter. X zeigt nach rechts, Y nach oben, Z auf dich zu.

## Wenn etwas nicht klappt

- **Rückgängig** (**Strg + Z**) bringt dich immer zum letzten guten Stand zurück.
- Ist eine Aktion nicht möglich, erscheint eine Meldung mit Grund und Hinweis. Abgedunkelte Aktionen in der Kontextleiste nennen den Grund, wenn du darauf zeigst.
- **Strg + K** öffnet die Befehlssuche: Tippe, was du tun willst.
- Mehr unter [Problemlösung](Troubleshooting-%28Deutsch%29).

## Üben

Das Handbuch führt den ganzen Film Schritt für Schritt vor: Sockel, Zapfen, Fase und Rundung, Schraubenbohrung auf einer schrägen Fläche, eine Flächenfarbe, Kante versetzen, Fläche teilen, eine Radius-Änderung, eine erzeugte Box mit Deckel und der 3MF-Export. Wenn du das selbst nachvollziehst, berührst du die meisten der neueren Werkzeuge: [Vom Quader zum druckfertigen Teil](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/USER_MANUAL.de.md#vom-quader-zum-druckfertigen-teil-der-film-schritt-für-schritt).

Vier vollständige Beispielprojekte stecken in **Hilfe → Benutzerhandbuch …**: ein Winkelhalter mit Senkbohrungen, ein Elektronikgehäuse mit Deckel, ein Drehknopf mit D-Achsaufnahme und ein M10-Bolzen mit Innengewinde.

## Weiter

- [Grundlagen des Modellierens](Modeling-basics-%28Deutsch%29): die Ideen hinter den Werkzeugen
- [Arbeitsablauf zum 3D-Druck](3D-printing-workflow-%28Deutsch%29): vom Modell zum Druck
- Handbuch: [Schnellstart](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/USER_MANUAL.de.md#1-schnellstart) · [Oberfläche und Navigation](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/USER_MANUAL.de.md#2-oberfläche-und-navigation) · [Lernwege](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/USER_MANUAL.de.md#16-lernwege-und-beispiele)
