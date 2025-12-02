⚠️ **Diese Seite beschreibt die Such- und Filterfunktionen von Production 3.0 − 3.8. Informationen zur Suche in Production 3.9 finden Sie unter [[Suchen und filtern]].** ⚠️

## Einfache Suche

Die Einfache Suche befindet sich neben dem Kitodo-Logo und ist immer verfügbar. Die einfache Suche erlaubt es Vorgänge anhand verschiedener Informationen zu finden. Die Suchtreffer verschiedener Merkmale werden dabei gemischt. Folgende Merkmale werden durchsucht:

| Merkmal | Beispiele |
| ----------- | --------- |
| Vorgangstitel | Eine Suche nach `Vorgang` findet Vorgänge mit den Titeln <code>Der <b>Vorgang</b>stitel</code> und <code>Bearbeitungs<b>vorgang</b></code> aber nicht <code>Die Vorg<b>ä</b>nge</code>. |
| Projekttitel | Eine Suche nach `Projekt` findet alle Vorgänge der Projekte <code>Das <b>Projekt</b></code> oder <code>Demo<b>projekt</b></code>. |
| Metadaten | Eine Suche nach `Henrico Lederlino` findet alle Vorgänge, die die beiden Worte `Henrico` und `Lederlino` in den Metadaten enthalten, z.B. als Teil eines Namens <code>Johanni <b>Henrico Lederlino</b></code>. |
| ID des Vorgangs | Eine Suche nach `1234` findet den Vorgang mit der Id `1234`. |
| Kommentare | Eine Suche nach `Meldung` findet alle Vorgänge, die einen Kommentar mit einer Nachricht wie <code>Das ist eine Korrektur<b>meldung</b>!</code> haben. |

ℹ️ **Hinweise**: 

* Die einfache Suche mischt Treffer verschiedener Merkmale. Eine Suche nach `1234` findet also nicht nur den Vorgang mit der Id `1234`, sondern auch Vorgänge die `1234` im Vorgangstitel, dem Projekttitel oder den Metadaten enthalten. Eine ausschließliche Suche nach der Id eines Vorgangs kann nur mit Hilfe der [Erweiterten Suche](#erweiterte-suche) bzw. eines [individuellen Filters](#individuelle-filter) geschehen.
* Bis einschließlich Version 3.4.3 konnten Vorgänge und Projekte nur unter Beachtung der Groß- und Kleinschreibung gefunden werden.
* Es sind auch Metadaten der Strukturelemente suchbar. 
* Die Trefferseite unterscheidet sich von der filterbaren Liste der Vorgänge und Aufgaben, siehe [Individuelle Filter](#individuelle-filter). 

Auf der Trefferseite wird/werden

* oben der Suchterm angezeigt
* in der rechten Spalte je nach Berechtigungen Aktionen angeboten, wie die Verlinkung ins Homeverzeichnis oder das Öffnen des Metadateneditors
* unter der Liste Aktionen, Statistische Auswertungen und weitere Filter angeboten

![kitodo_suche_filter](https://user-images.githubusercontent.com/66619864/174027156-2baabebf-eade-4ba1-bc05-96c1b2c194a3.jpg)

## Erweiterte Suche

Die Schaltfläche zur Erweiterten Suche ist unter "Vorgänge" und "Aufgaben" rechts neben dem Filter verfügbar. 

![kitodo_suche_erweitert](https://user-images.githubusercontent.com/66619864/174081226-87f09dad-96bb-4286-89cd-e9faa084c5c6.jpg)

Mit Hilfe des Formulars zur Erweiterten Suche können einfache Kriterien angegeben werden, um die Liste der Aufgaben und Vorgänge zu filtern.

![kitodo_suche_erweitert2](https://user-images.githubusercontent.com/66619864/174081380-23efdc5c-c1da-4212-bac5-78e989496e2b.jpg)

Folgende Merkmale können einzeln oder in Kombination zum Filtern aller Aufgaben oder Vorgänge genutzt werden.

| Merkmal | Beschreibung |
| ------- | ------------ |
| Vorgangstitel | In diesem Feld kann nach Bestandteilen des Vorgangstitels gesucht werden. So kann der Titel `chemad_349699747-1936000`  auch mit der Eingabe `chemad 1936` gefunden werden. |
| Projekt | In dieser Dropdown-Liste kann ein Projekt ausgewählt werden, auf das die Suche beschränkt wird. |
| Vorgangseigenschaft | In der Dropdown-Liste kann eine Vorgangseigenschaft ausgewählt werden, die nach dem Wert durchsucht wird, der in das Eingabefeld rechts daneben eingegeben wird. |
| Aufgabenstatus | In der ersten Dropdown-Liste kann der Status ausgewählt werden, den die Aufgabe haben soll, welche in der zweiten Dropdown-Liste ausgewählt wird. |
| ID | In das Eingabefeld kann die ID eines bestimmten Vorgangs eingegeben werden |

Weitere Optionen:
- *Deaktivierte Projekte zeigen*: Wird das Häkchen gesetzt, werden auch Vorgänge von deaktivierten Projekten angezeigt.
- *Abgeschlossene Vorgänge zeigen*: Wird das Häkchen gesetzt, werden auch Vorgänge angezeigt, die schon abgeschlossen sind.

## Individuelle Filter

Ein individueller Filter erlaubt es Vorgänge und Aufgaben nach komplexen Kriterien zu durchsuchen. Der Filter ist unter "Vorgänge" und "Aufgaben" oben rechts verfügbar.

![kitodo_filter](https://user-images.githubusercontent.com/66619864/174022513-2448b6ba-90f4-40f5-8f7c-0908c1478252.jpg)

Ein Filter besteht aus ein oder mehreren Filterkriterien, die als Und-Verknüpfung kombiniert werden. D.h. ein Vorgang oder eine Aufgabe muss auf jedes der Filterkriterien zutreffen um gelistet zu bleiben. Filterkriterien werden mit Anführungszeichen umschlossen. Der folgende Beispielfilter listet alle Vorgängen des Projekts `Demoprojekt` auf, welche `Scanning`-Aufgaben im Zustand `inwork` (in Bearbeitung) haben:

`"project:Demoprojekt" "stepinwork:Scanning"`

Eine Beschreibung der möglichen Filterkriterien kann der [Anwenderdokumentation für Kitodo 2.X zur Suche mit Filtern](https://github.com/kitodo/kitodo-production/wiki/Suche-und-Filtern) entnommen werden.

#### Filteralternativen (Oder-Verknüpfung von Filterkriterien)

Ab Version 3.5.0 können zusätzlich mehrere Alternativen für Filterkriterien angegeben werden. Alternativen werden mit dem Zeichen "|" voneinander getrennt und optional mit Klammern umschlossen. Der folgende Beispielfilter listet alle Vorgänge des Projekts `Demoprojekt` oder `Beispielprojekt`, welche `Scanning`-Aufgaben im Zustand `inwork` (in Bearbeitung) haben:

`"project:Demoprojekt | project:Beispielprojekt" "stepinwork:Scanning"`

Im Falle dass ein Filterwert (z.B. ein Projektname) das Zeichen "|" enthält und im Filter verwendet werden soll, kann die Filteralternative mit Klammern wie folgt umschlossen werden:

`"project:Demoprojekt | (project:Name mit | im Titel)"`

#### Negierte Filterkriterien

Alle Filterkrierien können negiert werden, indem dem Filter ein Minus (`-`) vorangestellt wird. Der folgende Beispielfilter listet Vorgänge auf, die nicht dem Projekt `Demoprojekt` zugeordnet sind und `Scanning`-Aufgaben im Zustand `inwork` (in Bearbeitung) haben:

`"-project:Demoprojekt" "stepinwork:Scanning"`

Filterkriterien und -alternativen können beliebig miteinander kombiniert werden. Ein komplexer Beispielfilter könnte so aussehen:

`"project:Demoprojekt | projekt:Beispielprojekt" "-process:UnschönerVorgang" "property:Erscheinungsort:Magdeburg"`

Als Ergebnis werden alle Vorgänge der Projekte `Demoprojekt` und `Beispielprojekt` gelistet, die nicht den Vorgangstitel `UnschönerVorgang` haben, aber als Vorgangseigenschaft `Erscheinungsort` den Wert `Magdeburg` haben müssen.