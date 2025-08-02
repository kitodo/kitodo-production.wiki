# Flowchart

## Version 1
```mermaid
flowchart TD

    7000[Produktionsvorlage]
    8000((Projekte))
    9000((Benutzer))

    10[Berechtigungen] --> 11
    11[Rollen] --> 9000
    11[Rollen] --> 12
    12[Aufgaben] --> 13
    13[Workflow] --> 7000

    30{{Docket XSL}} ---> 31
    31[Laufzettel] --> 7000
    20{{Ruleset XML}} ---> 25
    21{{Export XSL}} ---> 25
    25[Regelsatz] --> 7000
    7000 <--> 8000

    510{{Import XSL}} ---> 520
    520[Abbildungsdatei] --> 530
    530[Importkonfiguration] --> 8000
    301[Vorschau] --> 400
    302[Ordnerverwendung] --> 400
    303[Unterordner und METS-Dateigruppen] --> 400
    400[METS Parameter] --> 8000
    54[Technische Daten] --> 8000
    59[Details] --> 8000
    8000 <--> 9000

```

## Version 2
```mermaid
flowchart LR

    7000[Produktionsvorlage]
    8000((Projekte))
    9000((Benutzer))

    10[Berechtigungen] --> 11
    11[Rollen] --> 9000
    11[Rollen] --> 12
    12[Aufgaben] --> 13
    13[Workflow] --> 7000

    30{{Docket XSL}} ---> 31
    31[Laufzettel] --> 7000
    20{{Ruleset XML}} ---> 25
    21{{Export XSL}} ---> 25
    25[Regelsatz] --> 7000
    7000 <--> 8000

    510{{Import XSL}} ---> 520
    520[Abbildungsdatei] --> 530
    530[Importkonfiguration] --> 8000
    301[Vorschau] --> 400
    302[Ordnerverwendung] --> 400
    303[Unterordner und METS-Dateigruppen] --> 400
    400[METS Parameter] --> 8000
    54[Technische Daten] --> 8000
    59[Details] --> 8000
    8000 <--> 9000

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
