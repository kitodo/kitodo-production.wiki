# Flowchart

## Version 1
```mermaid
flowchart TD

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

## Version 2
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


## Version 3
```mermaid
flowchart TD
    1[Workflow]
    1  --> 2[Produktionsvorlage]
    3{{Laufzettel}} -- Testtext --> 2[Produktionsvorlage]
    5{{Regelsatz}} --> 2[Produktionsvorlage]
    4((Projekte)) --> 2[Produktionsvorlage]
    4((Projekte)) -->6[Importkonfiguration] 
    6[Importkonfiguration] -->7[Abbildungsdatei]
    7[Abbildungsdatei] -->8{{Import XSL}}
    9[Aufgaben] --> 1[Workflow]
    10[Rollen] --> 9[Aufgaben]
    11[Berechtigungen] <--> 10[Rollen]
    10[Rollen] --> 12((Benutzer)) 
    12((Benutzer)) --> 4((Projekte))
    4((Projekte)) -->13[Technische Daten]
    4((Projekte)) -->14[METS Parameter]
    14[METS Parameter] -->15[Unterordner und METS-Dateigruppen]
    14[METS Parameter] -->16[Ordnerverwendung]
    14[METS Parameter] -->17[Vorschau]
```

## Version 4
```mermaid
flowchart TD

    21{{Docket XSL}} --> 22{{Laufzettel}}
    22[Laufzettel] --------> 20[Produktionsvorlage]
    23{{Ruleset XML}} --> 24[Regelsatz]
    25{{Export XSL}} --> 24[Regelsatz]
    24[Regelsatz] --------> 20[Produktionsvorlage]

    51{{Import XSL}} --> 52[Abbildungsdatei]
    52[Abbildungsdatei] --> 53[Importkonfiguration]
    53[Importkonfiguration] --> 50((Projekte))
    54[Technische Daten] ---> 50((Projekte))
    55[Unterordner und METS-Dateigruppen] -->56[METS Parameter]
    57[Ordnerverwendung] --> 56[METS Parameter]
    58[Vorschau] --> 56[METS Parameter]
    56[METS Parameter] --> 50((Projekte))
    50((Projekte)) <--> 20[Produktionsvorlage]
    50((Projekte)) --------> 10((Benutzer))

    12[Rollen] -------> 10((Benutzer))
    11[Berechtigungen] --> 12[Rollen]
    12[Rollen] --> 27[Aufgaben]
    27[Aufgaben] --> 26[Workflow]

    26[Workflow] ---> 20[Produktionsvorlage]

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
