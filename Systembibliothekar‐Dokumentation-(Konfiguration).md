# Allgemeine Informationen

Weitere Informationen für [Anwender](https://github.com/kitodo/kitodo-production/wiki/Anwenderdokumentation-(Benutzung)) oder [Entwickler](https://github.com/kitodo/kitodo-production/wiki/Hinweise-f%C3%BCr-Entwickler)

# 1. **Administrative Aufgaben in Kitodo.Production 3.x**

In diesem Abschnitt werden die wichtigsten administrativen Aufgaben beschrieben.

[Batches](https://github.com/kitodo/kitodo-production/wiki/Batches_3x)

[Benutzergruppen](https://github.com/kitodo/kitodo-production/wiki/Benutzergruppen_3x)

[Berechtigungsstufen](https://github.com/kitodo/kitodo-production/wiki/Berechtigungsstufen_3x)

[[Benutzer 3.x]]

[[Berechtigungen und Rollen 3.x]]

[[Bearbeitung Projekte 3.x]]

# 2. Administrative Aufgaben, Konfiguration und Eigenschaften

In diesem Abschnitt werden Informationen zu administrativen Aufgaben verzeichnet. Dies betrifft Funktionen, die über die reinen Anwenderfunktionen wie das Anlegen der Vorgänge und das Bearbeiten der Metadaten hinausgehen, jedoch nicht unbedingt von der IT betreut werden müssen. Es kann sogar von Vorteil sein, wenn eine Person aus dem Anwenderbereich einige dieser Aufgaben übernimmt. Dazu zählen zum Beispiel die Nutzeradministration und das Ausführen einiger Scripte. Die Aufgabenzuweisung obliegt natürlich jeder Einrichtung. Hier werden auch Hinweise aufgeführt, die durch die praktische Arbeit mit Kitodo.Production entstanden sind.

<!--
[Bearbeitung Aufgabe](https://github.com/kitodo/kitodo-production/wiki/Bearbeitung-Aufgabe_3x)

[Bearbeitung Benutzer](https://github.com/kitodo/kitodo-production/wiki/Bearbeitung-Benutzer_3x)

[Bearbeitung Benutzergruppen](https://github.com/kitodo/kitodo-production/wiki/Bearbeitung-Benutzergruppen_3x)

[Bearbeitung Produktionsvorlage](https://github.com/kitodo/kitodo-production/wiki/Bearbeitung-Produktionsvorlage_3x)

[Bearbeitung Projekte](https://github.com/kitodo/kitodo-production/wiki/Bearbeitung-Projekte_3x)

[Benutzerkonfiguration](https://github.com/kitodo/kitodo-production/wiki/Benutzerkonfiguration_3x)

[KitodoScript](https://github.com/kitodo/kitodo-production/wiki/KitodoScript_3x)

[Scriptschritte](https://github.com/kitodo/kitodo-production/wiki/Metadaten-Skripte)-->

## Berechtigungen und Rollen

* [Berechtigungen](https://github.com/kitodo/kitodo-production/wiki/Berechtigungen)
* [Rechte (Berechtigungen) und Rollen](https://github.com/kitodo/kitodo-production/wiki/Rechte-(Berechtigungen)-und-Rollen)
* [SLUB Dresden Rollen](https://github.com/kitodo/kitodo-production/wiki/SLUB-Dresden-Rollen)
* [SUB Hamburg Rollen](https://github.com/kitodo/kitodo-production/wiki/SUB-Hamburg-Rollen)

## Konfigurationsdateien

* [Regelsatz 3.x](https://github.com/kitodo/kitodo-production/wiki/Regelsatz-3.x)
* [Konfiguration Laufzettel in Kitodo.Production 3](https://github.com/kitodo/kitodo-production/wiki/Konfiguration-Laufzettel-in-Kitodo.Production-3)
* [Workflow-Editor](https://github.com/kitodo/kitodo-production/wiki/Workflow-Editor)

## Weitere Informationen

[Metadaten Skripte](https://github.com/kitodo/kitodo-production/wiki/Metadaten-Skripte)

[Vorgänge löschen](https://github.com/kitodo/kitodo-production/wiki/Vorgänge-löschen)


# Flowchart Konfiguration
In folgender Flowchart werden die Zusammenhänge und Abhängigkeiten der Konfiguration-Elemente dargestellt.  

```mermaid
flowchart LR

    Berechtigungen --> Rollen
    Rollen --> Benutzer((Benutzer))
    Rollen --> Aufgaben
    Aufgaben --> Workflow
    Workflow --> Produktionsvorlage

    DocketXSL{{Docket XSL}} ---> Laufzettel
    Laufzettel --> Produktionsvorlage
    RulesetXML{{Ruleset XML}} ---> Regelsatz
    ExportXSL{{Export XSL}} ---> Regelsatz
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
    Details --> Projekte
    Projekte --> Benutzer

```


# Offene Themen

- Workflow 
  * [Dokumentation 3.x](https://github.com/kitodo/kitodo-production/wiki/Kitodo%E2%80%90Workflow-3.x)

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

- Projekt (METS-Parameter-Dokumentation, Image-Konfiguration)
  - [Bearbeitung Projekte 3.x](https://github.com/kitodo/kitodo-production/wiki/Bearbeitung-Projekte-3.x)

- Benutzer 
  - [Benutzer 3.x](https://github.com/kitodo/kitodo-production/wiki/Benutzer-3.x)

- Rollen/Berechtigungen <!--(Neue Berechtigungen? Release Notes? Dokumentation aller Berechtigungen, Erläuterung; Abgrenzung von Workflow-Rechten für Aufgaben)--> 
  - [Rechte (Berechtigungen) und Rollen](https://github.com/kitodo/kitodo-production/wiki/Berechtigungen-und-Rollen-3.x)

- Export xsl (Benennung, Minimal-Konfiguration?, Beispielinstallation)
-- Fixes Export


