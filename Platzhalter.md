# Verwendung von Platzhaltern

An einigen Stellen erlaubt Production die Verwendung von Platzhaltern. Sie können in den Pfaden der Projekteinstellungen und im Skriptpfad in den Workflow-Editoren verwendet werden.

## Platzhalter für Werte aus der Anwendung

Für einige innere Werte der Software gibt es Platzhalter, die bei der Nutzung ersetzt werden. Diese sind:

| Variablenname | Beschreibung | Verwendung
| --- | --- | --- |
| prefs | Absoluter Pfad vom Regelsatz des Vorgangs |  `(prefs)` |
| processid | ID des Vorgangs | `(processid)` |
| processtitle | Titel des Vorgangs | `(processtitle)` |
| projectid | ID des Projekt | `(projectid)` |
| projectdmsexportpath | METS Exportpfad des Projektes vom Vorgang  (⏳ _Aktuell noch Bestandteil des [PR #5697](https://github.com/kitodo/kitodo-production/pull/5697)_) | `(projectdmsexportpath)` |
| stepid | ID der Aufgabe | `(stepid)` |
| stepname | Name der Aufgabe | `(stepname)` |
| generatorsource | Relativer Pfad vom Unterverzeichnis des Vorgangs, welches als Quelle zum Generieren von Inhalten verwendet wird | `(generatorsource)` |
| generatorsourcepath | Absoluter Pfad vom Unterverzeichnis des Vorgangs, welches als Quelle zum Generieren von Inhalten verwendet wird | `(generatorsourcepath)` |
| ocrprofilefile | Relativer Pfad der Datei aus dem OCR Profil, welches dem Vorgang der Aufgabe direkt oder indirekt (über die Produktionsvorlage) zugeordnet ist (⏳ _Aktuell noch Bestandteil des [PR #5697](https://github.com/kitodo/kitodo-production/pull/5697)_)  | `(ocrprofilefile)` |
| filename | Dateiname einer Mediendatei<br/>ℹ️ _Nur in der Konfiguration von Mets-Pfaden verfügbar_   | `(filename)`  |
| basename | Dateiname einer Mediendatei ohne Suffix<br/>ℹ️ _Nur in der Konfiguration von Mets-Pfaden verfügbar_ | `(basename)`  |
| relativepath | Relativer Pfad einer Mediendatei<br/>ℹ️ _Nur in der Konfiguration von Mets-Pfaden verfügbar_  | `(relativepath)`  |

❗ Platzhalter für Werte aus der Anwendung haben **kein** vorangestelltes $-Zeichen!

ℹ️ Weitere Platzhalter können in der Datei `kitodo_config.properties` konfiguriert werden. Sie dienen einer reibungslosen Migration von Version 2, wo zusätzliche (hartcodierte) Platzhalter erlaubt waren.

## Platzhalter für Werte aus den Metadaten

Für Werte aus den Metadaten des Vorgangs gibt es ebenfalls Platzhalter.

ℹ️ Platzhalter für Werte aus den Metadaten **benötigen ein** vorangestelltes $-Zeichen!

Diese werden nach folgendem Schema gebildet:

| Variablenname | Beschreibung | Verwendung (Beispiel)
| --- | --- | --- |
| meta.‹key› | Wert eines Metadatums des ersten Kindstrukturelements mit dem Schlüssel *‹key›*, falls dort vorhanden; sonst Wert des obersten Strukturelements mit dem Schlüssel *‹key›* | `$(meta.TitleDocMain)` |
| meta.topstruct.‹key› | Wert eines Metadatums des obersten Strukturelements mit dem Schlüssel *‹key›* | `$(meta.topstruct.TitleDocMain)` |
| meta.firstchild.‹key› | Wert eines Metadatums des ersten Kindstrukturelements mit dem Schlüssel *‹key›* | `$(meta.firstchild.TitleDocMain)` |


### Perspektive

Die Nutzung eines *ReadMetadataSelectors* (wie [hier spezifiziert](/kitodo/kitodo-production/issues/3368#issuecomment-781961426)) würde einen Zugriff auf beliebige Metadaten erlauben.  
Beispiel: `$(^/@TitleDocMain)`*(Zugriff auf den Titel im übergeordneten Vorgang)*  
❗ Diese sind noch nicht Bestandteil der Software.
