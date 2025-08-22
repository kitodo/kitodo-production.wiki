Protokoll: Nils Reichert

Teilnehmende: André Hohmann, Armin Möller, Matthias Kissler, Anja Piller, Nils Reichert, Kerstin Wendt, Lole Westedt

# TOP 1 Verschiedenes
* Status hibernate: (s. auch Mail von Christoph an Matthias und Arved): 
  * Bugfixing muss noch geschehen, Wunsch nach baldigem Produktivgang bei Beschränkung auf zentrale Features
  * Projektsuche exakt und rechtstrunkiert (kann über die Datenbank erfolgen)
  * freie Suche über alle Felder nach Projekt genügt exakte Suche
  * Vorgangs-/Prozesssuche soll freier gestaltet werden (Suche über den Index) (s. auch https://github.com/kitodo/kitodo-production/issues/6553)
  * Tasksuche (Vorgänge, die sich in einem bestimmten Bearbeitungsschritt befinden) auch nur exakte Suche nach Aufgabenname über die Datenbank
  * Wunsch nach baldigem Release Candidate, um die Vorgaben intern auf Anwendbarkeit testen zu können
  * Neuer Issue von Christoph: https://github.com/kitodo/kitodo-production/issues/6602

* Zählung Mediendateien
  * Siehe: 
     * [Zählung von Mediendateien #6595](https://github.com/kitodo/kitodo-production/discussions/6595)
     * [Keine Synchronsierung zwischen Datenbank und Suchindex #6543](https://github.com/kitodo/kitodo-production/discussions/6543)
  * Besteht akuter Handlungsbedarf in einer Einrichtung? Soll Lösung 1 in [#6595](https://github.com/kitodo/kitodo-production/discussions/6543) umgesetzt werden? 
    * Lösung 1 kann angewendet werden. 
  * Wie beschrieben werden dadurch statistische Auswertungen verfälscht. Diese haben aber auch weiterführende Probleme bei Zahlen größer als 10.000, was mit ElasticSearch zusammenhängen könnte.

## Massenimport von Zeitungen
* Wie bekomme ich am besten den Überblick zu den Möglichkeiten des Massenimports für Zeitungsausgaben - Entwicklung von ULB Halle angestoßen und in Stabi aktiv genutzt?? (Frage von Kerstin)
* ist über XML-Dateien möglich
* wurde durch Matthias Ronge entwickelt
* https://github.com/kitodo/kitodo-production/pull/5640 und https://github.com/kitodo/kitodo-production/pull/5639 enthalten diese Funktion
* Beispieldateien und -regelsätze liegen in der SBB vor 

# TOP 2 Re-Import für die Massenbearbeitung (cont.)
* Wünschenswert wäre eine praktische Anleitung für die Umsetzung im eigenen Haus
* [[Massenabgleich-Protokoll---Idee-fürs-Community-Board]]
* Massenimport und -abgleich sollten im Hintergrund laufen können

* weitere Besprechung wegen Abwesenheit von Christoph vertagt


# TOP 3 Aktuelle neue Themen (vertagt)

## Sortierung Jahres-Vorgänge in Vorgang der Zeitung, LABEL-ORDERLABEL-Debatte - _weiter verschoben_
* https://github.com/kitodo/kitodo-production/pull/6421
  * keine Neuigkeiten bezüglich Aktualisierung der Diskussionen (André Hohmann)
  * [TYP, LABEL und ORDERLABEL in Überordnung speichern](https://github.com/kitodo/kitodo-production/discussions/6184)
  * [Anwendung der METS-Attribute LABEL und ORDERLABEL in Kitodo](https://github.com/kitodo/kitodo-production/discussions/6277)
* Es wird weiter an einer Konsolidierung der Diskussionsstränge gearbeitet

## Ideensammlung für API
* Nur lesend in der ersten Stufe?
* Ideensammlung aus Marburg für nächste Sitzung
* Armin: Benötigt werden vor allem aktuelle Statusabfragen und entsprechendes abarbeiten


# TOP 4 Organisatorisches
* nächstes Treffen CB: 22.08.
* aufzugreifende Themen: [Doku-Seite „Systembibliothekar“](https://github.com/kitodo/kitodo-production/wiki/Systembibliothekar%E2%80%90Dokumentation-(Konfiguration)), Themen fürs Community Board

## Mögliche Themen Community Board
* Perspektiven für Kitodo.Presentation
* Suchfunktionen mit Hibernate (RC abwarten)
* Unterschiedliche Zeitungs-Workflows
* Fehlende/defekte Funktionen aus Kitodo 2