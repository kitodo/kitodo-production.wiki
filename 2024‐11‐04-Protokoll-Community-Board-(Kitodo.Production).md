Teilnehmende: André Homann, Kerstin Wendt, Christoph Bartmann, Anja Piller, Nils Reichert, Armin Möller

Protokoll: André Hohmann

# TOP 1 Vorbereitung BarCamp-Beitrag zur Paginierung
* Es werden VertreterInnen aus TU Berlin, SBB-PK, und FAU Erlangen-Nürnberg angefragt, ob sie eine BarCamp-Session zum Thema Metadateneditor, insbesondere Paginierung initiieren.
* Wenn eine Verbesserung des Paginierung-Fensters angestrebt wird, sollte unbedingt [#5926 - Allow to move multiple page at once in the Structure tree](https://github.com/kitodo/kitodo-production/issues/5926) berücksichtigt werden

# TOP2 Aktuelle neue Themen
## dmdSec
* Beschreibung des Problems: 
  * https://github.com/kitodo/kitodo-production/discussions/5860#discussioncomment-11038420
  * https://github.com/kitodo/kitodo-production/discussions/5860#discussioncomment-11051715
* Anja Piller organisiert Treffen mit DDB, um die Ursachen und Auswirkungen des Verhaltens besser zu verstehen
* Danach werden über die Mailing-Liste Einrichtungen abgefragt, die davon betroffen sein könnten, unter anderem durch: 
  * Migration Kitodo.Production 2 zu Kitodo.Production 3
  * METS-Reimporte

## Re-Import
* Issues/Pull Requests
  * [Update metadata #6225](https://github.com/kitodo/kitodo-production/issues/6225)
  * [Update catalog metadata #6233](https://github.com/kitodo/kitodo-production/pull/6233)
* Ist abgeschlossen für die Bearbeitung einzelner Vorgänge
* Es sollte geprüft werden, welcher Aufwand besteht, um Massen-Bearbeitungen via Kitodo-Skript durchführen zu können	
  * SBB-PK regt die Funktion eines „Test-Durchlauf“ an: Erfassung der Änderungen in einer Text-Datei, um Stichproben prüfen zu können; Danach wird das Skript auf die Vorgänge durchgeführt (Armin Möller beschreibt die Anforderungen)
  * Es sollte geprüft werden, ob das Aktualisierungsdatum erfasst werden soll, um die Vorgänge besser identifizieren und bewerten zu können, wie zum Beispiel -> Zeige alle Vorgänge , die älter als X sind
  * Es sollte geprüft werden, ob Abhängigkeiten zum Index bestehen; Wenn ja, muss auch Hibernate Search berücksichtigt werden
  * Christoph Bartmann erstellt ein Google-Dokument, um die Anforderungen zusammenzuführen; Armin Möller ergänzt das Dokuments

## LABEL, ORDERLABEL
* Gegebenenfalls Abstimmung in kleiner Gruppe
* André Hohmann initiiert ein Treffen

# TOP3 Weitere Usability-Fragen
Das Community Board ordnet insbesondere die folgenden Usability-Fragen als dringend ein.
* Dieser TOP wurde nicht besprochen 

# TOP4 Verschiedenes
* Entwicklungen von Thomas Low fast abgeschlossen
* Import Active MQ -> Laut Christoph Bartmann und Nils Reichert kann das approved werden
* Hibernate Search 
  * Die Indexierung und das Blättern in Vorgängen ist nach Christoph Bartmann noch recht langsam
  * Die Implementierung wird wohl noch etwas dauern

# TOP5 Organisatorisches
Nächster Termin Community Board - 13.01.2025 13:00 Uhr

Dafür vorgemerkt:
