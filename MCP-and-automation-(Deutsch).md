[English](MCP-and-automation) · **Deutsch**

Carv3D lässt sich von Skripten und Assistenten steuern, die auf deinem eigenen Rechner laufen, über einen lokalen **Model Context Protocol (MCP)**-Server, den stereodruid entwickelt hat.

## So funktioniert es

Jede Funktion von Carv3D ist ein Befehl, und dieselben Befehle steuern die Oberfläche, die Tests und den MCP-Server. Ein MCP-fähiges lokales Werkzeug kann Modelle deshalb über dieselbe Befehlsschicht wie die Oberfläche erstellen, untersuchen, verändern, messen, prüfen und exportieren.

- **In Carv3D ist kein Cloud-Anbieter eingebaut.** Du gibst keinen API-Schlüssel in das Programm ein. Welche Werkzeuge du anbindest, entscheidest du.
- **Geometrie und Projekte bleiben auf deinem Rechner.**
- **Headless-Modus:** Der Server kann Modelle ohne Oberfläche bauen.
- **Live-Brücke:** Der Server kann das geöffnete Carv3D-Fenster steuern. Du siehst jeden Schritt erscheinen, er steht im Reiter **Verlauf**, und du kannst ihn wie gewohnt rückgängig machen.
- Er funktioniert mit standardkonformen MCP-Clients und lokalen Automatisierungsskripten.

**Hilfe → Einführung …** zeigt einen fertigen Konfigurationsblock für deinen Assistenten. Die Installationsanleitung des Beta-Pakets beschreibt die Einrichtung.

## Was die Befehle abdecken

- **Lesen:** Dokument, Körper, Auswahl, Flächen und Kanten, Messungen.
- **Anlegen:** Quader, Zylinder, Kugeln, Kegel, Ringe, Drehkörper, Lofts, Sweeps, Text, SVG- und DXF-Import, Schraubenlinien, Federn, Pfade.
- **Bearbeiten:** Push/Pull, Fläche versetzen und löschen, Fläche teilen, Kante versetzen, Rundungen, Fasen, Aushöhlen, Formschräge, Ausrichten, Größe ändern.
- **Transformieren und verbinden:** Verschieben, Drehen, Skalieren, Spiegeln, Duplizieren, Muster, Vereinigen, Subtrahieren, Schnittmenge, Teilen mit Passstiften.
- **Skizzen und Ebenen:** Skizzen, Konstruktionsebenen, Formen, Ecken verrunden, Extrudieren und Ausschneiden.
- **Befestigen:** Schraubenbohrungen, Mutter-, Magnet- und Einsatz-Taschen, Gewinde, Körper für Schrauben, Muttern und Scheiben.
- **Farben, Generatoren, Drucken:** Farben und Darstellungen, Box mit Deckel, gewebter Lampenschirm, Druckerprofil, Druckbarkeitsprüfung, beste Ausrichtung.
- **Dateien:** Import, Export (STL, 3MF, STEP), Projekte speichern und laden, Rückgängig und Wiederholen.

## Gut zu wissen

- MCP gehört zur privaten Beta. Die [Live-Demo](Live-demo-%28Deutsch%29) enthält es nicht.
- Das öffentliche Repository enthält die MCP-Dokumentation nicht; das Beta-Paket beschreibt die Befehle.
- Behandle einen Assistenten wie jedes andere Werkzeug mit Zugriff auf deine Dateien: Binde nur Werkzeuge an, denen du vertraust.

## Erweiterungen

Eine eigene, kontrollierte Erweiterungsschnittstelle ist in Vorbereitung; sie ist nicht dasselbe wie MCP. Siehe [Bekannte Einschränkungen](Known-limitations-%28Deutsch%29) und die [Seite zu Erweiterungen](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/EXTENSIONS.de.md).

## Mehr

- [KI und MCP](https://github.com/Carv3D-Studio/Carv3D/blob/main/docs/USER_MANUAL.de.md#14-ki-und-mcp) im Handbuch
- [Lokale Automatisierung & MCP-Schnittstelle](https://github.com/Carv3D-Studio/Carv3D/blob/main/README.de.md#lokale-automatisierung--mcp-schnittstelle) in der README des Repositorys
