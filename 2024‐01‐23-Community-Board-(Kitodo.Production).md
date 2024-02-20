Teilnehmende: Christoph Bartmann, André Hohmann, Matthias Kissler, Armin Möller, Anja Piller, Kerstin Wendt, Lole Westedt  
Protokoll: Matthias Kissler

# TOP 1 Reimport der Metadaten (inkl. Austausch zu möglicher gemeinsamer Finanzierung)
* Arbeitspapier wird in einer Kleingruppe angepasst und aufgeräumt, danach Gegenlesen vom gesamten Board
* Weitere Vorgehensweise: Umwandlung des Papiers in eine Github-Diskussion
* Wie soll der Auftrag finanziert werden? Es braucht eine Aufwandsabschätzung seitens der Entwickler
* André bereitet ein Anschreiben vor 

# TOP 2 Sortierung der Metadatenschlüssel
* Wurde aus Performance-Gründen von den Entwicklern nicht eingebaut (s. Anmerkung Arved)
* Vorschläge seitens der Entwickler zur Ermöglichung dieser Funktionalität sind erwünscht

# TOP 3 Suchfeatures
* Grundlagen sind geklärt
* Board wartet die ersten Entwicklungsergebnisse ab, um das weitere Vorgehen zu besprechen

# TOP 4 Metadatenimport für einzelne Strukturelemente
* In Kitodo 2 vorhandenes Feature, das von Hamburg und Berlin genutzt wird (Issue?)
* Kerstin erkundigt sich bei Arved, ob die Umsetzung in Kitodo 3 aufwändig ist

# TOP 5 Usability Metadateneditor - Sichtung der [Diskussionspunkte](https://github.com/kitodo/kitodo-production/wiki/Barcamp-2023:-Usability-Metadateneditor) vom Barcamp 2023
* Gespräche mit Entwicklern haben stattgefunden, Issues wurden erstellt
* Es existiert eine Discussion zu den Problemen, in der auch die Issues aufgeführt werden: https://github.com/kitodo/kitodo-production/discussions/5881
* Das Durchzählen von Strukturelementen ohne Titel wird als nicht besonders hilfreich angesehen
* Metadatentab: Das System soll sich konsistent verhalten, egal ob ein einzelnes Metadatum oder eine Gruppe ergänzt wird
* Detailseite: Zoomfaktor möglicherweise konfigurierbar gestalten (Zoom bleibt beim Blättern oder wird zurückgesetzt)
* Detailseite: Bildlaufleiste verbreitern (möglicherweise obsolet durch Neuentwicklung aus Dresden, bei der die Bilder durch Mouse-over vergrößert werden)
* Galerie: Board diskutiert, wie frei bzw. restriktiv die Verknüpfung von Seiten gestaltet werden soll

***

## Termine
Community Board: 20.02.2024, 14 Uhr

## Vorläufige Tagesordnung
1. Reimport der Metadaten (inkl. Austausch zu möglicher gemeinsamer Finanzierung) - bisher nur Rückmeldung eww:
- Abfrage der Katalog-Schnittstelle und Verarbeitung der Antwort im Metadaten-Editor: 2 Tage
- UI-Anpassungen, inkl. "Pfeil"-Interaktions-Buttons zur Auswahl alter bzw. neuer Metadaten: 2 Tage
- Ersetzungsmechanismus, d.h. Funktionalität, die beim Klick auf "Übernehmen" die ausgewählten Metadaten in den aktuellen Vorgang einfügen: 0,5 Tage
- Speichern des ImportConfiguration-/Catalog-Identifiers in der "process"-Tabelle: 0,5 Tage
- Hinzufügen von ImportConfiguration/Catalog-Identifier zu bestehenden Vorgängen (als Listenfunktion): 1,5 Tage
- Test(s): 1 Tag 

2. Usability Metadateneditor - Sichtung der [Diskussionspunkte](https://github.com/kitodo/kitodo-production/wiki/Barcamp-2023:-Usability-Metadateneditor) vom Barcamp 2023 - Fortsetzung von der letzten Sitzung
3. Vorstellung verschiedener Probleme mit 3.6 in der SBB:
a) Ein- und Ausblenden von abgeschlossenen Vorgängen  
b) Der [Massenimport funktioniert bei uns nicht](https://github.com/kitodo/kitodo-production/issues/5341), da wir Openjdk 17 nutzen (nicht Java 11). Dieses Problem soll in künftigen Versionen behoben werden.  
c) Es fehlt eine Meldung, wenn man sich Vorgänge ins Homeverzeichnis verlinkt hat  
d) Nachdem man einen Vorgang angelegt hat, landet man in der Gesamt-Vorgangsliste  
e) Fehler bei der Paginierung
4. Planung des nächsten öffentlichen Community Board Termins