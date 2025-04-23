### Architekturansatz:
- ZettelExcel ist eine Anwendung zur Synchronisation von Tabellen zwischen dem Zettelstore und Microsoft Excel. Nutzerinnen und Nutzer können Tabellen-Zettel aus dem Zettelstore in eine Excel-Datei exportieren, dort bearbeiten und anschließend in den Zettelstore zurückübertragen. Die Architektur des Systems basiert auf einer Drei-Schichten-Struktur mit einer klaren Trennung zwischen Präsentation, Verarbeitung und Kommunikation mit externen Systemen. Sie dient als Referenz für Implementierung, Wartung und Weiterentwicklung.

### Architekturschichten:
1. Präsentationsschicht         ← CLI: Nutzerinteraktion (main.py)
            │ ruft auf
2. Anwendungsschicht/Geschäftslogikschicht            ← Koordiniert den Ablauf der Aktionen
                                                      ← Zentrale Logik: Konvertierungen, Validierung
            │ kommuniziert mit
4. Adapterschicht/IO-Schicht    ← Zugriff auf Excel-Dateien & Zettelstore-API

### UML-Komponenten-Diagramm (Beschreibung):


Diagramm...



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

Diagramm......