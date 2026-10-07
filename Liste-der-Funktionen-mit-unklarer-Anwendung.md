# Zeitungen (Untypisierte Elemente)

- [[Zeutschel-Dokumentation]]
- Bestehende Vorgänge
  - Unklar, ob Altdaten, die mit unterschiedlicher Granularität erstellt wurden, existieren
  - Unklar, wie Altdaten, die mit unterschiedlicher Granularität erstellt wurden, angezeigt werden
  - Altdaten mit untypisierten Elementen müssten bei der Migration angepasst werden, mit dem Ziel der Vereinheitlichung der Daten
  - Siehe: https://github.com/kitodo/kitodo-production/discussions/7250#discussioncomment-18788930

Weitere Informationen
- [#7250 - Modellierung von Zeitungsausgaben in Kitodo Production](https://github.com/kitodo/kitodo-production/discussions/7250)
- [#4362 - Newspaper Calendar Function - Exported METS does not include "type" for "month" and "day"](https://github.com/kitodo/kitodo-production/issues/4362)
- [#6024 - metadata "processTitle" creates an an additional mets:dmdSec for some document types](https://github.com/kitodo/kitodo-production/issues/6024)


# Properties

- Bundesarchiv (Schweiz) nutzt die Properties noch intensiv
- Properties ist noch in den Such-Listen enthalten, obwohl die Metadaten durchsucht werden
- Mit Einführung der Datenbanksuche (Ausbau Elastic Search) neu bewerten und umsetzen

Weitere Informationen
- ...

# TIFFWriter.conf

Weitere Informationen
- [#7099 - Kitodo breaks without kitodo_opac.xml](https://github.com/kitodo/kitodo-production/issues/7099)


Weitere Informationen
- ...


# TSL/ATS


Weitere Informationen
- [#6479 - Warum muss der TSL/ATS generiert werden?](https://github.com/kitodo/kitodo-production/discussions/6479)

# Batch-Aufgaben

- Batches wurden ursprünglich dafür genutzt, um Laufzettel von mehreren Vorgängen gleichzeitig drucken zu können. Eine Weiterentwicklung ermöglicht jetzt den Export von Zeitungen, so dass in den METS-Dateien mehr Referenzierungen zu einander enthalten sind, die die Präsentation erleichtern.
- [#6917 - "TaskBatches" derzeit sind verbuggt](https://github.com/kitodo/kitodo-production/issues/6917)

Weitere Informationen
- [[Batchexport-Zeitungen]]
- [[Batches]]



