Architekturbeschreibung – ZettelExcel

1. Ziel

ZettelExcel ist eine Anwendung zur Übertragung von Tabellen zwischen dem Zettelstore und Microsoft Excel. Nutzerinnen und Nutzer bearbeiten die Tabellen in einer vertrauten Umgebung (Excel). Änderungen können anschließend zurück in den Zettelstore gespeichert werden.

2. Aufbau der Software (Architektur)

Die Software folgt einer klaren Drei-Schichten-Architektur. Jede Schicht übernimmt eine definierte Rolle im Ablauf.

a) Präsentationsschicht
Diese Schicht besteht aus Microsoft Excel.
Tabellen werden direkt in Excel geöffnet und bearbeitet.
Es gibt keine eigene grafische Benutzeroberfläche.
b) Verarbeitungsschicht
Diese Schicht enthält die zentrale Logik der Anwendung.
Sie steuert die Abläufe für Import, Export und Synchronisation.
Sie besteht aus drei Hauptkomponenten:
SyncController: steuert alle Abläufe
ZettelTransformer: wandelt Excel-Daten in das Zettelstore-Format und umgekehrt
ConflictResolver: erkennt und behandelt Konflikte zwischen Versionen
c) Adaptersicht
Diese Schicht stellt die Verbindung zum Zettelstore her.
Sie enthält die Komponente, die über die REST-API mit dem Server kommuniziert.
Alle Zugriffe auf externe Daten laufen durch diese Schicht.
3. Systemaufbau

Bestandteile

Komponente	Aufgabe
Excel	Anzeige und Bearbeitung von Tabellen
ZettelExcel	Lokale Anwendung mit Import/Export-Logik
Zettelstore	Server zur Speicherung der Zettel
Dateisystem	Zwischenablage für Excel-Dateien
Kommunikation
Excel ↔ ZettelExcel: Dateioperationen auf dem lokalen System
ZettelExcel ↔ Zettelstore: HTTP-Kommunikation über die öffentliche API
4. Beschreibung der Hauptkomponenten

SyncController
-Steuert den gesamten Ablauf von Export, Import und Synchronisation
-Ruft bei Bedarf andere Komponenten auf

ZettelTransformer
-Wandelt Tabellen von Excel in eine strukturierte JSON-Darstellung für den Zettelstore
-Wandelt Zettel-Daten zurück in Excel-Tabellen

ConflictResolver
-Vergleicht die Excel-Version mit der aktuellen Version im Zettelstore
-Erkennt Konflikte und fragt nach einer Entscheidung

ZettelstoreClient (in der Adaptersicht)
-Verbindet sich mit dem Zettelstore über die REST-API
-Sendet oder empfängt Daten über HTTP

5. Diagramme

Empfohlene Diagramme zur Darstellung:

Komponentendiagramm: zeigt die drei Schichten und deren Bestandteile
Systemdiagramm: zeigt, wie Excel, ZettelExcel und der Zettelstore miteinander kommunizieren
Erstellung über https://app.diagrams.net

6. Architekturentscheidung (ADR)

ADR 001 – Einsatz einer Drei-Schichten-Architektur
Situation:
ZettelExcel verarbeitet Tabellen aus Excel, wandelt sie in das Zettelstore-Format um und synchronisiert die Daten. Die Aufgaben sind technisch unterschiedlich.

Bewertungskriterien:

Trennung von Verantwortlichkeiten
einfache Erweiterbarkeit
geringes Fehlerrisiko
gute Testbarkeit
Alternativen:

Zwei-Schichten-Modell
Monolithische Lösung ohne Trennung
Bewertung:
Eine Zwei-Schichten-Architektur vereinfacht den Aufbau, vermischt aber Datenverarbeitung mit externer Kommunikation. Eine getrennte Adaptersicht schafft mehr Flexibilität. Die klare Trennung erhöht die Wartbarkeit.

Entscheidung:
Die Anwendung verwendet eine Drei-Schichten-Architektur mit Präsentation, Logik und Adaptersicht.

Konsequenzen:
Die Module sind voneinander getrennt. Änderungen an einer Schicht betreffen die anderen nicht direkt. Das Projekt bleibt langfristig anpassbar.