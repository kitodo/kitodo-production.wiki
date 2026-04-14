**Teilnehmende**: André Hohmann (M), Anja Piller (E), Armin Möller, Christoph Bartmann, Kerstin Wendt (P), Lole Westedt (E), Matthias Kissler, Nils Reichert (E)

# TOP 1 Aktuelles (in GitHub)
- [Actions from dropdown are executed for all processes instead of selected ones #6925](https://github.com/kitodo/kitodo-production/issues/6925)
  - Fachliche Abstimmung: Das CB unterstützt das Gleichziehen mit dem üblichen Vorgehen (=Auswahl der gewünschten Treffermengen) vor der Erzeugung von Excellisten
- Vereinfachung der Struktur von Zeitungsvorgängen möglich und sinnvoll? (https://github.com/kitodo/kitodo-production/issues/4362#issuecomment-4075640603)
  - Der hier vorgeschlagene Verzicht auf die schon vor langer Zeit implementierten Möglichket - das Aggregieren von mehreren Ausgaben (Tag, Monat, Quartal...) in einem Vorgang  (siehe auch [Zeutscheldokumentation der aktuellen Möglichkeiten](https://raw.githubusercontent.com/wiki/kitodo/kitodo-production/Zeutschel_Doku/TS-1090_TechnInfo_Zeitungsdigital.pdf)) ist für das CB naheliegend wegen der DDB-Vorgaben. André wird den Kontakt zu Matthias Ronge aufnehmen, um die vorgeschlagene Vereinfachung in ein passendes Issue zu bringen und ggf. noch Detailfragen klären.
  - weiteres Problem: Monat / Tag wird nicht mit TYPE und ORDERLABEL in die logische structmap des Issues eingetragen. Grundproblem: Kitodo kann beim Export des Issues nicht auf gesicherte Informationen zu Monat und Tag zugreifen. Ziel: feste Strukturtypen samt ORDERLABEL für Monate und Tag in die mets-Datei des Issues schreiben - abgeleitet aus der Jahresdatei? 
  - Christoph wird ein weiteres Issue formulieren, dass Kitodo beim Export bei nicht weiter typisierten Strukturelementen niemals anreichert mit Pflichtfeldern/Presets aus Dropdown usw.
- kurzer Bericht zum Austausch mit der UB Bielefeld, die in einem Testlauf mit Kinderbüchern ganz direkt ChatGPT beauftragen, Digitalisate für den Metadateneditor zu strukturieren
  - über Skript aus Goobi werden 10 Bilder eines Vorgangs übergeben und mit passendem Prompt zum Strukturieren - Ergebnis: flache Hierarchie im METS-Format
  - Christophs Einschätzung: geeignet für Vorstrukturierung - aber eher nicht für ernstzunehmenden Strukturbaum; Zwischenebene einziehen? unbedingt flankierend Strukturierung im Metadateneditor in der UI verbessern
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
- API
- KatalogReImport in Masse



# Nächstes Treffen
Nächstes CB 2026-05-?? Kerstin macht Terminumfrage 
* Protokoll: Anja 
* Moderation und Protokollentwurf: Kerstin 

