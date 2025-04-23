### Architekturansatz:
- Wir verwenden eine schichtenbasierte Architektur (Layered Architecture), ergänzt durch eine Adapter-Schicht, um die Interoperabilität zwischen dem Zettelstore und Microsoft Excel zu ermöglichen. Zusätzlich kommt ein Synchronisationsmodul hinzu, das die Logik zur bidirektionalen Datenübertragung kapselt.

### Architekturschichten:
- Presentation Layer: Web-Frontend zur Auswahl, Anzeige und Auslösung von Export-/Importprozessen.
- Application Layer: Steuert Abläufe, bietet APIs für Import/Export, ruft das Synchronisationsmodul auf.
- Domain Layer: Datenmodelle für Tabellenstruktur, Änderungsverfolgung etc.

### Infrastructure Layer:

- Zettelstore-Adapter (z. B. REST-API oder Dateizugriff)
- Excel-Adapter (via openpyxl oder pandas)

### UML-Komponenten-Diagramm (Beschreibung):


Diagramm...



## ### 2. Systemaufbau (Deployment & Komponenten)
### Beteiligte Systeme:
- Client / Web-UI: Zugriff durch Benutzer
- ZettelExcel-Backend: Webserver (z. B. mit Flask oder FastAPI), zentraler Teil der Anwendung
- Excel-Dateien: lokal erzeugt/editiert
- Zettelstore: Datenquelle/-ziel (Dateisystem oder über REST/GraphQL ansprechbar)

Diagramm......