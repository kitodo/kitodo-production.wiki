# Allgemeine Informationen

Weitere Informationen für [Anwender](https://github.com/kitodo/kitodo-production/wiki/Anwenderdokumentation-(Benutzung)) oder [Entwickler](https://github.com/kitodo/kitodo-production/wiki/Hinweise-f%C3%BCr-Entwickler)

# Administrative Aufgaben, Konfiguration und Eigenschaften in Kitodo.Production 3.x

In diesem Abschnitt werden Informationen zu administrativen Aufgaben zusammengeführt. Dies betrifft Funktionen, die über die reinen Anwenderfunktionen wie das Anlegen der Vorgänge und das Bearbeiten der Metadaten hinausgehen, jedoch nicht von der IT betreut werden müssen. Es kann sogar von Vorteil sein, wenn eine Person aus dem Anwenderbereich einige dieser Aufgaben übernimmt. Dazu zählen zum Beispiel die Nutzeradministration und das Ausführen einiger Scripte. Die Aufgabenzuweisung obliegt natürlich jeder Einrichtung. Hier werden auch Hinweise aufgeführt, die durch die praktische Arbeit mit Kitodo.Production entstanden sind.

## Benutzer, Berechtigungen und Rollen

* [[Benutzer 3.x]]
* [[Berechtigungen und Rollen 3.x]]
* [[Rechte (Berechtigungen) und Rollen]]
* [[SLUB Dresden Rollen]]
* [[SUB Hamburg Rollen]]

## Projekte

* [[Bearbeitung Projekte 3.x]]

## Workflow

* [[Kitodo‐Workflow 3.x]]
* [[Workflow-Editor]]

## Konfigurationsdateien

* [[Regelsatz 3.x]]
* [[Konfiguration Laufzettel in Kitodo.Production 3]]


## Weitere Informationen

* [[Metadaten Skripte]]
* [[Vorgänge löschen]]


# Flowchart Konfiguration
In folgender Flowchart werden die Zusammenhänge und Abhängigkeiten der Konfiguration-Elemente dargestellt.  

```mermaid
flowchart LR

    Berechtigungen(<a href='https://github.com/kitodo/kitodo-production/wiki/Berechtigungen-und-Rollen-3.x'>Berechtigungen</a>) --> Rollen(<a href='https://github.com/kitodo/kitodo-production/wiki/Berechtigungen-und-Rollen-3.x'>Rollen</a>)
    Rollen --> Benutzer((Benutzer))
    Rollen --> Aufgaben
    Aufgaben --> Workflow(<a href='https://github.com/kitodo/kitodo-production/wiki/Kitodo%E2%80%90Workflow-3.x'>Workflow</a>)
    Workflow --> Produktionsvorlage

    DocketXSL{{Docket XSL}} ---> Laufzettel
    Laufzettel --> Produktionsvorlage
    RulesetXML{{Ruleset XML}} ---> Regelsatz
    ExportXSL{{Export XSL}} ---> Regelsatz(<a href='https://github.com/kitodo/kitodo-production/wiki/Regelsatz-3.x'>Regelsatz</a>)
    Regelsatz --> Produktionsvorlage
    Produktionsvorlage <--> Projekte((Projekte))

    ImportXSL{{Import XSL}} ---> Abbildungsdatei
    Abbildungsdatei --> Importkonfiguration
    Importkonfiguration --> Projekte
    UnterordnerundMETS-Dateigruppen[Unterordner und METS-Dateigruppen] --> METSParameter
    Vorschau --> METSParameter
    Ordnerverwendung --> METSParameter
    METSParameter[METS Parameter] --> Projekte
    TechnischeDaten[Technische Daten] --> Projekte
    Details --> Projekte(<a href='https://github.com/kitodo/kitodo-production/wiki/Bearbeitung-Projekte-3.x'>Projekte</a>)
    Projekte --> Benutzer(<a href='https://github.com/kitodo/kitodo-production/wiki/Benutzer-3.x'>Benutzer</a>)

```

# Offene Themen

- Importkonfiguration 
  - [Projektauswahl und Katalogsuche](https://github.com/kitodo/kitodo-production/wiki/Projektauswahl-und-Katalogsuche) Parameter jenseits der Screenshots), 
  - [Massenimport](https://github.com/kitodo/kitodo-production/wiki/Massenimport)

- Schnittstellen/Import XSL -- Minimal Anleitung - PICA to Kitodo, Zusammenspiel mit Minimal-Regelsatz
  - https://github.com/kitodo/kitodo-production/wiki/effective-webwork-Dokumentation
  - https://github.com/kitodo/kitodo-production/wiki/SLUB-Dresden---Katalogimport

- Regelsatz --Minimaler Regelsatz, Kurzanleitung, Funktion; Erläuterung Wurzelelement (Benennung?), doctype
(https://github.com/kitodo/kitodo-production/wiki/Regelsatz-3.x)
-- Strukturelemente
-- use-Attribute
-- Metadaten
<!-- Anja -->

- Produktionsvorlage
-- Workflow
-- Regelsatz
-- docket.xsl (Doku Matthias erweitern, wie kommt man an Metadaten)
(https://github.com/kitodo/kitodo-production/wiki/Konfiguration-Laufzettel-in-Kitodo.Production-3)

- Export xsl (Benennung, Minimal-Konfiguration?, Beispielinstallation)
-- Fixes Export

# Seiten 2.x

* [[Berechtigungen]]
* [[Batches]]
* [[Benutzergruppen]]
* [[Berechtigungsstufen]]

<!--
[Bearbeitung Aufgabe](https://github.com/kitodo/kitodo-production/wiki/Bearbeitung-Aufgabe_3x)

[Bearbeitung Benutzer](https://github.com/kitodo/kitodo-production/wiki/Bearbeitung-Benutzer_3x)

[Bearbeitung Benutzergruppen](https://github.com/kitodo/kitodo-production/wiki/Bearbeitung-Benutzergruppen_3x)

[Bearbeitung Produktionsvorlage](https://github.com/kitodo/kitodo-production/wiki/Bearbeitung-Produktionsvorlage_3x)

[Bearbeitung Projekte](https://github.com/kitodo/kitodo-production/wiki/Bearbeitung-Projekte_3x)

[Benutzerkonfiguration](https://github.com/kitodo/kitodo-production/wiki/Benutzerkonfiguration_3x)

[KitodoScript](https://github.com/kitodo/kitodo-production/wiki/KitodoScript_3x)

[Scriptschritte](https://github.com/kitodo/kitodo-production/wiki/Metadaten-Skripte)-->
