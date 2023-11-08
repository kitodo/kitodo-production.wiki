Auf dieser Seite werden die Einstellungen der [Aufgaben](https://github.com/kitodo/kitodo-production/wiki/Aufgaben) einer Produktionsvorlage beispielhaft aufgeführt. Dies soll zeigen, welche Aktionen in einer Aufgabe möglich sind. So wird durch Aktivierung von _Images lesen_ und _Images schreiben_ die Verlinkung ins Homeverzeichnis ermöglicht, um Images nach Kitodo.Production verschieben zu können. Durch Aktivierung von _Metadaten_ wird der Metadateneditor gestartet, wenn eine Aufgabe übernommen wird.
Kurzum, kann aus folgender Tabelle eine Einstellung übernommen werden, die die grundlegenden Funktionen der Aufgaben ermöglicht. 

## Kitodo.Production 3

Aufgabenliste (Standard-Workflows)
1. Anlegen eines Vorganges
2. Scannen
3. LZA Validierung nach Scannen
4. Generierung Vorschaubilder
5. Erfassen der Meta- und Strukturdaten
6. LZA Validierung vor Export
7. OCR durchführen
8. Export / Import in das DMS
9. Archivierung LZA SLUB


## Kitodo.Production 2

| Details | Aufgabe1 | Aufgabe2 | Aufgabe3 | Aufgabe4 | Aufgabe5 | Aufgabe6 | Aufgabe7 |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| Titel  | Anlegen eines Vorganges  | Scannen  | LZA Validierung nach Scannen  | Erfassen der Meta- und Strukturdaten  | LZA Validierung nach Scannen  |  OCR durchführen  | Export / Import in das DMS |
| Reihenfolge | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| Priorität | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Metadaten | - | - | - | Haken | - | - | - |
| Import mittels Dateiupload | - | - | - | - | - | - | - |
| Images lesen | - | Haken | - | - | - | - | - |
| Images schreiben | - | Haken | - | - | - | - | - |
| Beim Abschließen verifizieren | Haken | - | - | Haken | - | - | - |
| Export DMS | - | - | - | - | - | - | Haken |
| Aufgabe beim Annehmen abschließen | - | - | - | - | - | - | - |
| Automatische Aufgabe | - | - | Haken | - | Haken | Haken | Haken |
| Script Schritt | - | - | LZA Validierung | - | LZA Validierung | OCR | - |
| Status | Abgeschlossen | Offen | Gesperrt | Gesperrt | Gesperrt | Gesperrt | Gesperrt |
| Batch Schritt || - | - | - | - | - | - | - |
| Schritt Plugin | - | - | - | - | - | - | - |
| Validierungs Plugin | - | - | - | - | - | - | - |
|   |   |   |   |   |   |   |   |
| **[Benutzergruppen](https://github.com/kitodo/kitodo-production/wiki/Benutzergruppen)** | Prozessverwaltung | Scanner | LZA Validierung | Metadaten |  LZA Validierung | OCR | Import DMS |