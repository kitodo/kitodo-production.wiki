Protokoll: Armin Möller

Teilnehmende: 

# TOP 1 Verschiedenes

* kurzer Rückblick **Community-Treffen** am 3.11.
* Vorbereitungstreffen mit Matthias Ronge am 30.10. mit folgenden Verabredungen für **Verfeinerungen zu hibernate-Implementierung** in Version 3.9:
    * freie Suche nach oben links als Default und Antwort auf freie Suche wird korrigiert - "process" definitiv falsch
    * In der freien Suche wird das Ignorieren von 1/2 stellen wieder reingenommen =>mehr Sicherheit bei Prozesstiteln
    * exakte Suche nach Prozesstiteln in die DB verlagern
    * Einstellung über Filter abgeschlossene/nicht abgeschlossene Vorgänge mit in die Indexsuche mitnehmen (Grenze von 10.000 Treffern besser abfangen)
    * Indexierung der Metadatenfelder => nur bei Leerzeichen wird getrennt / anders als bei Prozesstitel
    * Für die Umsetzung siehe auch issue von Christoph [Kitodo Search improvement (post Hibernate Search) #6743](https://github.com/kitodo/kitodo-production/issues/6743) - **baldige Umsetzung realistisch??**

* Rückblick Praxistreffen - jenseits vom Dokumentationsthema
  * Initiative zur Anmeldung von neuen GND-Einträgen von Kitodo aus - Einordnung der Relevanz / des Aufwandes
  * Wünsch Dir was-Treffen

* **Erstellung von CSV-Dateien** zusätzlich zu / anstatt  von EXCEL- und PDF-Dateien: 
    * CSV-Dateien werden schneller erstellt => Feature mit den CSV-Dateien kommt wahrscheinlich bis zur Version 3.9
    * Wegfall des PDF-Features wird vom Community Board einhellig befürwortet => **issue schreiben??**
    * Beibehalten des Features für EXCEL-Files wird von SBB befürwortet

* **LABEL / ORDERLABEL - Besetzen der Felder beim Export - Status??** Dokumentation??
  * Dokumentation: [[Erstellung der METS‐Attribute LABEL und ORDERLABEL in Kitodo]]
  * Christoph hat einen guten Vorschlag eingebracht und testweise in einem abgesetzten Branch umgesetzt: https://github.com/kitodo/kitodo-production/discussions/6277#discussioncomment-14543626; komprimierte technische Kommentierung im PR (https://github.com/kitodo/kitodo-production/pull/6705)
  * LABEL wird beim Export nach den indiviuellen Vorgaben des Hause im export.xsl generiert- und im Anschluss in meta.xml ergänzt, so dass beim Export der Überordnung die gewünschten Werte für LABEL bei der Überordnung verzeichnet werden können. Das setzt voraus, dass beim Export die Prozesse nicht parallelisiert werden (Wert für "Autorun" in der kitodo_config.properties) und der Elternvorgang erst am Ende dran kommt.
  * Das Besetzen der Felder beim Export fängt die Lücke ab, dass LABEL/ORDERLABEL beim manuellen Anlegen von untergeordneten Vorgängen (zum Beispiel Zeitschriften-Bände) maschinell erstellt werden und in den exportierten METS-Dateien des zugehörigen übergeordneten Vorgangs eingetragen werden können und bei den Strukturelementen nicht gesetzt werden. 
  * Bestehende Anwendungen 
    * Innerhalb eines Vorgangs wird die Erstellung der LABEL/ORDERLABEL bereits erfolgreich angewendet [Automatically set outline headings  #5016](https://github.com/kitodo/kitodo-production/issues/5016), [Capture of METS-attributes LABEL and ORDERLABEL #4205
](https://github.com/kitodo/kitodo-production/issues/4205)
    * Für Vorgänge, deren Metadaten aus Katalogen importiert werden, kann LABEL/ORDERLAEL ebenfalls mit XSLT (allerdings Import-XLT-Datei) erstellt werden. 

# Top 2 Priorisierung unserer Aktivitäten
* Sichtung der Verabredungen vom Praxistreffen für Dokumentation / Unterstützung von neuen Kitodo-Mitgliedern
  * Matthias richtet GitHub Diskussionsliste "Verbesserungsliste" ein
  * Niels richtet Matrix-Räume ein für EntwicklerInnen, SystembibliothekarInnen und AnwenderInnen
  * "Dokumentsissuekategorie" in GitHub einrichten ??
  * Export der Wikis auf flache Struktur (in Zusammenarbeit mit Christoph)
  * Koordination der Überarbeitung für AnwenderInnen ab nächstem Jahr (CB??)
  * Matthias Ronge initiiert ein "Wünsch-Dir-was-Treffen"
  * Daniel Opitz untersucht Konfiguration einer Art Benachrichtigungsdienstes für Wiki-Seiten
  * Anja kümmert sich um "Getting Started"-Seite für neue AnwenderInnen / Interessenten
* [Doku-Seite „Systembibliothekar“](https://github.com/kitodo/kitodo-production/wiki/Systembibliothekar%E2%80%90Dokumentation-(Konfiguration))
* Re-Import für die Massenbearbeitung
* Ideensammlung für API (Status s. [Protokoll vom 14.7.](https://github.com/kitodo/kitodo-production/wiki/2025%E2%80%9007%E2%80%9014-Community-Board-(Kitodo.Production)#ideensammlung-f%C3%BCr-api))
* halbautomatische Unterstützung der Strukturierung im ME für spezifische Anwendungsfälle mit Werkzeugen des ML/KI - next steps??

# TOP 3 Organisatorisches
* nächstes Treffen CB:    (Moderation: Armin; Protokoll: ??)
* aufzugreifende Themen: 
