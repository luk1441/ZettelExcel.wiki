Architekturbeschreibung – ZettelExcel

1. Ziel

ZettelExcel überträgt Tabellen zwischen dem Zettelstore und Excel. Nutzer bearbeiten die Tabellen in Excel. Danach werden Änderungen in den Zettelstore zurückgeschrieben.

2. Aufbau der Software (Architektur)

Die Software besteht aus drei Teilen (Schichten). Jede Schicht hat eine Aufgabe.

a) Präsentationsschicht
Diese Schicht ist Excel.
Nutzer sehen und ändern Tabellen in Excel.
b) Verarbeitungsschicht
Diese Schicht steuert den Ablauf.
Sie besteht aus:
SyncController: führt Import, Export, Synchronisation aus
ZettelTransformer: wandelt Excel-Daten in das Format des Zettelstore und zurück
ConflictResolver: prüft, ob es Unterschiede gibt
c) Adaptersicht
Diese Schicht verbindet die Software mit dem Zettelstore.
Sie ruft die API des Zettelstore auf.
3. Systemaufbau

Bestandteile

Name	Aufgabe
Excel	Anzeige und Bearbeitung von Tabellen
ZettelExcel	Software, die Daten verarbeitet
Zettelstore	Server, der Tabellen speichert
Dateisystem	Speichert Excel-Dateien
Verbindungen
Excel ↔ ZettelExcel: Datei lesen und schreiben
ZettelExcel ↔ Zettelstore: Daten senden und empfangen über HTTP
4. Beschreibung der Komponenten

SyncController
Startet Import, Export, Synchronisation
Ruft andere Teile auf
ZettelTransformer
Wandelt Excel-Tabelle in JSON
Wandelt JSON in Excel-Tabelle
ConflictResolver
Vergleicht Excel-Version mit Zettelstore-Version
Entscheidet, welche übernommen wird
ZettelstoreClient
Stellt Verbindung zum Zettelstore her
Führt API-Aufrufe aus
5. Diagramme

Komponentendiagramm: zeigt die drei Schichten
Systemdiagramm: zeigt, wie Excel, Software und Zettelstore zusammenarbeiten
Diagramme können mit https://app.diagrams.net erstellt werden.

6. Architekturentscheidung (ADR)

ADR 001 – Drei-Schichten-Architektur
Situation:
Die Software soll Tabellen zwischen Excel und Zettelstore übertragen. Dabei sollen Daten geprüft, umgewandelt und gespeichert werden.

Kriterien:

Trennung der Aufgaben
Erweiterbarkeit
Testbarkeit
Alternativen:

Zwei Schichten
Eine große Einheit (Monolith)
Bewertung:
Zwei Schichten trennen nicht klar zwischen Verarbeitung und Verbindung zum Zettelstore. Eine große Einheit ist schwer zu ändern. Drei Schichten trennen klar. Jede hat eine Aufgabe.

Entscheidung:
Die Software hat drei Schichten.

Folgen:
Teile können getrennt entwickelt werden. Änderungen betreffen nur einzelne Schichten. Die Struktur bleibt erhalten.

