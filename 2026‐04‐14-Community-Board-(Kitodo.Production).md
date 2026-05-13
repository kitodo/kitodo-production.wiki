**Teilnehmende**: André Hohmann (M), Anja Piller (E), Armin Möller, Christoph Bartmann, Kerstin Wendt (P), Lole Westedt (E), Matthias Kissler, Nils Reichert (E)

# TOP 1 Aktuelles (in GitHub)
- [Actions from dropdown are executed for all processes instead of selected ones #6925](https://github.com/kitodo/kitodo-production/issues/6925)
  - Fachliche Abstimmung: Das CB unterstützt das Gleichziehen mit dem üblichen Vorgehen (=Auswahl der gewünschten Treffermengen) vor der Erzeugung von Excellisten
- Vereinfachung der Struktur von Zeitungsvorgängen möglich und sinnvoll? (https://github.com/kitodo/kitodo-production/issues/4362#issuecomment-4075640603)
  - Der hier vorgeschlagene Verzicht auf die schon vor langer Zeit implementierten Möglichket - das Aggregieren von mehreren Ausgaben (Tag, Monat, Quartal...) in einem Vorgang  (siehe auch [Zeutscheldokumentation der aktuellen Möglichkeiten](https://raw.githubusercontent.com/wiki/kitodo/kitodo-production/Zeutschel_Doku/TS-1090_TechnInfo_Zeitungsdigital.pdf)) - ist für das CB naheliegend wegen der DDB-Vorgaben mit einem Vorgang pro Ausgabe. André wird den Kontakt zu Matthias Ronge aufnehmen, um die vorgeschlagene Vereinfachung in ein passendes Issue zu bringen und ggf. noch Detailfragen klären. Siehe hier [aktuellen Kommentar](https://github.com/kitodo/kitodo-production/issues/4362#issuecomment-4243358729) von André.
  - weiteres Problem: Monat / Tag wird nicht mit TYPE und ORDERLABEL in die logische structmap des Issues eingetragen. Grundproblem: Kitodo kann beim Export des Issues nicht auf gesicherte Informationen zu Monat und Tag zugreifen. Ziel: feste Strukturtypen samt ORDERLABEL für Monate und Tag in die mets-Datei des Issues schreiben - zukünftig abgeleitet aus der Jahresdatei? 
  - Christoph wird ein weiteres Issue formulieren, dass Kitodo beim Export bei nicht weiter typisierten Strukturelementen niemals anreichert mit processtiteln als Metadatum/Pflichtfeldern/Presets aus Dropdown usw. - siehe auch [PR](https://github.com/kitodo/kitodo-production/pull/6931)
- kurzer Bericht zum Austausch mit der UB Bielefeld, die in einem Testlauf mit Kinderbüchern ganz direkt ChatGPT beauftragen, Digitalisate für den Metadateneditor zu strukturieren
  - über Skript aus Goobi werden 10 Bilder eines Vorgangs übergeben mit passendem Prompt zum Strukturieren und anschließender Transformation in eine meta.xml - Ergebnis: flache Hierarchie im Strukturbaum
  - Christophs Einschätzung: geeignet für Vorstrukturierung - aber eher nicht für ernstzunehmenden Strukturbaum; als Zwischenebene einziehen in Kitodo3? unbedingt flankierend Strukturierung im Metadateneditor in der UI verbessern
- [Former post form values are now get values #6963](https://github.com/kitodo/kitodo-production/discussions/6963) - Wollen/Können wir uns dazu äußern und eine Einschätzung formulieren, um die Entwickler/Administratoren zu unterstützen? 
  - CB begrüßt das Feature für komfortable temporäre Abstimmung  - Rückbau sollte unbedingt vermieden werden; Vorteile überwiegen!
- Beitrag auf der Mitgliederversammlung - final noch zu klären

# TOP 2 Development Fund
- [Issues](https://github.com/kitodo/kitodo-production/issues?q=is%3Aissue%20state%3Aopen%20label%3A%22development%20fund%202026%22)
- kurzer Diskurs zur ReST-Schnittstelle
- Diskurs über den besten Weg zur optimalen Beauftragung für große Feature-Beauftragungen

# TOP 3 Dokumentation - vertagt
- Doku der Anforderungen an Suche und Filter 
  - siehe [Protokoll 2026‐03‐02](https://github.com/kitodo/kitodo-production/wiki/2026%E2%80%9003%E2%80%9002-Community-Board-(Kitodo.Production))
- Dokumentation Allgemein
  - Aktueller Stand, ...

# Top 4 nächste Themen
- API (REST-Schnittstelle)
- KatalogReImport in Masse



# Nächstes Treffen
Nächstes CB 2026-05-13 14:30 - 16:00 
* Protokoll: Anja 
* Moderation und Protokollentwurf: Kerstin 

