[English](Known-limitations) · **Deutsch**

Carv3D ist in einer **frühen Beta**. Der Schwerpunkt liegt auf direktem Modellieren und auf Bauteilen für den 3D-Druck. Diese Seite sagt klar, was noch nicht geht, damit du darum herum planen kannst.

## Allgemein

- Bedienung und Dateiformat können sich während der 0.x-Phase noch ändern.
- Das Bearbeiten in dieser Beta ist befristet: **30 Tage ab dem ersten Start** (auf Anfrage verlängerbar), für persönlich eingeladene Frühtester bis einschließlich **31. März 2027**. Öffnen, Speichern und Exportieren bleiben danach verfügbar.
- Datenverlust lässt sich nicht ausschließen. Speichere `.carv`-Dateien und halte eine zusätzliche Kopie als STEP oder 3MF bereit. Die automatische Sicherung liegt nur im Browser.
- Sehr große oder geometrisch komplizierte Modelle können langsam sein oder fehlschlagen.
- Tablet- und Touch-Bedienung sind nicht vollständig optimiert.
- Es gibt noch keinen Installer; die Beta kommt als Paket mit Startskript.
- Community-Erweiterungen sind noch nicht für den allgemeinen Einsatz freigegeben.

## Modellieren

- **Skizzen:** kein Skizzieren auf gekrümmten Flächen, kein Zuschneiden und Verlängern, keine Maßbeziehungen (parallel, tangential, gleich …), einzelne Kanten lassen sich nicht projizieren, keine Konstruktionsachsen oder -punkte.
- **Push/Pull** arbeitet auf ebenen Flächen. Der Radius lässt sich an Bohrungen, Zapfen, Zylindern und Rundungen ändern, aber nicht am Kegelmantel und an Kugeln und nicht für mehrere Flächen gleichzeitig.
- **Fläche löschen** heilt Bohrungen, Zapfen, Rundungen und gerade Fasen zwischen zwei ebenen Flächen, nicht Taschen oder Eckfasen. **Fläche teilen** geht auf ebenen Flächen mit geraden Linien. Eine Fläche zu ersetzen gibt es nicht.
- **Kanten und Ecken verschieben** braucht ebene Nachbarflächen ohne Löcher und Rundungen. Der **Formschräge**-Winkel gilt absolut, und die Neutralebene liegt am Boden des Körpers.
- **Pfade** haben noch keine Bögen (nur Linienzug oder glatte Kurve). Ein **Loft** hat keine Führungskurven und nimmt keine Flächen mit Löchern.
- Ein **modelliertes Gewinde** braucht eine ebene Fläche und einige Sekunden.
- **Netzkörper** haben keine einzelnen Flächen oder Kanten: keine Rundungen, kein Aushöhlen, keine Flächenwerkzeuge, keine Flächenfarben und kein STEP-Export.

## Dateien und Druck

- Der Import braucht geschlossene Netze bis 60 000 Dreiecke je Bauteil. DXF-Dateien müssen ASCII sein; einen DXF-Export gibt es nicht. Farben importierter 3MF-Dateien werden nicht gelesen.
- Die Übergabe an den Slicer braucht das Startskript des Beta-Pakets; ohne es wird die 3MF als Datei gespeichert.
- Mehrfarbige 3MF-Ausgabe wurde am Bildschirm nur in Anycubic Slicer Next bestätigt.
- Schrauben, Muttern, Scheiben und Gewindestangen gibt es nur als Befehle (zum Beispiel über MCP), nicht als Werkzeugknöpfe.

## Erweiterungen

Eine kontrollierte Erweiterungsschnittstelle wird vorbereitet. Ein offizielles Erweiterungsverzeichnis gibt es noch nicht, und öffentliche Einreichungen werden noch nicht angenommen. Siehe die [Seite zu Erweiterungen](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/EXTENSIONS.de.md).

## Wo die vollständige Liste steht

- [Bekannte Grenzen](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/USER_MANUAL.de.md#17-bekannte-grenzen) (Handbuchkapitel 17)
- [Bekannte Einschränkungen](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/KNOWN_LIMITATIONS.de.md) (Kurzliste im Repository)
- Bestätigte Fehler werden in den [GitHub Issues](https://github.com/Carv3D-Studio/Carv3D/issues) geführt.
- Was geplant ist: [öffentliche Roadmap](https://github.com/Carv3D-Studio/Carv3D/blob/main/ROADMAP.de.md). Das Handbuch beschreibt nur, was heute funktioniert.

Etwas gefunden, das hier nicht steht? [Fehler melden](https://github.com/Carv3D-Studio/Carv3D/issues/new?template=bug_report_de.yml).
