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
### Beteiligte Systeme:
- Client / Web-UI: Zugriff durch Benutzer
- ZettelExcel-Backend: Webserver (z. B. mit Flask oder FastAPI), zentraler Teil der Anwendung
- Excel-Dateien: lokal erzeugt/editiert
- Zettelstore: Datenquelle/-ziel (Dateisystem oder über REST/GraphQL ansprechbar)

Diagramm......