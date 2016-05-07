In der Anwenderdokumentation der _Staatsbibliothek zu Berlin - Preußischer Kulturbesitz_ wird die Anwendung von Projekten, Produktionsvorlagen und Regelsätzen beschrieben. Zusätzlich werden einzelne Funktionen des Metadateneditors erläutert und Konfigurationsdateien annotiert. 

---

_[Anhängende Werke (PDF)](STABI_Doku_goobi/goobi-anhaengende-werke.pdf)_

In diesem Dokument wird beschrieben, wie anhängende Werke über den Befehl _Strukturelemente aus Opac hinzufügen_ die Struktur- und Metadaten einer anderen Publikation in einen Vorgang eingefügt werden können. 

Siehe auch: [Strukturdaten bearbeiten](https://github.com/goobi/goobi-production/wiki/_new),  [Metadaten bearbeiten](https://github.com/goobi/goobi-production/wiki/Metadaten-bearbeiten)

---

_Projekte_

In der SBB sollen keine unnötigen Projekte eingerichtet werden. Daher werden neue Projekte in Goobi.Production vor allem aus folgenden Gründen definiert:

* Projektspezifische Eigenschaften, die über Goobi-Projekteigenschaften besetzt werden (z.B. abweichender Eigentümer der digitalisierten Vorlagen, abweichende digitalisierende Einrichtung)
* Notwendigkeit einer separaten projektspezifischen Statistik (Drittmittelprojekt)
* Vergabe gezielter Berechtigungen für Projektmitarbeiter

In der projects.xml-Konfigurationsdatei werden nur im begründeten Fall abweichende Projektfestlegungen definiert. 

Siehe auch: [Projekt](https://github.com/goobi/goobi-production/wiki/Projekt), [goobi_digitalCollections.xml
](https://github.com/goobi/goobi-production/blob/master/Goobi/config/goobi_digitalCollections.xml)

---

_Produktionsvorlagen_

Produktionsvorlagen werden modulartig aus bekannten Schritten zusammengesetzt und benannt. Zum Beispiel: 
* _V_Drucke_P17_DIGI_MAX_ (Workflow mit Strukturdatenerfassung für Projekt P17) 
* _V_Drucke_P17_WUENSCHE_MAX_ (Workflow mit Strukturdatenerfassung und Nutzerwunsch für Projekt P17) 

Somit kann aus dem Namen bereits auf grundsätzliche Abläufe im Digitalisierungsworkflow geschlossen werden.

---



