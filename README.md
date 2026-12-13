# Home Assistant MoBa

Open-Source-Planung für Werkzeuge zur Modellbahnsteuerung mit Home Assistant.

> **Projektstatus: Konzept und Planung.** Die in dieser README beschriebenen Funktionen sind Zielsetzungen. Dieses Repository ist noch keine fertige oder produktiv nutzbare Steuerung.

## Ziel

Geplant ist eine Sammlung modularer Werkzeuge, mit denen sich eine digitale Modellbahnanlage visualisieren, überwachen und schrittweise steuern lässt. Wiederverwendbare Software soll von den konkreten Daten und der individuellen Ausstattung einer Anlage getrennt werden.

## Geplanter technischer Umfang

### Gleisplan-Generator

- Einen Gleisplan aus einer grafischen Quelle wie diagrams.net/draw.io einlesen und auf grundlegende Struktur- und Metadatenfehler prüfen.
- Daraus skalierbare Grafiken und Bausteine für eine Home-Assistant-Ansicht erzeugen.
- Bedienbare Elemente und Statusanzeigen in der Ansicht mit Home-Assistant-Entitäten verbinden.

### Stellwerk und Fahrstraßen

- Gleisbereiche, Weichen, Signale und Belegtmeldungen in einem konfigurierbaren Datenmodell beschreiben.
- Geplante Fahrwege auf Verfügbarkeit und Konflikte prüfen.
- Fahrstraßen schrittweise stellen, überwachen und nach der Zugfahrt wieder freigeben.
- Fehler- und Konfliktzustände sichtbar machen; sicherheitsrelevante Aktionen sollen nachvollziehbar sein.

### Lok- und Fahrdienst-Bedienung

- Eine touchfreundliche Bedienoberfläche für Lokfunktionen und Zugstandorte vorsehen.
- Fahrwege und geplante Zugbewegungen über eine Fahrdienst-Funktion auswählen und koordinieren.
- Eine spätere Erweiterung um Rangierabläufe ist vorgesehen.

### Hardware-Anbindung

- Eine austauschbare Schnittstelle zu Ein- und Ausgabemodulen vorsehen.
- ESPHome ist als möglicher Baustein für Melder und Aktoren eingeplant.
- Eine Anbindung an eine DCC-EX-Zentrale für die Loksteuerung ist als Entwicklungsziel vorgesehen.

### Licht und Sound

- Eine spätere Erweiterung für zeit- oder zugabhängige Licht- und Sound-Abläufe ist vorgesehen.

## Geplante technische Richtung

- **Home Assistant** als Integrations- und Bedienplattform
- **Python/Pyscript** für geplante Logik- und Generatorwerkzeuge
- **ESPHome** als mögliche Schnittstelle zu Anlagen-Hardware
- **draw.io/diagrams.net** als mögliche Quelle für Gleisplan-Daten
- **DCC-EX** als mögliche Schnittstelle zur Loksteuerung
- Lesbare, austauschbare Konfigurationsdaten statt fest eingebauter Anlagenwerte

Diese Auswahl beschreibt die derzeitige Planung und ist noch keine Zusage für eine fertige oder allgemein kompatible Implementierung.

## Grobe Roadmap

1. Ein neutrales Datenmodell und klare Schnittstellen festlegen.
2. Einen kleinen, frei teilbaren Beispieldatensatz für Entwicklung und Tests erstellen.
3. Den Gleisplan-Generator samt Validierung und Dokumentation entwickeln.
4. Weitere Steuerungs- und Bedienbausteine schrittweise ergänzen.
5. Funktionen und Grenzen mit Tests und Beispielkonfigurationen dokumentieren.

## Daten und Datenschutz

Dieses öffentliche Projekt soll wiederverwendbare Werkzeuge und neutrale Beispiele enthalten. Individuelle Gleispläne, reale Anlagenkonfigurationen, Netzwerkdaten, Zugangsdaten und private Dokumente gehören nicht in dieses Repository. Beispielmaterial soll eigens für die Veröffentlichung erstellt oder entsprechend bereinigt werden.

## Mitwirkung

Ideen, Fragen und Vorschläge zur allgemeinen Architektur oder zu wiederverwendbaren Funktionen sind willkommen. Da sich das Projekt in der Planungsphase befindet, können Umfang und technische Entscheidungen sich noch ändern.
