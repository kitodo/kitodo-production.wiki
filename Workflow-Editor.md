# Workflow Editor

## Skript Aufgabe

Die Aufgabe wird dann mit einem kleinen Icon markiert und im Reiter Eigenschaften zur Konfiguration der Aufgabe erscheinen weitere Felder unter `Skript Eigenschaften`. Im Feld `Skript` kann der Name des Skripts eingetragen werden und unter `Skript Pfad` der absolute Pfad zum Skript. Dem Pfad können Platzhalter als Parameter für das Skript übergeben werden.

### Platzhalter

| Variablenname | Beschreibung | Verwendung
| --- | --- | --- |
| prefs |  |   |
| processid | ID des Vorgangs | `{processid}` |
| processtitle | Titel des Vorgangs | `{processtitle}` |
| projectid | ID des Projekt | `{projectid}` |
| stepid | ID der Aufgabe | `{stepid}` |
| stepname | Name der Aufgabe | `{stepname}` |
| generatorsource |  |   |
| generatorsourcepath |  |   |
| ocrprofile |  |   |
| meta.topstruct.`<key>` | Wert eines Metadatums des obersten Strukturelements mit dem Schlüssel `<key>` | `$(meta.topstruct.<key>)` |
| meta.firstchild.`<key>` | Wert eines Metadatums des ersten Kindstrukturelements mit dem Schlüssel `<key>` | `$(meta.firstchild.<key>)` |
| process.topstruct |  |   |
| process.firstchild |  |   |
| product.topstruct |  |   |
| product.firstchild |  |   |
| template.topstruct |  |   |
| template.firstchild |  |   |
| filename |  |   |
| basename |  |   |
| relativepath |  |   |
