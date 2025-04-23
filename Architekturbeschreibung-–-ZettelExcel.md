Architekturbeschreibung – ZettelExcel

1. Ziel des Projekts

Mit ZettelExcel sollen Tabellen aus dem Zettelstore in Excel geöffnet, dort bearbeitet und wieder zurückgeschrieben werden. Die Software hilft dabei, Daten zwischen dem Zettelstore und Excel zu übertragen und dabei keine Änderungen zu verlieren.

2. Aufbau der Software (Architektur)

Unsere Software besteht aus drei Teilen (Schichten). Jede Schicht hat eine bestimmte Aufgabe.

a) Präsentationsschicht
Das ist Excel.
Nutzer arbeiten direkt in einer Excel-Tabelle.
Es gibt kein zusätzliches Fenster oder Benutzeroberfläche.
b) Verarbeitungsschicht (Logik)
Diese Schicht ist das Herzstück der Anwendung.
Sie steuert, was passiert, wenn jemand exportiert oder importiert.
Sie besteht aus drei Teilen:
SyncController: Startet Import oder Export.
ZettelTransformer: Wandelt Daten von Excel in das Zettelstore-Format (und zurück).
ConflictResolver: Prüft, ob es Konflikte gibt und fragt, welche Version übernommen werden soll.
c) Adaptersicht
Diese Schicht kümmert sich um die Verbindung zum Zettelstore.
Sie spricht über das Internet mit dem Zettelstore (per API).
Sie sorgt dafür, dass alles richtig gesendet oder empfangen wird.
3. Systemaufbau

Bestandteile des Systems

Name	Aufgabe
Excel	Die Datei, die die Nutzer sehen und ändern
ZettelExcel	Die Software, die Export, Import und Umwandlung macht
Zettelstore	Der Server, auf dem die Zettel gespeichert sind
Dateisystem	Speichert temporär Excel-Dateien
Wie die Teile miteinander sprechen
Excel-Dateien werden von der Software gelesen und geschrieben.
Die Software kommuniziert mit dem Zettelstore über das Internet.
Der Zettelstore liefert Daten oder nimmt neue entgegen.
4. Was machen die einzelnen Teile?

SyncController
Startet den Ablauf, wenn exportiert oder importiert wird.
Ruft die anderen Teile auf.
ZettelTransformer
Wandelt Excel-Daten in das richtige Format für den Zettelstore.
Macht auch den Rückweg: vom Zettelstore zurück in Excel.
ConflictResolver
Prüft, ob sich Daten geändert haben (Excel vs. Zettelstore).
Wenn ja, fragt der Teil, welche Version behalten werden soll.
ZettelstoreClient (in der Adaptersicht)
Stellt eine Verbindung zum Zettelstore her.
Fragt Daten ab oder schickt neue hin.
5. Diagramme

Erstellt werden:

Ein Komponentendiagramm, das zeigt, wie die drei Schichten aufgebaut sind.
Ein Systemdiagramm, das zeigt, wie Excel, die Software und der Zettelstore miteinander verbunden sind.
Tipp: Nutze dafür www.diagrams.net

6. Architekturentscheidung (ADR)

Entscheidung: Drei Schichten statt zwei
Ausgangslage:
Wir brauchen eine Software, die Daten mit dem Zettelstore austauscht und mit Excel arbeitet.

Was war wichtig:

Klare Trennung der Aufgaben
Gute Erweiterbarkeit
Weniger Fehler beim Arbeiten mit Daten
Austausch einzelner Teile möglich
Was hätten wir sonst machen können:

Nur zwei Schichten: Logik und Excel gemeinsam, und API-Zugriff zusammen
Alles in einer Datei (Monolith)
Warum wir uns für drei Schichten entschieden haben:
Wenn wir die Teile trennen, ist es leichter, sie zu testen, zu erweitern und später anzupassen. Zum Beispiel, wenn wir mal ein Web-Frontend hinzufügen wollen.

Folgen dieser Entscheidung:

Die Software ist sauber aufgebaut
Jeder Teil ist für etwas Bestimmtes zuständig
Es ist einfacher, Fehler zu finden oder neue Funktionen hinzuzufügen