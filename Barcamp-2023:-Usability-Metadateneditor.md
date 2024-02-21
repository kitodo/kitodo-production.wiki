Diskutierte Punkte am 8.11.2023

# Strukturbaum
* Es wird für die Anzeige der Strukturelemente im Tab des Strukturbaum vehement als Option die Kombination "Strukturtyp: Haupttitel" vermisst -  
_Kommentar aus der Entwicklung: als [Issue 5882](https://github.com/kitodo/kitodo-production/issues/5882) für den Entwicklungsfonds formuliert / Frage: Wie wird der Vorschlag von M. Ronge in der Diskussion für ein Durchzählen von Strukturelementen ohne Titel eingeschätzt? Im Community Board zunächst kein akuter Bedarf dafür gesehen_

# Paginierung
* funktioniert nicht robust / logisch inkonsistent - _Praxis: Es ist aus Anwendersicht nicht ersichtlich, wann die Auswahlfelder sich zurücksetzen und wann nicht, dadurch entstehen häufig Fehler bei der Paginierung. - Ist das schon partiell bearbeitet durch [Issue 5853](https://github.com/kitodo/kitodo-production/issues/5853)?
2 Scrollbalken führen bei Mausbenutzung zu Irritationen_
* Box mit der Seitenübersicht unzureichend und gleichzeitig zu groß für den wenigen Platz- _Praxis: Im Vergleich zu Kitodo 2, ist der Abschnitt der Paginierung unter Kitodo 3 sehr gestaucht und je nach Bildschirmgröße bzw. Auflösung sehr gestaucht_
* Als zusätzliches Feature die Paginierungsaktivität auf ein ausgewähltes Strukturelement begrenzbar zu machen (weil dieses z.B. unnummeriert ist), ohne umständlich die zugehörigen Seiten einzeln anhaken zu müssen. (Praxiskommentar aus HH: alternativ in der Galerie mit Shift Bilder markieren  => werden im Seitenfenster der Paginierung angehakt)

_=> allg. Kommentar aus der Entwicklung: Diese Funktion sollte auf jeden Fall grundsätzlich überdacht werden! Eine radikale Idee könnte auch darin bestehen, die Paginierung aus dem Kontextmenu in Galerie und Strukturbaum in Verbindung mit den Markierungsfunktionen heraus zu ermöglichen mit anschließendem Dialogfenster zu den Detailparametern. Für diesen Ansatz fehlt aber noch das 'multiselect' für den Strukturbaum. Rückfrage: Wie wichtig ist das Suchfenster im aktuellen Paginierungstab?_


# Metadatentab
* Ergänzung von Metadatenfeldern über das Pluszeichen - _von der Entwicklung umgesetzt in ein [Issue](https://github.com/kitodo/kitodo-production/issues/5886)_

# Detailseite
* Zoomfaktor merken - siehe auch dieses [Issue 5796](https://github.com/kitodo/kitodo-production/issues/5796) - _vor Umsetzung von Konfigurierbarkeit und/oder weiterem Button zum Zurücksetzen auf Defaultzoomstufe sollten wir noch Andrés im Issue formulierten Ansatz zum Zurücksetzen auf Default beim nächsten Vorgang diskutieren_  
* einfaches Weiterblättern über Pfeiltasten - _Praxis: lösbar über Konfiguration von [Tastaturkürzeln](https://github.com/kitodo/kitodo-production/wiki/Tastenkombinationen-(Shortcut,-Tastenk%C3%BCrzel))_
* Bildlaufleiste verbreitern können für mehr Überblick siehe auch letzten Punkt "Integrierte Nutzung von Galerie und Detailseite"
* Feststellmöglichkeit für eine bestimmte Einzelseite wie Inhaltsverzeichnis - siehe auch letzten Punkt "Integrierte Nutzung von Galerie und Detailseite" _Kommentar aus der Entwicklung: Ergänzung des Kontextmenüs in Galerie und Strukturbaum für Aufruf einer Einzelseite in ein separates Browserfenster - Idee niedergelegt in [Issue 5887](https://github.com/kitodo/kitodo-production/issues/5887)_

# Galerie
* physische Seitenzahl bei den Thumbnails immer sichtbar statt nur beim Hovern - _Kommentar aus der Entwicklung: überschaubarer Aufwand - leichte Verkleinerung des Bildes für Rahmen ist hinzunehmen, da vergrößterte Ansicht des Thumbnails beim Hovern Teil des nächten Releases sein wird._ - _Idee niedergelegt in [Issue 5928](https://github.com/kitodo/kitodo-production/issues/5928)_
* Verknüpfen von Seiten über verschiedene Hierachiestufen hinweg nicht möglich - _Kommentar aus der Entwicklung: Hierarchieübergreifend in der Tat im Code unterbunden => von Anwenderseite noch genauer festzulegen, was ermöglicht werden soll bzw. ob es auch auszuschließende Szenarien gibt_ , siehe [Issue 5457](https://github.com/kitodo/kitodo-production/issues/5457)

# Integrierte Nutzung von Galerie und Detailseite
=> Gleichzeitige Nutzung von Galerie und Detailseite ermöglichen - _evtl. nicht mehr notwendig mit dem zukünftigen größeren Bild beim Hovern in der Galerie und dem Angebot, eine Einzelseite in einem separaten Browserfenster öffnen zu können_

# Allgemeine Punkte
* Benutzereinstellungen mit Doku hinterlegen _(Bedarf noch genauer klären)_
* Schritt zurück ermöglichen - _Kommentar aus der Entwicklung, da Kitodo.Production eine Webapplikation und keine Desktopanwendung ist, wäre eine Umsetzung in der Tat sehr aufwändig_
* Nicht beim Praxistreffen besprochen - aber immer wieder aufgerufen: Konfigurierbarkeit des Layouts für den Metadateneditor auch für den Aufruf von der Vorgangsliste aus ermöglichen _Praxis: Aktuell lässt sich über das Werkzeugsymbot im ME nur bei Aufruf aus der Aufgabenliste das Layout für weitere Aufrufe speichern. Hier ist der Clou, dass pro Aufgabe ein unterschiedliches Layout für den festgelegt werden kann (z.B. QK oder Erfassung) - damit ist aber unklar, welches Layout bei Aufruf aus der Vorgangsliste herangezogen werden soll. Vorschlag aus der Entwicklung in [Issue 5888](https://github.com/kitodo/kitodo-production/issues/5888) zusammengefasst_

## gelöst in neuster Version
* Eingabe des Fragezeichens in einem Metadatenfeld => [Issue 5819](https://github.com/kitodo/kitodo-production/issues/5819)


Ergänzung André Hohmann: Hinweis auf Diskussion: [Barcamp: Usability Metadateneditor](https://github.com/kitodo/kitodo-production/discussions/5881)
