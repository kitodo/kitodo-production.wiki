# Flowchart
## Version 1
```mermaid
flowchart TD
    1[Workflow]
    1  --> 2[Produktionsvorlage]
    3{{Laufzettel}} --> 2[Produktionsvorlage]
    5{{Regelsatz}} --> 2[Produktionsvorlage]
    4((Projekte)) --> 2[Produktionsvorlage]
    4((Projekte)) -->6[Importkonfiguration] 
    6[Importkonfiguration] -->7[Abbildungsdatei]
    7[Abbildungsdatei] -->8{{Import XSL}}
    9[Aufgaben] --> 1[Workflow]
    10[Rollen] --> 9[Aufgaben]
    11[Berechtigungen] --> 10[Rollen]
    10[Rollen] --> 12((Benutzer)) 
    12((Benutzer)) --> 4((Projekte))
    4((Projekte)) -->13[Technische Daten]
    4((Projekte)) -->14[METS Parameter]
    14[METS Parameter] -->15[Unterordner und METS-Dateigruppen]
    14[METS Parameter] -->16[Ordnerverwendung]
    14[METS Parameter] -->17[Vorschau]
```

## Version 2
```mermaid
flowchart TD
    1[Workflow]
    18{{Docket XSL}} --> 3{{Laufzettel}}
    3[Laufzettel] --> 2[Produktionsvorlage]
    19{{Ruleset XML}} -->5[Regelsatz]
    20{{Export XSL}} -->5[Regelsatz]
    5[Regelsatz] --> 2[Produktionsvorlage]
    1  --> 2[Produktionsvorlage]
    7[Abbildungsdatei] -->6[Importkonfiguration]
    8{{Import XSL}} -->7[Abbildungsdatei]
    9[Aufgaben] --> 1[Workflow]
    10[Rollen] --> 9[Aufgaben]
    11[Berechtigungen] --> 10[Rollen]
    10[Rollen] --> 12((Benutzer)) 
    12((Benutzer)) --> 4((Projekte))
    4((Projekte)) --> 2[Produktionsvorlage]
    6[Importkonfiguration] -->4((Projekte))
    14[METS Parameter] -->4((Projekte))
    13[Technische Daten] -->4((Projekte))
    15[Unterordner und METS-Dateigruppen] -->14[METS Parameter]
    16[Ordnerverwendung] -->14[METS Parameter]
    17[Vorschau] -->14[METS Parameter]
```


# Mindmap
```mermaid
mindmap
  root[Workflow]
    Produktionsvorlage
        {{Laufzettel}}
        {{Regelsatz}}
            {{Export-XSL}}
        ((Projekte))
            Technische Daten
            METS Parameter
                Unterordner und METS-Dateigruppen
                Ordnerverwendung
                Vorschau
            Importkonfiguration
                Abbildungsdatei
                    {{Import XSL}}
    Aufgaben
      Rollen
        ((Benutzer))
        Berechtigungen
```
