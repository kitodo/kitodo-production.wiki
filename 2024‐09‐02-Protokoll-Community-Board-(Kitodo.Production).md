Teilnehmende: André Homann, Kerstin Wendt, Armin Möller, Christoph Bartmann, Anja Piller, Nils Reichert

Protokoll: Matthias Kissler


# TOP 1 Hibernate Search
- Gemeinsame Bewertung der Antwort von Matthias Ronge auf Christophs Frage in der laufenden Diskussion zu hibernate: https://github.com/kitodo/kitodo-production/discussions/6095#discussioncomment-10261992 , siehe auch https://github.com/kitodo/kitodo-production/pull/6209
- Information zur Rückkopplung mit Releasemanagement und Vorstand
-> Development Version hat keine Indexierung mehr; ausstehend sind noch alle Anforderungen, die über den Entwicklungsfonds gestellt wurden
-> Mindestanforderungen müssen definiert werden, nach denen eine funktionsfähige Demo abgenommen werden kann, die Performance muss skalieren
-> zeitliche Einschätzung von Matthias Ronge ist nötig

# TOP2 Aktuelle neue Themen
- Fehlerhafter Wert in ORDERLABEL für die Zeitungs-Issues in der Jahrgangsübersicht - siehe auch neue [Diskussion ](https://github.com/kitodo/kitodo-production/discussions/6212) - mit Seiteneffekten auf Presentation (https://github.com/kitodo/kitodo-presentation/pull/1315) 

# TOP3 Weitere Usability-Fragen
Das Community Board ordnet insbesondere die folgenden Usability-Fragen als dringend ein. 

- Bei der Anlage von Kind-Vorgängen für Eltern-Vorgänge (nicht nur bei komplexen Hierarchien) kommt es oft zu lästigen Bugs bei der Vorgangs-Verknüpfung (https://github.com/kitodo/kitodo-production/issues/5596) => _wird in Version 3.7.1 gelöst sein_
- Die Anzeige von untergeordneten Vorgängen in der Metadateneditor-Ansicht der Überordnung ist optimierungsbedürftig. Problematisch sind insbesondere 
  - a) die langen Ladezeiten (https://github.com/kitodo/kitodo-production/issues/5934) => _Lösung von Christoph in der Umsetzung_
  - b) die Tatsache, dass nur der Projekttitel und nicht weitere Informationen angezeigt werden. Das Attribut `use="displaySummary"` (https://github.com/kitodo/kitodo-production/wiki/Regelsatz-3.x#schl%C3%BCssel-mit-besonderer-verwendung) greift nur bei der Anlage des Kind-Vorgangs.
-> LABEL und ORDERLABEL führt zu zahlreichen Unstimmigkeiten im System
-> Im Ruleset kann definiert werden, woraus LABEL abgeleitet werden soll (kann auch beim Export definiert werden)

# TOP4 Verschiedenes
- Anstarten der Beauftragung für den Katalogreimport durch die SUB Hamburg - Fortsetzung der Beauftragung über die ULB Halle ist erfolgt 
- Start der Arbeit am EAD-Massenimport steht unmittelbar bevor.
- Nachfrage aus SUB Hamburg: Kalliope-Objekte mit Hierarchien von mehr als 2 Stufen werden beim DDB-Ingest abgelehnt wegen METS-Pointer auf mehr als einer Ebene oberhalb des Objektes)
- Barcamp-Vorbereitung und Abgleich mit letztem Barcamp im November

# TOP5 Organisatorisches
Nächster Termin Community Board: 14.10.2024, 14-15.30 Uhr