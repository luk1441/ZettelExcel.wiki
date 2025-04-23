### Architekturansatz:
- Wir verwenden eine schichtenbasierte Architektur (Layered Architecture), ergänzt durch eine Adapter-Schicht, um die Interoperabilität zwischen dem Zettelstore und Microsoft Excel zu ermöglichen. Zusätzlich kommt ein Synchronisationsmodul hinzu, das die Logik zur bidirektionalen Datenübertragung kapselt.

### Architekturschichten:
- Application Layer (CLI) – nimmt Nutzerinteraktionen entgegen
- Adapters (Zettelstore / Excel) – Schnittstellen zur Außenwelt
- Synchronisation Layer – Business-Logik für Import/Export
- Domain Layer – Datenstrukturen und Validierungen

Zwei eigenständige CLI-Programme werden entwickelt:
- Startsoftware: Exportiert Daten vom Zettelstore → Excel
- Endsoftware: Importiert Excel-Daten → Zettelstore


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