Protokoll: Kerstin Wendt

Teilnehmende: Christoph Bartmann, André Hohmann, Armin Möller, Anja Piller, Nils Reichert, Kerstin Wendt, Lole Westedt

# TOP 1 Verschiedenes

* Status hibernate / Version 3.9. - **Community-Treffen am 3.11**. : 
  * Das Community-Treffen wird übereinstimmend als wichtig eingeschätzt und die Umsetzung in Angriff genommen. Der Fortschritt einer gezielten Metadatensuche wird von uns herausgestellt und auf Brauchbarkeit abgeklopft. Die AnwenderInnen nehmen im besten Falle auch eine Idee von der technischen Dimension des großen Umbaus mit.
  * André, Christoph und Kerstin gleichen ihr Wissen/ihre Erfahrungen zu den Suchfeatures in Vorbereitung auf diesen Termin in einem separaten Termin ab.
  * Christoph führt am 3.11. ein ins Thema - idealerweise ergänzt um eine technische Einordnung der positiven Effekte im Code für die Zukunft (Arved/Matthias). Kerstin stellt Besonderheiten/Änderungen live vor.
  * In der Einladungsmail wird im Hinblick auf die Metadatensuche abgefragt, welche speziellen Anliegen mit Abfragen zu den Properties in der Datenbank erledigt werden. In Kitodo 3 werden noch Properties geschrieben, wenn die Daten über den Import angelegt werden - Ausnahmen ergeben sich bei der Anlage von Bänden über eine Vorlage.
  * Verweis auf die Zusammenstellung zur Nutzung der Such-/Filtermöglichkeit in den Bibliotheken des Community Boards: https://docs.google.com/document/d/1hDx5e_9WdCTUS4nCgf90XPFimcR7fIqIY2DttXJujTQ/edit?tab=t.0#heading=h.7msmo5husbcj
  * ggf. am Ende der Veranstaltung noch nach fehlenden Funktionen / Skripten aus Kitodo2 fragen (in der Einladgsmail anteasern?). Aktueller Status bei den Skripten: Metadatenskripte funktionieren einwandfrei (SLUB); Löschskript wird korrigiert bis zum Release von Version 3.9

* **Erstellung von CSV-Dateien** zusätzlich zu / anstatt  von EXCEL- und PDF-Dateien: 
    * CSV-Dateien werden schneller erstellt => Feature mit den CSV-Dateien kommt wahrscheinlich bis zur Version 3.9
    * Wegfall des PDF-Features wird vom Community Board einhellig befürwortet
    * Beibehalten des Features für EXCEL-Files wird von SBB befürwortet

* **LABEL / ORDERLABEL - Besetzen der Felder beim Export**
  *  Christoph hat einen guten Vorschlag eingebracht und testweise in einem abgesetzten Branch umgesetzt: https://github.com/kitodo/kitodo-production/discussions/6277#discussioncomment-14543626; komprimierte technische Kommentierung im PR (https://github.com/kitodo/kitodo-production/pull/6705)
  * LABEL wird beim Export nach den indiviuellen Vorgaben des Hause im export.xsl generiert- und im Anschluss in meta.xml ergänzt, so dass beim Export der Überordnung die gewünschten Werte für LABEL bei der Überordnung verzeichnet werden können. Das setzt voraus, dass beim Export die Prozesse nicht parallelisiert werden (Wert für "Autorun" in der kitodo_config.properties) und der Elternvorgang erst am Ende dran kommt.
  * Das Besetzen der Felder beim Export fängt die Lücke ab, dass LABEL/ORDERLABEL beim manuellen Anlegen von untergeordneten Vorgängen (zum Beispiel Zeitschriften-Bände) maschinell erstellt werden und in den exportierten METS-Dateien des zugehörigen übergeordneten Vorgangs eingetragen werden können. und bei den Strukturelementen nicht gesetzt werden. 
  * Bestehende Anwendungen 
    * Innerhalb eines Vorgangs wird die Erstellung der LABEL/ORDERLABEL bereits erfolgreich angewendet [Automatically set outline headings  #5016](https://github.com/kitodo/kitodo-production/issues/5016), [Capture of METS-attributes LABEL and ORDERLABEL #4205
](https://github.com/kitodo/kitodo-production/issues/4205)
    * Für Vorgänge, deren Metadaten aus Katalogen importiert werden, kann LABEL/ORDERLAEL ebenfalls mit XSLT erstellt werden. 

# TOP 2 Organisatorisches
* nächstes Treffen CB: 24.11.25 (Moderation: Kerstin; Protokoll: Armin)
* aufzugreifende Themen: [Doku-Seite „Systembibliothekar“](https://github.com/kitodo/kitodo-production/wiki/Systembibliothekar%E2%80%90Dokumentation-(Konfiguration)), Re-Import für die Massenbearbeitung, Ideensammlung für API (Status s. [Protokoll vom 14.7.](https://github.com/kitodo/kitodo-production/wiki/2025%E2%80%9007%E2%80%9014-Community-Board-(Kitodo.Production)#ideensammlung-f%C3%BCr-api))

