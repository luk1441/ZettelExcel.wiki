### Situation
Zettel und Excel-Dateien enthalten identische Daten, können aber an unterschiedlichen Stellen bearbeitet werden. Es muss ein Mechanismus zur Synchronisation und Konflikterkennung implementiert werden.

### Bewertungskriterien
- Synchronisationsgeschwindigkeit
- Datenintegrität
- Fehlerbehandlung bei Konflikten
- Unterstützung für Offline-Nutzung

### Alternativen
- Nur unidirektionale Synchronisation (Zettel → Excel)
- Bidirektional, mit letztem Stand gewinnt
- Bidirektional mit Delta-Analyse und Konflikterkennung

### Bewertung
- Variante 1 ist unzureichend bzgl. Anforderungen. Variante 2 birgt Risiken bei gleichzeitiger Bearbeitung. Variante 3 erlaubt explizite Behandlung von Konflikten und klare Synchronisationsstrategie.

### Entscheidung
- Wir wählen Variante 3 – eine bidirektionale Synchronisation mit Delta-Analyse und Konflikterkennung, da sie die besten Voraussetzungen für Konsistenz und Erweiterbarkeit bietet.

### Konsequenzen
- Notwendigkeit zur Speicherung von Änderungsständen oder Hashes.
- Einführung einer Delta-Logik und ggf. eines Konflikt-UI-Moduls.
- Höherer Implementierungsaufwand, dafür saubere Nutzererfahrung.