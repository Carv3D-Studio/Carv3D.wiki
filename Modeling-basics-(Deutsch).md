[English](Modeling-basics) · **Deutsch**

Wie du in Carv3D denkst und arbeitest. Jeder Abschnitt ist kurz; das Handbuchkapitel dahinter ist verlinkt.

## Direktes Modellieren in einer Minute

Du arbeitest am Modell selbst. Wähle eine Fläche, eine Kante oder einen Körper, und die **Kontextleiste** oben in der Ansicht bietet die Aktionen an, die zur Auswahl passen. Einen genauen Wert kannst du jederzeit tippen: Fang einfach an, eine Zahl einzutippen; **Enter** bestätigt, **Esc** verwirft. Ein negativer Wert drückt in den Körper hinein, ein positiver zieht heraus. Einen Konstruktionsbaum, den man pflegen muss, gibt es nicht, und **Rückgängig** gilt für jeden Schritt.

| Du wählst | Typische Aktionen |
| --- | --- |
| eine Fläche | Skizzieren, Maker-Bohrung, Aushöhlen (Shell), Fläche versetzen, Fläche löschen, Formschräge, Fläche teilen, Ausrichten |
| eine Kante | Abrunden (Fillet), Abschrägen (Fase), Rundung mit Verlauf, Ungleiche Fase, Kante versetzen |
| einen Körper | Skalieren, Spiegeln, Lineares Muster, Muster entlang Pfad, Ausrichten, Körper teilen, Duplizieren |
| mehrere Körper | Verbinden, Abziehen, Schnittmenge, Duplizieren, Löschen |

Das **Auswahlrad** (**Q** halten) bietet dieselben Aktionen am Mauszeiger an. Einzelheiten: [Kontextleiste und Auswahlrad](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/USER_MANUAL.de.md#26-kontextleiste-und-auswahlrad).

## Mit einer Form anfangen

**Neuer Quader** (**R**), **Neuer Zylinder** (**C**), Kugel, Ellipsoid, Kegel und Ring stehen in der Werkzeugleiste. Neue Körper entstehen am Ursprung auf dem Druckbett; verschiebe sie gleich, wenn sie einen anderen Körper überlappen. Exakte Maße stellst du mit einem Doppelklick auf den Körper und **Größe ändern** ein. Eine Vase, ein Becher oder eine Kuppel entsteht mit **Drehkörper zeichnen**. Mehr: [Körper anlegen](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/USER_MANUAL.de.md#3-körper-anlegen).

## Ziehen und drücken

Klicke eine ebene Fläche an, ziehe den orangefarbenen Pfeil oder tippe einen Weg. Das ist das Hauptwerkzeug: Es fügt Material hinzu und nimmt es weg, auch an Körpern mit Rundungen, Fasen und schrägen Wänden. Runde Flächen (Bohrungswände, Zapfen, Rundungen) ändern stattdessen ihren **Radius**; der Pfeil zeigt R und Ø beim Ziehen. Siehe [Flächen ziehen und drücken](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/USER_MANUAL.de.md#51-flächen-ziehen-und-drücken) und [Radius runder Flächen ändern](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/USER_MANUAL.de.md#52-radius-runder-flächen-ändern).

![Ziehen am Pfeil einer runden Fläche: Radius und Durchmesser stehen im Bild](https://raw.githubusercontent.com/Carv3D-Studio/Carv3D/main/docs/media/showcase-5-round-drag.de.png)

## Skizzieren, dann extrudieren

Eine Skizze ist eine flache Zeichnung auf einer Ebene oder einer ebenen Fläche. Geschlossene Formen werden zu Profilen. Wähle eine ebene Fläche, drücke **S** (oder die **Leertaste**), wähle ein Werkzeug wie **Kreis** (**C**) oder **Rechteck** (**R**), tippe Maße und **Extrudiere** dann (**E**). Carv3D entscheidet, ob das Ergebnis ein **neuer Körper**, eine **Vereinigung** (Herausziehen aus einem Körper) oder ein **Ausschnitt** (Hineindrücken) ist. Eine Form in einer anderen Form wird automatisch zum Loch. In der Beta wird das Profil zunächst 20 mm herausgezogen, und ein getippter Wert wird dazu addiert: Tippe −4, um bei 16 mm zu enden. Siehe [Skizzen](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/USER_MANUAL.de.md#4-skizzen).

![Eine Skizze auf der Oberseite: links die Zeichenwerkzeuge, unten die Skizzenleiste](https://raw.githubusercontent.com/Carv3D-Studio/Carv3D/main/docs/media/manual-sketch.de.webp)

## Kanten, Wände und Details

- **Abrunden (Fillet)** und **Abschrägen (Fase)**: Klicke eine Kante an (**Umschalt + Klick** nimmt weitere hinzu), ziehe den Pfeil oder tippe den Wert. Es gibt auch eine **Rundung mit Verlauf** und eine **Ungleiche Fase**. [Kanten runden und fasen](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/USER_MANUAL.de.md#53-kanten-runden-und-fasen)
- **Aushöhlen (Shell)** (**H**): höhlt einen Körper mit gleichmäßiger Wand aus. Gewählte Flächen bleiben offen. [Aushöhlen](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/USER_MANUAL.de.md#54-aushöhlen)
- **Kante versetzen** und **Fläche teilen** erzeugen neue Flächen, die du hochziehen oder eindrücken kannst: ein Zapfen, der ein paar Millimeter vom Rand beginnt, eine Vertiefung mit Rand, eine Rippe. [Kante versetzen](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/USER_MANUAL.de.md#56-kante-versetzen) · [Fläche teilen](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/USER_MANUAL.de.md#57-fläche-teilen)
- **Formschräge** neigt Wände für leichteres Entformen und weniger Stützen. **Fläche löschen** entfernt eine Bohrung, einen Zapfen, eine Rundung oder eine gerade Fase und heilt den Körper.

## Verbinden und wiederholen

**Vereinigen** (**Strg + U**), **Subtrahieren** (**Strg + B**) und **Schnittmenge** (**Strg + I**) arbeiten mit Körpern, die sich überlappen: Wähle den Körper, der sich ändern soll, starte das Werkzeug und klicke den zweiten Körper an. **Lineares Muster**, **Kreismuster** und **Muster entlang Pfad** vervielfältigen einen Körper. **Verschieben** (**G**), **Drehen** (**Umschalt + R**), **Skalieren**, **Spiegeln** (**Umschalt + M**) und **Ausrichten** platzieren Körper. Siehe [Körper bearbeiten](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/USER_MANUAL.de.md#5-körper-bearbeiten).

## Pfade, Sweep, Loft, Drehen

Das Menü **Pfade** enthält sechs Werkzeuge: einen 3D-Pfad zeichnen, ein Profil entlang davon ziehen (Rohre, Griffe, Schienen), eine Skizze drehen (Ringe, Knöpfe, Räder), zwischen zwei bis vier Skizzen loften, einen Körper entlang eines Pfads vervielfältigen und Federn erzeugen. [Pfade, Sweep, Loft und Drehen](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/USER_MANUAL.de.md#6-pfade-sweep-loft-und-drehen)

## Bohrungen, Taschen und Gewinde

Das Werkzeug **Maker-Bohrung** (**Umschalt + H**) setzt Schraubenbohrungen, Senkungen, Taschen für Gewindeeinsätze, Mutter-Taschen, Magnet-Taschen und echte Innengewinde (ab M6) auf ebene, schräge und gekrümmte Flächen. Maße und Spiel kommen aus Hardware-Tabellen und deinem Druckerprofil. [Befestigen](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/USER_MANUAL.de.md#7-befestigen-bohrungen-taschen-und-gewinde)

![Eine selbstschneidende M5-Bohrung auf einer schrägen Fläche: Die Vorschau steht senkrecht zur Fläche](https://raw.githubusercontent.com/Carv3D-Studio/Carv3D/main/docs/media/showcase-1-slanted-hole.de.png)

## Farben und Generatoren

Körperfarben und einzelne Flächenfarben bleiben bei Rundungen, Push/Pull und Rückgängig an der Fläche. **Maker → Generatoren …** baut aus ein paar Maßen fertige Teile wie eine Box mit Deckel oder einen gewebten Lampenschirm. [Farben und Materialien](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/USER_MANUAL.de.md#8-farben-und-materialien) · [Generatoren](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/USER_MANUAL.de.md#9-generatoren)

## Mesh-Modus für organische Formen

Der Schalter **Modell | Mesh** macht aus einem Körper einen Netzkörper, den du wie Ton mit den Pinseln Greifen, Aufblasen, Glätten, Kneifen und Abflachen formst, auf Wunsch mit Symmetrie. Netzkörper haben keine einzelnen Flächen: Rundungen, Aushöhlen, Flächenwerkzeuge und STEP-Export brauchen einen exakten Körper. Dupliziere also vor dem Formen, wenn du die exakte Fassung behalten willst. [Mesh-Modus](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/USER_MANUAL.de.md#10-mesh-modus)

![Mesh-Modus: Der Pinsel Greifen zieht eine Beule aus einem Ellipsoid](https://raw.githubusercontent.com/Carv3D-Studio/Carv3D/main/docs/media/manual-mesh.de.webp)

## Messen und hineinsehen

Wähle eine Fläche und dann mit **Umschalt + Klick** eine zweite, um Abstand und Winkel zu messen. Die **Schnittansicht** schneidet alle Körper an einer Ebene auf, nur zur Darstellung. [Messen und Schnittansicht](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/USER_MANUAL.de.md#11-messen-und-schnittansicht)

## Weiter

[Arbeitsablauf zum 3D-Druck](3D-printing-workflow-%28Deutsch%29) · [Tastatur und Maus](Keyboard-and-mouse-controls-%28Deutsch%29) · [Bekannte Einschränkungen](Known-limitations-%28Deutsch%29)
