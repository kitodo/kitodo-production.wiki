Teilnehmende: 

Protokoll: Kerstin Wendt

# TOP 1 Metadateneditor
- Kommt Vergabe der SLUB Dresden für weitere Verbesserungen im ME zustande?
- Info zur Vergabe für den Entwicklungsfonds für das Metadateneditorbundle
- Eine Koordinierung neuer Bug-Fixes mit dem beauftragten Update von Primefaces (https://github.com/kitodo/kitodo-production/issues/5528) ist notwendig - Infos zum Status dieser Arbeiten bekannt?
- Was bleibt übrig an Punkten vom letzten Community-Treffen? Fortsetzung des Diskurses beim Praxistreffen? (Themen zusammen mit Entwickler:innen: Paginierungseditor / umständliches Platzschaffen im ME / Hierarchie in der Galerie) (Sichtung in diesem Kreis zum Community-Treffen am [27.05.2024](https://github.com/kitodo/kitodo-production/wiki/2024%E2%80%9005%E2%80%9027-Protokoll-Community-Board-(Kitodo.Production)))

# TOP 2 Hibernate Search

- Vorbereitung für unsere Anforderungen an die Metadatensuche vorantreiben auf Basis eines von André Hohmann angelegten [Dokumentes](https://docs.google.com/document/d/1hDx5e_9WdCTUS4nCgf90XPFimcR7fIqIY2DttXJujTQ/edit#heading=h.7msmo5husbcj)

# TOP3 Weitere Usability-Fragen

Das Community Board ordnet insbesondere die folgenden Usability-Fragen als dringend ein. Der Status und das weitere Vorgehen zu diesen Problemen ist insbesondere im Hinblick auf anstehende (und bereits beschlossene) Entwicklungsarbeiten zu klären: 

- Zu klären ist der Status des Laufzettels in Kitodo. Dieser basiert weiterhin auf den in der Datenbank hinterlegten Properties. (siehe https://github.com/kitodo/kitodo-production/issues/4317) Es wird angestrebt den Laufzettel auf Basis der Metadaten in der meta.xml zu befüllen.
  - Hinweis André Hohmann: Die Metadaten können schon ermittelt werden. Vergleiche: [Konfiguration Laufzettel in Kitodo.Production 3](https://github.com/kitodo/kitodo-production/wiki/Konfiguration-Laufzettel-in-Kitodo.Production-3)
- Bei der Anlage von Kind-Vorgängen für Eltern-Vorgänge (nicht nur bei komplexen Hierarchien) kommt es oft zu lästigen Bugs bei der Vorgangs-Verknüpfung (https://github.com/kitodo/kitodo-production/issues/5596). Ein Bugfix wird für den Release 3.7 angestrebt (von der SUB Hamburg beauftragt - wie kommen wir hier weiter / schwer zu reproduzieren??)
- Die Anzeige von untergeordneten Vorgängen in der Metadateneditor-Ansicht der Überordnung ist optimierungsbedürftig. Problematisch sind insbesondere a) die langen Ladezeiten (https://github.com/kitodo/kitodo-production/issues/5934) und b) die Tatsache, dass nur der Projekttitel und nicht weitere Informationen angezeigt werden. Das Attribut `use="displaySummary"` (https://github.com/kitodo/kitodo-production/wiki/Regelsatz-3.x#schl%C3%BCssel-mit-besonderer-verwendung) greift nur bei der Anlage des Kind-Vorgangs.
- Geeignete Strategien für die Anreicherung von Vorgängen mit LABEL und ORDERLABEL. (Siehe 
https://github.com/kitodo/kitodo-production/pull/6143#issuecomment-2262026992, https://github.com/kitodo/kitodo-production/issues/5016#issuecomment-1378852324)

# TOP4 Verschiedenes
- Gedanken zu OCR-D und einer evtl. Vereinsanbindung
- Stand zu einer Vergabe für den Katalogreimport?


# TOP 5 Organisatorisches
Nächster Termin Community Board ??