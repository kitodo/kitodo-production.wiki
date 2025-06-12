Protokoll: Kerstin Wendt

Teilnehmende: Christoph Bartmann, Matthias Kissler, Armin Möller, Kerstin Wendt, Anja Piller, Nils Reichert

# TOP 1 Beteiligung des CB an der Mitgliederversammlung auf der BiblioCon
* Welche guten Geschichten könnten wir von uns erzählen? (Reimport von Katalogdaten => differenzierte Leistungsbeschreibung, 2 erfolgreiche Issues im Entwicklungsfonds / Einsatz für Usability, Austausch mit dem Entwickler zur neuen Suche mit dem hibernate-Framework, Dokutreffen in Hamburg)
* Anja & Kerstin überlegen sich einen Beitrag

# Top 2 Einschätzung Hibernate-Entwicklung
Christoph stellt die jüngsten Erfolge bei der Performance vor - validiert von Henning Gerhardt in einem Testsystem mit 800.000 Vorgängen. Indexaufbau mit 45 Minuten sogar schneller als vorher mit Elasticsearch. Arved wird zeitnah einen Release Candidate rausbringen in der Hoffnung, dass größere Häuser mittesten.

# TOP 3 Doku-Hackathon
* Am 31.3./01.04. fand in Hamburg ein Dokutreffen des Kitodo-Community Boards ein. Beschlossen wurde eine grundsätzliche Überarbeitung der Kitodo-Dokumentation für die systembibliothekarische Perspektive, die in den kommenden Wochen umgesetzt wird - siehe Liste der relevanten [Themen](https://github.com/kitodo/kitodo-production/wiki/Systembibliothekar%E2%80%90Dokumentation-(Konfiguration))
* bisher verteilte Einzelaufgaben: Christoph - Workflow, Benutzerverwaltung - Matthias, Regelsatzthema - Anja, Berechtigungskonzept - Kerstin, Projektkonfiguration - André
* Es lohnt die Fortsetzung der Arbeit am [Schaubild](https://github.com/kitodo/kitodo-production/wiki/Test-%E2%80%90-Diagramme) 

# TOP 4 Szenariensammlung für automatisches Anlegen und Anliefern vom Scanner, Kitodo-API
* Die UB Braunschweig und die USB Köln sondieren mit der Firma Imageware die automatische Anlieferung vom Scanner an Kitodo. Ziel ist, existierende Kitodo Vorgänge automatisiert mit den Bilddaten zu beliefern. Das Verfahren befindet sich noch in der Evaluation.
* Prozessautomatisierung wie diese würden insbesondere von einer Kitodo-API profitieren. 
* Anders als ActiveMQ könnte eine API die relevante ID/Vorgangskennung, ID eines Schrittes und andere Parameter wie Name des Dateiverzeichnisses für tif-Bilder für einen Prozess aus der Datenbank ermitteln.

# TOP 5 Aktuelle neue Themen 
## Sortierung Jahres-Vorgänge in Vorgang der Zeitung, LABEL-ORDERLABEL-Debatte - _weiter verschoben_
* https://github.com/kitodo/kitodo-production/pull/6421
  * keine Neuigkeiten bezüglich Aktualisierung der Diskussionen (André Hohmann)
  * [TYP, LABEL und ORDERLABEL in Überordnung speichern](https://github.com/kitodo/kitodo-production/discussions/6184)
  * [Anwendung der METS-Attribute LABEL und ORDERLABEL in Kitodo](https://github.com/kitodo/kitodo-production/discussions/6277)
* Es wird weiter an einer Konsolidierung der Diskussionsstränge gearbeitet

## Validierung beim Import von Metadaten - umgesetzt
* https://github.com/kitodo/kitodo-production/issues/5932
* Zur Behebung des Issues wird eine server-seitige Lösung implementiert, wie bei der Validierung im Metadateneditor
* Dadurch können auch weitere Regelsatz-Regeln validiert werden, allerdings entfällt die Markierung invalider Felder durch einen roten Hintergrund
* Pull Request ist mittlerweile integriert: https://github.com/kitodo/kitodo-production/pull/6471
* Institutionen, die zum Zeitpunkt der Anlage des Vorgangs keine vollständig validen Daten haben, können die Validierung optional ausschalten - https://github.com/kitodo/kitodo-production/pull/6497
* Änderungen müssen noch dokumentiert werden

# TOP 6 Re-Import für die Massenbearbeitung
* Die SBB arbeitet eine Konzept für die Visualisierung eines Massenupdates von mehreren Vorgängen per Katalog-Reimport aus. Nach Verfeinerung im CB eine Aufwandsschätzung bei Dienstleistern einholen für anschließende Sondierung von Finanzierungsmöglichkeiten.
* Das Verschieben der Bearbeitung einer umfangreichen Menge in einen Hintergrundprozess wie beim EAD-Import mitdenken!
* Protokollierung von (welchen?) Auffälligkeiten analog zum allgemeinen Massenimport, wo eine nachvollziehbare Protokollierung auch noch fehlt, in einer vergleichbaren Abruffunktion innerhalb des Taskmanagers umsetzen. Austausch mit Entwicklern suchen zum Ausbau der Fehlerprotokollierung im Taskmanager etc.
    
# TOP 7 Verschiedenes
* Zeitungsvorgänge Massenimport: Der [Pull Request zum Massenimport von Zeitungsvorgängen](https://github.com/kitodo/kitodo-production/pull/6390) mit Metadaten ist für Version 3.8.3 vorgesehen 
* Idee/Anliegen für ein Community-Treffen? Noch keine griffige Idee für ein Thema der AnwenderInnen
* SBB setzt gerade mit Erfolg [Imagevalidierung](https://github.com/kitodo/kitodo-production/pull/6505) und [Import von Katalogdaten für Strukturelemente](https://github.com/kitodo/kitodo-production/pull/6443) um.
* Die WLB hat den [Massenimport von Vorgängen ohne Katalogreferenz](https://github.com/kitodo/kitodo-production/issues/6391) beauftragt.

# TOP 8 Organisatorisches
* nächstes Treffen CB: 13.6. 9h
* aufzugreifende Themen: Ideensammlung API in Stufe 1 (nur lesend?), Massen-Reimport in Verbindung mit einer übergreifenden Idee für ein zweckmäßiges nachträglich abrufbares Logging im Umfeld des Taskmanagers
