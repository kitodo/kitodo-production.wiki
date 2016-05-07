In der Anwenderdokumentation der _Staatsbibliothek zu Berlin - Preußischer Kulturbesitz_ wird die Anwendung von Projekten, Produktionsvorlagen und Regelsätzen beschrieben. Zusätzlich werden einzelne Funktionen des Metadateneditors erläutert und Konfigurationsdateien annotiert. 

---

#####_[Anhängende Werke (PDF)](STABI_Doku_goobi/goobi-anhaengende-werke.pdf)_

In diesem Dokument wird beschrieben, wie anhängende Werke über den Befehl _Strukturelemente aus Opac hinzufügen_ die Struktur- und Metadaten einer anderen Publikation in einen Vorgang eingefügt werden können. 

Siehe auch: [Strukturdaten bearbeiten](https://github.com/goobi/goobi-production/wiki/_new),  [Metadaten bearbeiten](https://github.com/goobi/goobi-production/wiki/Metadaten-bearbeiten)

---

#####_[Konfigurations-Dateien (PPT)](STABI_Doku_goobi/goobi_Konfigdateien.ppt)_

In diesem Dokument werden die Konfigurationsdateien von Goobi.Production skizziert. Dieses Dokument eignet sich hervorragend, um Artikel für die Dateien im Wiki zu erstellen und um diese mit der Installationsanleitung, beziehungsweise den Beispiel-Dateien zu verknüpfen.   

Siehe auch: [Installationsanleitung für Goobi.Production CE 1.10](https://github.com/goobi/goobi-production/wiki/Installationsanleitung-f%C3%BCr-Goobi.Production-CE-1.10),  [Regelsatz](https://github.com/goobi/goobi-production/wiki/Regelsatz), [goobi_opac.xml](https://github.com/goobi/goobi-production/blob/master/Goobi/config/goobi_opac.xml), [goobi_projects.xml](https://github.com/goobi/goobi-production/blob/master/Goobi/config/goobi_projects.xml), [goobi_webapi.xml](https://github.com/goobi/goobi-production/blob/master/Goobi/config/goobi_webapi.xml), [goobi_metadataDisplayRules.xml](https://github.com/goobi/goobi-production/blob/master/Goobi/config/goobi_metadataDisplayRules.xml)

---

#####_Produktionsvorlagen_

Produktionsvorlagen werden modulartig aus bekannten Schritten zusammengesetzt und benannt. Zum Beispiel: 
* _V_Drucke_P17_DIGI_MAX_ (Workflow mit Strukturdatenerfassung für Projekt P17) 
* _V_Drucke_P17_WUENSCHE_MAX_ (Workflow mit Strukturdatenerfassung und Nutzerwunsch für Projekt P17) 

Somit kann aus dem Namen bereits auf grundsätzliche Abläufe im Digitalisierungsworkflow geschlossen werden.

Siehe auch: [Produktionsvorlage](https://github.com/goobi/goobi-production/wiki/Produktionsvorlage), [Projektorganisation](https://github.com/goobi/goobi-production/wiki/Projektorganisation)

---

#####_Projekte_

In der SBB sollen keine unnötigen Projekte eingerichtet werden. Daher werden neue Projekte in Goobi.Production vor allem aus folgenden Gründen definiert:

* Projektspezifische Eigenschaften, die über Goobi-Projekteigenschaften besetzt werden (z.B. abweichender Eigentümer der digitalisierten Vorlagen, abweichende digitalisierende Einrichtung)
* Notwendigkeit einer separaten projektspezifischen Statistik (Drittmittelprojekt)
* Vergabe gezielter Berechtigungen für Projektmitarbeiter

In der projects.xml-Konfigurationsdatei werden nur im begründeten Fall abweichende Projektfestlegungen definiert. 

Siehe auch: [Projekt](https://github.com/goobi/goobi-production/wiki/Projekt), [goobi_digitalCollections.xml
](https://github.com/goobi/goobi-production/blob/master/Goobi/config/goobi_digitalCollections.xml), [Projektorganisation](https://github.com/goobi/goobi-production/wiki/Projektorganisation)

---

#####_Regelsätze_ 

In der SBB werden grundsätzlich vier Regelsätze für unterschiedliche Medientypen verwendet:

* Druckschriften
* Musikdrucke
* Handschriften
* Nachlässe

Sie unterscheiden sich vor allem in der Kombination definierter Metadaten bzw. einem materialspezifischen Export. Außerdem werden veränderte Regelsätze mit einem Datum gekennzeichnet, um Änderungen nachzuvollziehen zu können. Bei einem erneuten Export von Vorgängen ganzer Projekte müssen daher vorab alle Vorgänge auf den gewünschten Regelsatz mit Hilfe eines Skripts umgehängt werden.

Um die Abwärtskompatibilität der Regelsätze zu gewährleisten, werden alle einmal definierten Metadaten mitgeführt. Das gilt auch für Projektspezifika (zum Beispiel spezielle Metadaten für das Projekt _P_Drucke_Europeana1914-1918_).

Zur Veranschaulichung wird eine [Regelsatz-Datei](STABI_Doku_goobi/SBB_Regelsatz_Drucke_Kommentiert_20160423.xml) bereitgestellt. **Achtung**: Dieser Regelsatz wird nicht zur praktischen Anwendung bereitgestellt! Ohne die ursprüngliche Goobi.Production-Umgebung kann eine erfolgreiche Implementierung nicht garantiert werden. 

Siehe auch: [Regelsatz](https://github.com/goobi/goobi-production/wiki/Regelsatz), [Regelsatz XML Datei](https://github.com/goobi/goobi-production/wiki/Regelsatz-XML-Datei)

---


