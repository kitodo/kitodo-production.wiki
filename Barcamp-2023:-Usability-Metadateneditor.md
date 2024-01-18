Diskutierte Punkte am 8.11.2023

# Strukturbaum
* Es wird für die Anzeige der Strukturelemente im Tab des Strukturbaum vehement als Option die Kombination "Strukturtyp: Haupttitel" vermisst
 
_Kommentar aus der Entwicklung: als [Issue](https://github.com/kitodo/kitodo-production/issues/5882) für den Entwicklungsfonds formuliert_

# Paginierung
* funktioniert nicht robust / logisch inkonsistent - _Praxis: Es ist aus Anwendersicht nicht ersichtlich, wann die Auswahlfelder sich zurücksetzen und wann nicht, dadurch entstehen häufig Fehler bei der Paginierung.
2 Scrollbalken führen bei Mausbenutzung zu Irritationen_
* Box mit der Seitenübersicht unzureichend und gleichzeitig zu groß für den wenigen Platz- _Praxis: Im Vergleich zu Kitodo 2, ist der Abschnitt der Paginierung unter Kitodo 3 sehr gestaucht und je nach Bildschirmgröße bzw. Auflösung sehr gestaucht_
* Als zusätzliches Feature die Paginierungsaktivität auf ein ausgewähltes Strukturelement begrenzbar zu machen (weil dieses z.B. unnummeriert ist), ohne umständlich die zugehörigen Seiten einzeln anhaken zu müssen. (Praxiskommentar aus HH: alternativ in der Galerie mit Shift Bilder markieren  => werden im Seitenfenster der Paginierung angehakt)

# Metadatentab
* Ergänzung von Metadatenfeldern über das Pluszeichen => direkte Eingabe des Wertes an dieser Stelle ermöglichen! ... siehe Issue

# Detailseite
* Zoomfaktor merken - siehe auch dieses [Issue](https://github.com/kitodo/kitodo-production/issues/5796)
* einfaches Weiterblättern über Pfeiltasten - _Praxis: alternativ abfangen über Konfiguration von [Tastaturkürzeln](https://github.com/kitodo/kitodo-production/wiki/Tastenkombinationen-(Shortcut,-Tastenk%C3%BCrzel))_
* Bildlaufleiste verbreitern können für mehr Überblick siehe auch letzten Punkt "Integrierte Nutzung von Galerie und Detailseite"
* Feststellmöglichkeit für eine bestimmte Einzelseite wie Inhaltsverzeichnis - siehe auch letzten Punkt "Integrierte Nutzung von Galerie und Detailseite" - siehe Issue .... 

# Galerie
* physische Seitenzahl bei den Thumbnails immer sichtbar statt nur beim Hovern - _Kommentar aus der Entwicklung:überschaubarer Aufwand - leichte Verkleinerung des Bildes für Rahmen ist hinzunehmen, da vergrößterte Ansicht des Thumbnails beim Hovern Teil des nächten Releases sein wird._
* Verknüpfen von Seiten über verschiedene Hierachiestufen hinweg nicht möglich - _Kommentar aus der Entwicklung: Hierarchieübergreifend in der Tat im Code unterbunden => von Anwenderseite noch genauer festzulegen, was ermöglicht werden soll bzw. ob es auch auszuschließende Szenarien gibt

# Integrierte Nutzung von Galerie und Detailseite
=> Gleichzeitige Nutzung von Galerie und Detailseite ermöglichen 

# Allgemeine Punkte
* Benutzereinstellungen mit Doku hinterlegen _(Bedarf noch genauer klären)_
* Schritt zurück ermöglichen - _Kommentar aus der Entwicklung, da Webapplikation und nicht Desktopanwendung in der Tat sehr aufwändig_
* Nicht beim Praxistreffen besprochen: Konfigurierbarkeit des Layouts für den Metadateneditor auch für den Aufruf von der Vorgangsliste aus _Praxis: Aktuell lässt sich über das Werkzeugsymbot im ME nur bei Aufruf aus der Aufgabenliste das Layout für weitere Aufrufe speichern. Hier ist der Clou, dass pro Aufgabe ein unterschiedliches Layout festgelegt werden kann (z.B. QK oder Erfassung)_

## gelöst in neuster Version
* Eingabe des Fragezeichens in einem Metadatenfeld => [Issue 5819](https://github.com/kitodo/kitodo-production/issues/5819)



