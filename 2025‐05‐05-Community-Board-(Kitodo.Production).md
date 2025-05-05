Protokoll: Kerstin Wendt

Teilnehmende: André Hohmann, Christoph Bartmann, Matthias Kissler, Armin Möller, Kerstin Wendt, Anja Piller, Nils Reichert

# TOP 1 Beteiligung des CB an der Mitgliederversammlung auf der BiblioCon
* Wer wird in Bremen dabei sein? Welche guten Geschichten könnten wir von uns erzählen? (Reimport von Katalogdaten, 2 erfolgreiche Issues im Entwicklungsfonds)

# Top 2 Einschätzung Hibernate-Entwicklung

# TOP 3 Doku-Hackathon
* Am 31.3./01.04. fand in Hamburg ein Dokutreffen des Kitodo-Community Boards ein. Beschlossen wurde eine grundsätzliche Überarbeitung der Kitodo-Dokumentation, die in den kommenden Wochen umgesetzt wird.
* Einzelaufgaben dokumentiert?
* kwendt: Rückfragen zu Entwicklerseite & Anwenderdokuseite - what's my job
* kwendt: Berechtigungen - review/Mitdenken bei Basiskonfiguration? - SLUB-Seite zu den Rollen angemessen aktuell?

# TOP 4 Szenariensammlung für automatisches Anlegen und Anliefern vom Scanner, Kitodo-API
* Die UB Braunschweig sondiert mit Dienstleister die automatische Anlieferung vom Scanner an Kitodo. Ziel ist, existierende Kitodo Vorgänge automatisiert mit den Bilddaten zu beliefern. Das Verfahren befindet sich noch in der Evaluation.
* Prozessautomatisierung wie diese würden insbesondere von einer Kitodo-API profitieren. Die SUB Hamburg sammelt generelle Use Cases für eine Kitodo API. - immer noch nicht in Angriff genommen ...

# TOP 5 Aktuelle neue Themen 
## Sortierung Jahres-Vorgänge in Vorgang der Zeitung, LABEL-ORDERLABEL-Debatte
* https://github.com/kitodo/kitodo-production/pull/6421
  * keine Neuigkeiten bezüglich Aktualisierung der Diskussionen (André Hohmann)
  * [TYP, LABEL und ORDERLABEL in Überordnung speichern](https://github.com/kitodo/kitodo-production/discussions/6184)
  * [Anwendung der METS-Attribute LABEL und ORDERLABEL in Kitodo](https://github.com/kitodo/kitodo-production/discussions/6277)
* Es wird weiter an einer Konsolidierung der Diskussionsstränge gearbeitet

## Validierung beim Import von Metadaten - _erledigt, oder?_
* https://github.com/kitodo/kitodo-production/issues/5932
* Zur Behebung des Issues wird eine server-seitige Lösung implementiert, wie bei der Validierung im Metadateneditor
* Dadurch können auch weitere Regelsatz-Regeln validiert werden, allerdings entfällt die Markierung invalider Felder durch einen roten Hintergrund
* Pull Request ist mittlerweile integriert: https://github.com/kitodo/kitodo-production/pull/6471
* Institutionen, die zum Zeitpunkt der Anlage des Vorgangs keine vollständig validen Daten haben, können die Validierung optional ausschalten - https://github.com/kitodo/kitodo-production/pull/6497
* Änderungen müssen noch dokumentiert werden


# TOP 6 Re-Import für die Massenbearbeitung
* Die SBB arbeitet eine Konzept für die Visualisierung eines Massenupdates von mehreren Vorgängen per Katalog-Reimport aus.
* Beim Re-Import von Personen-Metadaten kommt es aktuell noch zu Problemen: https://github.com/kitodo/kitodo-production/issues/6473 - _gelöst?_
    
# TOP 7 Verschiedenes
* Zeitungsvorgänge Massenimport: Der Pull Request zum Massenimport von Zeitungsvorgängen mit Metadaten ist weiterhin im Review https://github.com/kitodo/kitodo-production/pull/6390 - _Status unverändert? Von wem beauftragt?_
* Idee/Anliegen für ein Community-Treffen? Nachfrage aus der LMU

# TOP 8 Organisatorisches
* nächstes Treffen CB: 13.6. 9h
