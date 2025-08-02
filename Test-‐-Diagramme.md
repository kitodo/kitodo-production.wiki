# Flowchart
## Version 1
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

## Version 2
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

## Version 3
```mermaid
flowchart TD

    2000[Produktionsvorlage]
    3000((Benutzer))
    500((Projekte))


    12[Rollen] --> 3000
    11[Berechtigungen] --> 12
    12[Rollen] --> 27
    27[Aufgaben] --> 26
    26[Workflow] --> 2000

    200{{Ruleset XML}} --> 240
    201{{Export XSL}} --> 240
    240[Regelsatz] --> 2000
    210{{Docket XSL}} --> 220
    220[Laufzettel] --> 2000


    59[Details] --> 500
    54[Technische Daten] --> 500
    101[Vorschau] --> 100
    102[Ordnerverwendung] --> 100
    103[Unterordner und METS-Dateigruppen] --> 100
    100[METS Parameter] --> 500
    510{{Import XSL}} --> 520
    520[Abbildungsdatei] --> 530
    530[Importkonfiguration] --> 500
    2000 --> 500
    500 ----> 3000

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
