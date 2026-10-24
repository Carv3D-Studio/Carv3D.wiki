[English](Troubleshooting) · **Deutsch**

Carv3D erklärt die meisten Probleme in einer Meldung mit Grund und Hinweis. Diese Seite behandelt die häufigsten. **Rückgängig** (**Strg + Z**) bringt dich immer zum letzten guten Stand zurück.

## Ein Werkzeug ist abgedunkelt

Die Kontextleiste dunkelt Aktionen ab, die nicht zur Auswahl passen, und nennt den Grund, wenn du darauf zeigst. Typische Fälle: **Aushöhlen (Shell)** braucht ebene Flächen, **Skizzieren** braucht eine ebene Fläche oder eine Ebene (kein Skizzieren auf gekrümmten Flächen), **Abrunden** braucht eine Kante, die nicht schon rund ist, und Netzkörper haben keine einzelnen Flächen für Flächenwerkzeuge.

## Ein neuer Körper überlappt einen anderen

Neue Körper aus dem Menü entstehen am Ursprung und können vorhandene überlappen. Verschiebe den neuen Körper gleich nach dem Anlegen (**G** oder der Griff).

## Vereinigen, Subtrahieren oder Schnittmenge tut nichts

Die Körper müssen sich überlappen. Wähle zuerst den Körper, der sich ändern soll, starte das Werkzeug und klicke den zweiten Körper an. Beim **Abziehen** ist der zuerst gewählte Körper derjenige, der ausgeschnitten wird. Der zweite Körper wird verbraucht.

## Extrudieren ergibt eine unerwartete Höhe

In der Beta wird das Profil zunächst 20 mm herausgezogen, und ein getippter Wert wird dazu addiert. Tippe −4, um bei 16 mm zu enden. Die Statuszeile sagt dir, ob das Ergebnis ein neuer Körper, eine Vereinigung oder ein Ausschnitt ist.

## Eine Rundung oder Fase passt nicht

Passt das Maß nicht, verkleinert Carv3D es und sagt es, oder bittet um einen kleineren Wert. Kanten, die schon rund sind, lassen sich nicht noch einmal runden. Runde Kanten **nach** dem Verschieben, nicht davor.

## Die Bohrung schneidet nichts

Liegt die gewählte Stelle ohne Werkstoff (in einer vorhandenen Bohrung oder im Hohlraum einer Schale), wird nichts geschnitten, und eine Meldung sagt es. Auf stark gekrümmten Flächen kann das Werkzeug ablehnen und eine flachere Stelle, eine größere Tiefe oder ein kleineres Teil vorschlagen. Ein modelliertes Innengewinde braucht eine **ebene Fläche**; an einer gekrümmten Wand nimm ein selbstschneidendes Kernloch oder einen Gewindeeinsatz. Das Eintippen der Kantenabstände geht nur auf ebenen Flächen.

## Ein Gewinde ist langsam

Ein modelliertes Gewinde braucht einige Sekunden Rechenzeit und macht den Körper schwerer. Das ist normal.

## Schrauben klemmen oder wackeln

Lochmaße kommen aus den Hardware-Tabellen und aus **Mein Drucker** (Passungszugabe und Schrumpfung). Mache einen Testdruck und stelle die **Passungszugabe** nach.

## Das Teil liegt unter dem Bett, schwebt oder ist zu groß

Beim Drehen kann ein Körper unter das Bett sinken. **Druckbarkeit prüfen** meldet das, meist mit einem Knopf **Beheben**. Ein zu großes Teil lässt sich mit **Maker → Körper teilen …** zerschneiden.

## Der Slicer öffnet sich nicht

**In Slicer öffnen** braucht das Startskript des Beta-Pakets, und dessen Fenster muss offen bleiben. Sonst speichert Carv3D die 3MF stattdessen als Datei. Ziehe sie in den Slicer oder nutze **Datei → Als 3MF exportieren …**.

## Farben sehen im Slicer falsch aus

Mehrfarbige 3MF-Ausgabe wurde am Bildschirm nur in Anycubic Slicer Next bestätigt. Prüfe die Farben in deinem Slicer, bevor du mehrfarbig druckst. Netzkörper lassen sich nur als Ganzes färben, und Farben importierter 3MF-Dateien werden nicht gelesen.

## Ein Import wird abgelehnt

Netze müssen geschlossen sein. Ein offenes oder fehlerhaftes Netz wird mit Hinweis abgelehnt: Repariere es zuerst in deinem Slicer. Grenzen: 60 000 Dreiecke je Bauteil bei STL, OBJ und 3MF, 50 Körper bei STEP, bei DXF nur ASCII.

## Schnittansicht und Druckvorschau

Die Druckvorschau kann nicht gleichzeitig mit der Schnittansicht offen sein, und Skizzieren beendet die Schnittansicht.

## Ich habe meine Arbeit verloren

Nach einem Absturz oder einem versehentlich geschlossenen Tab fragt der nächste Start **Arbeit wiederherstellen?**. Diese Sicherung liegt nur in diesem Browser. Speichere `.carv`-Projekte regelmäßig und halte eine zusätzliche Kopie als STEP oder 3MF bereit.

## Ein Tastenkürzel funktioniert nicht

Tasten, die der Browser für sich behält (etwa Strg + W), lassen sich nicht belegen. Prüfe **Einstellungen → Tastenbelegung …** auf Konflikte und drücke **F1**, um deine aktuellen Tasten zu sehen.

## Das Modell ist langsam oder eine Operation scheitert

Sehr große oder geometrisch komplizierte Modelle können langsam sein oder fehlschlagen. Stürzt der Geometrie-Kernel ab, wird er neu gestartet und der Körper wiederhergestellt (der Verlauf wird zurückgesetzt). Unter Einstellungen → **Rechenweg (Schnitte, Löcher)** wählst du zwischen Automatisch, Immer exakt und Immer schnell. Siehe [Bekannte Einschränkungen](Known-limitations-%28Deutsch%29).

## Immer noch festgefahren?

- **Hilfe → Rückmeldung senden …** im Programm. Es wird nichts automatisch gesendet; du siehst, was mitgeht, und schickst es selbst ab.
- [Fehler melden](https://github.com/Carv3D-Studio/Carv3D/issues/new?template=bug_report_de.yml). Eine gute Meldung beschreibt den kürzesten Weg, das Problem nachzustellen, und nennt die Version (**Hilfe → Über Carv3D …**), das System und den Browser. Hänge Projektdateien nur an, wenn sie nichts Vertrauliches enthalten.
- E-Mail: beta@carv3d.de.

Handbuch: [Bekannte Grenzen](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/USER_MANUAL.de.md#17-bekannte-grenzen) · [Hilfe und Rückmeldung](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/USER_MANUAL.de.md#18-hilfe-und-rückmeldung) · [Hinweise für Betatests](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/BETA_TESTING.de.md)
