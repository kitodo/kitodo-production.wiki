Teilnehmende: Matthias Kissler, André Hohmann, Anja Piller, Christoph Bartmann, Kerstin Wendt, Lole Westedt, Nils Reichert
Protokollführer: Armin Möller

# TOP 1 Bereich Community Board im GitHub-Wiki
* Der Vorschlag von André Hohmann zur Vorstellung des Community Boards im Wiki wird angenommen 
* Siehe: [Community Board (Kitodo.Production)](https://github.com/kitodo/kitodo-production/wiki/Community-Board-(Kitodo.Production))

# TOP 2 Thema "Reimport Metadaten - Aktualisierung von Metadaten"
* Konfigurationsmöglichkeiten sind ab Version 3.6 im Regelsatz gegeben
  * Diskurs zum PR [5613 - Make behaviour of repeated import configurable](https://github.com/kitodo/kitodo-production/pull/5613)
  * Verschiedene Funktionalitäten der Aktualisierung je Metadatum: Add, Keep, Replace
  * Es ist nicht eindeutig Beschrieben, ob das Löschen von Metadaten durch "Replace" realisiert wird. 
  * André Hohmann fragt Matthias Ronge, ob die neuen Einstellungen in der Dokumentation [Regelsatz 3.x](https://github.com/kitodo/kitodo-production/wiki/Regelsatz-3.x) integriert werden kann. 
* Diskussion der weiteren Funktionalität
  * Im jetzigen Stadium soll zunächst nur der Reimport der Metadaten einzelner Vorgänge berücksichtigt werden (kein Massenimport)
  * Offen ist die Frage, ob es nicht auch ein „delete“ geben müsste
  * Es sollte im Metadateneditor ein Knopf implementiert werden, durch den die Daten des jeweiligen Vorgangs erneut aus dem Katalog importieren kann
    * Wie ein solcher Knopf aussehen kann, werden sich Frau Wendt und Herr Hohmann skizzenhaft überlegen
  * Es sollen keine Hierarchien berücksichtigt werden 
    * Beispiel: Wird eine f-Stufe reimportiert, werden auch nur die Daten eben jener f-Stufe überschrieben
    * Der Reimport von Überordnungen muss in dem jeweiligen Vorgang durchgeführt werden. 
  * Bevor der Reimport ausgelöst wird, sollte es eine Ansicht „vorher, nachher“ angeboten werden: 
    * Links der alte Datensatz, rechts der neue, in dem die Änderungen hervorgehoben werden (oder eben auch nur die geänderten Felder dargestellt werden). 
    * Zusätzlich zum neuen Feldinhalt soll die dahinterliegende Regel (add, keep, replace im Regelsatz) in der Ansicht genannt werden, die zum Tragen kommt. Der Reimport wird erst wirksam der Reimport durchgeführt, wenn die Änderungen bestätigt werden. 
    * Wie eine solche Protokolldatei aussehen kann, werden Frau Westedt und Herr Möller skizzenhaft ausarbeiten
  * Hinsichtlich einer zukünftigen Massen-/Batch-Bearbeitung: Es soll nicht je Vorgang ein Pop-Up-Fenster angezeigt werden.  
    * Grund: Vermeidung des manuellen Schließens zahlreiche Popups, bevor weitergearbeitet werden kann
  * Zuerst soll der Community unser Vorschlag gezeigt werden, voraussichtlich im Rahmen des Community Treffens am 16.10.2023. Erhalten wir Zuspruch, soll danach das Release Management, beziehungsweise auch Softwareentwickler befragt werden
   * Nicht geklärt ist die Finanzierung: Wenn es so weit ist, sollten wir uns zusammensetzen und das Ganze durchsprechen. Der [Entwicklungsfonds](https://www.kitodo.org/software/entwicklung) ist hauptsächlich für die Behebung von Bugs und nicht für Neuentwicklungen gedacht
* Der GND-Import von Personennormsätzen hat mit dem Reimport nichts zu tun und muss gesondert an anderer Stelle diskutiert werden
  * Vergleiche: [5743 - Import of GND authority data records for persons is missing in Kitodo 3.x](https://github.com/kitodo/kitodo-production/issues/5743)


# Termine 
* CB: nächstes Treffen. 19.09.2023 13.30 Uhr digital
* Community-Treffen: 16.10.23 9.30 Uhr-11.30 Uhr: „Kitodo am Montag“
