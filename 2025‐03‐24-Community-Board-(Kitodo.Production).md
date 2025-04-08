Teilnehmende: Christoph Bartmann

Protokoll: André Hohmann, Christoph Bartmann, Matthias Kissler, Armin Möller, Kerstin Wendt, Anja Piller, Nils Reichert

# TOP 1 Szenariensammlung für automatisches Anlegen und Anliefern vom Scanner, Kitodo-API
* Die UB Braunschweig sondiert mit Dienstleister die automatische Anlieferung vom Scanner an Kitodo. Ziel ist, existierende Kitodo Vorgänge automatisiert mit den Bilddaten zu beliefern. Das Verfahren befindet sich noch in der Evaluation.
* Prozessautomatisierung wie diese würden insbesondere von einer Kitodo-API profitieren. Die SUB Hamburg sammelt generelle Use Cases für eine Kitodo API.

# TOP 2 Aktuelle neue Themen
## Sortierung Jahres-Vorgänge in Vorgang der Zeitung, LABEL-ORDERLABEL-Debatte
* https://github.com/kitodo/kitodo-production/pull/6421
  * keine Neuigkeiten bezüglich Aktualisierung der Diskussionen (André Hohmann)
  * [TYP, LABEL und ORDERLABEL in Überordnung speichern](https://github.com/kitodo/kitodo-production/discussions/6184)
  * [Anwendung der METS-Attribute LABEL und ORDERLABEL in Kitodo](https://github.com/kitodo/kitodo-production/discussions/6277)
* Es wird weiter an einer Konsolidierung der Diskussionsstränge gearbeitet

## Validierung beim Import von Metadaten
* https://github.com/kitodo/kitodo-production/issues/5932
* Zur Behebung des Issues wird eine server-seitige Lösung implementiert, wie bei der Validierung im Metadateneditor
* Dadurch können auch weitere Regelsatz-Regeln validiert werden, allerdings entfällt die Markierung invalider Felder durch einen roten Hintergrund
* Pull Request ist mittlerweile integriert: https://github.com/kitodo/kitodo-production/pull/6471
* Institutionen, die zum Zeitpunkt der Anlage des Vorgangs keine vollständig validen Daten haben, können die Validierung optional ausschalten - https://github.com/kitodo/kitodo-production/pull/6497
* Änderungen müssen noch dokumentiert werden

# TOP 3 Paginierungseditor
* Issue Entwicklungsfond wurde durch die Mitglieder-Institutionen zur Umsetzung angenommen:
https://github.com/kitodo/kitodo-production/issues/6455


# TOP 4 Doku-Hackathon
* Am 31.3./01.04. fand in Hamburg ein Dokutreffen des Kitodo-Community Boards ein. Beschlossen wurde eine grundsätzliche Überarbeitung der Kitodo-Dokumentation, die in den kommenden Wochen umgesetzt wird.

# TOP 6 Re-Import für die Massenbearbeitung
* Die SBB arbeitet eine Konzept für die Visualisierung eines Massenupdates von mehreren Vorgängen per Katalog-Reimport aus.
* Beim Re-Import von Personen-Metadaten kommt es aktuell noch zu Problemen: https://github.com/kitodo/kitodo-production/issues/6473
    
# TOP 7 Verschiedenes
- Zeitungsvorgänge Massenimport: Der Pull Request zum Massenimport von Zeitungsvorgängen mit Metadaten ist weiterhin im Review https://github.com/kitodo/kitodo-production/pull/6390

# TOP 8 Organisatorisches
* nächstes Treffen CB: 05.05.2025
