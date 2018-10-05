Berechtigungsstufen dienen der Organisation der Berechtigungen von Nutzern. Wie in fast allen Programmen, gibt es Zugänge mit unterschiedlichen Berechtigungen, wie zum Beispiel der Zugang mit administrativen Rechten. Dieser Zugang erlaubt dem [Benutzer](https://github.com/kitodo/kitodo-production/wiki/Benutzer) umfassende Funktionen. Dieser Zugang sollte nur an bestimmte Nutzer vergeben werden. 

Neben Administratoren gibt es zwei weitere Berechtigungsstufen: 

| Berechtigungsstufe | Rechtebeschreibung |
|---|---|
| Einfache Nutzerberechtigung | Benutzergruppen mit dieser Berechtigungsstufe dürfen nur die ihnen zugewiesenen Aufgaben in Meine Aufgaben ausführen. Sie haben keine administrativen Berechtigungen, können aber in allen Vorgängen suchen und lesend (als Metadatenoperatoren auch schreibend) auf alle Metadaten zugreifen. |
| Verwaltung | Benutzergruppen mit dieser Berechtigungsstufe (auch als Benutzergruppe 'Prozessverwaltung' bezeichnet) haben Zugriff auf alle Aufgaben und Aktionen der einfachen und erweiterten Nutzerberechtigung und dürfen darüber hinaus Vorgänge administrieren. Diese Stufe umfasst: 
- _Neue Vorgänge aus Produktionsvorlagen erstellen_
- _Vorgänge bearbeiten_
- _Ändern des Status der Bearbeitung von Vorgängen_
- _Export/Import in das DMS_
| Administration  | Benutzergruppen mit dieser Berechtigungsstufe besitzen alle Rechte und Sichten - nur relevant für Administratoren. Dies beinhaltet alle Berechtigungen der Stufe "Verwaltung" sowie zusätzlich das Anlegen und Verwalten der: 
- _Produktionsvorlagen_
- _Benutzer und Benutzergruppen_
- _Projekte_
- _Metadatenregelsätze_
- _LDAP-Gruppen und deren Anbindung_
- _serielles Bearbeiten mehrerer Vorgänge mit GoobiScript_