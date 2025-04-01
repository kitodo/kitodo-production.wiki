# Flowchart
```mermaid
flowchart TD
    1([Workflow])
    1  --> 2[Produktionsvorlage]
    3{{Laufzettel}} --> 2[Produktionsvorlage]
    5{{Regelsatz}} --> 2[Produktionsvorlage]
    4((Projekte)) --> 2[Produktionsvorlage]
    4((Projekte)) -->6[Importkonfiguration] 
    6[Importkonfiguration] -->7[Abbildungsdatei]
    7[Abbildungsdatei] -->8{{Import XSL}}
    9[Aufgaben] --> 1([Workflow])
    10[Rollen] --> 9[Aufgaben]
    11[Berechtigungen] --> 10[Rollen]
    12((Benutzer)) --> 10[Rollen]
```

# Mindmap
```mermaid
mindmap
  root(Workflow)
    Produktionsvorlage
        {{Laufzettel}}
        {{Regelsatz}}
            {{Export-XSL}}
        ((Projekte))
            Importkonfiguration
                Abbildungsdatei
                    {{Import XSL}}
    Aufgaben
      Rollen
        ((Benutzer))
        Berechtigungen
```
