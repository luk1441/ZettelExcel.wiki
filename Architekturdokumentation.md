### Architekturansatz:
- Wir verwenden eine schichtenbasierte Architektur (Layered Architecture), ergänzt durch eine Adapter-Schicht, um die Interoperabilität zwischen dem Zettelstore und Microsoft Excel zu ermöglichen. Zusätzlich kommt ein Synchronisationsmodul hinzu, das die Logik zur bidirektionalen Datenübertragung kapselt.

### Architekturschichten:
1. Präsentationsschicht         ← CLI: Nutzerinteraktion (main.py)
            │ ruft auf
2. Anwendungsschicht/Geschäftslogikschicht            ← Koordiniert den Ablauf der Aktionen
                                                      ← Zentrale Logik: Konvertierungen, Validierung
            │ kommuniziert mit
4. Adapterschicht/IO-Schicht    ← Zugriff auf Excel-Dateien & Zettelstore-API

### UML-Komponenten-Diagramm (Beschreibung):


Diagramm...



## ### 2. Systemaufbau (Deployment & Komponenten)
1. Zettelstore (externes System)
→ Stellt über eine REST-API Tabelleninhalte zur Verfügung (Zettel, Inhalt, Metadaten)
→ Empfangsbereit für aktualisierte Daten via PUT/PATCH

1. Excel-Dateien (lokal)
→ Speicherung der Tabellen in .xlsx-Dateien
→ Bearbeitbar mit Excel oder LibreOffice

1. Startsoftware (lokales Python-Programm)
→ Exportiert Tabellen aus Zettelstore in Excel-Dateien

1. Endsoftware (lokales Python-Programm)
→ Importiert Änderungen aus Excel-Dateien zurück in den Zettelstore

1. Benutzer (lokal, CLI)
→ Steuert beide Programme über die Konsole

Diagramm......