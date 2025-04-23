### Architekturansatz:
- ZettelExcel ist eine Anwendung zur Konvertierung von einer oder mehrerer Tabellen eines Zettels in eine Excel-Datei, um diese mit dem Programm "Microsoft Excel" bearbeiten zu können. Benutzer können Tabellen-Zettel aus dem Zettelstore in eine Excel-Datei exportieren. Diese wird dann von Microsoft Excel ausgeführt und kann von dort aus auch bearbeitet werden. Anschließend kann die bearbeitete Datei wieder in den jeweiligen Zettel geschrieben und in den Zettelstore zurück übertragen werden. 
Die Architektur des Systems basiert auf einer Drei-Schichten-Struktur mit einer Trennung zwischen Präsentation, Verarbeitung und Kommunikation mit externen Systemen, welche im folgenden Absatz beschrieben werden. Sie dient als Referenz für die Bewertungskriterien, welche in der [ADR](https://github.com/luk1441/ZettelExcel/wiki/Architecture-Decision-Record-%E2%80%90--Einsatz-einer-schichtenbasierten-Architektur-mit-Adapterschicht-und-Synchronisationsmodul) beschrieben sind.

### Architekturschichten:
1. Präsentationsschicht                               ← CLI: Nutzerinteraktion (main.py)
2. Anwendungsschicht/Geschäftslogikschicht            ← Koordiniert den Ablauf der Aktionen
                                                      ← Zentrale Logik: Konvertierungen, Validierung
4. Adapterschicht/IO-Schicht                          ← Zugriff auf Excel-Dateien & Zettelstore-API

### UML-Komponenten-Diagramm (Beschreibung):


Diagramm...
![image](https://github.com/user-attachments/assets/0ed1072a-2e50-4203-8957-e4a4c330ab8b)



### 2. Systemaufbau (Deployment & Komponenten)
1. Zettelstore (externes System)
→ Stellt über eine REST-API Tabelleninhalte zur Verfügung (Zettel, Inhalt, Metadaten)
→ Empfangsbereit für aktualisierte Daten via PUT/PATCH

1. Excel-Dateien (lokal)
→ Speicherung der Tabellen in .xlsx-Dateien

1. Microsoft Excel (lokal)
→ Bearbeitung der .xlsx-Dateien

1. Startsoftware (lokales Python-Programm)
→ Exportiert Tabellen aus Zettelstore in Excel-Dateien

1. Endsoftware (lokales Python-Programm)
→ Importiert Änderungen aus Excel-Dateien zurück in den Zettelstore

1. Benutzer (lokal, CLI)
→ Steuert beide Programme über die Konsole

