Diskutierte Punkte am 8.11.2023

# Strukturbaum
* Es wird für die Anzeige der Strukturelemente im Tab des Strukturbaum vehement als Option die Kombination "Strukturtyp: Haupttitel" vermisst
 
_Kommentar / Frage:_ Kombination aus Strukturtyp und Haupttitel war eigentlich in der [Diskussion 4925](https://github.com/kitodo/kitodo-production/discussions/4925) vorgesehen - nun als [Issue](https://github.com/kitodo/kitodo-production/issues/5882) für den Entwicklungsfonds formuliert

# Paginierung
* funktioniert nicht robust / logisch inkonsistent - _Praxis: Es ist aus Anwendersicht nicht ersichtlich, wann die Auswahlfelder sich zurücksetzen und wann nicht, dadurch entstehen häufig Fehler bei der Paginierung.
2 Scrollbalken führen bei Mausbenutzung zu Irritationen_
* Box mit der Seitenübersicht unzureichend und gleichzeitig zu groß für den wenigen Platz- _Praxis: Im Vergleich zu Kitodo 2, ist der Abschnitt der Paginierung unter Kitodo 3 sehr gestaucht und je nach Bildschirmgröße bzw. Auflösung sehr gestaucht_
* Als zusätzliches Feature die Paginierungsaktivität auf ein ausgewähltes Strukturelement begrenzbar zu machen (weil dieses z.B. unnummeriert ist), ohne umständlich die zugehörigen Seiten einzeln anhaken zu müssen. (Praxiskommentar aus HH: alternativ in der Galerie mit Shift Bilder markieren  => werden im Seitenfenster der Paginierung angehakt)

# Metadatentab
* Ergänzung von Metadatenfeldern über das Pluszeichen => direkte Eingabe des Wertes an dieser Stelle ermöglichen!

# Detailseite
* Zoomfaktor merken - siehe auch dieses [Issue](https://github.com/kitodo/kitodo-production/issues/5796)
* einfaches Weiterblättern über Pfeiltasten - _Praxis: alternativ abfangen über Konfiguration von [Tastaturkürzeln](https://github.com/kitodo/kitodo-production/wiki/Tastenkombinationen-(Shortcut,-Tastenk%C3%BCrzel))_
* Bildlaufleiste verbreitern können für mehr Überblick siehe auch letzten Punkt "Integrierte Nutzung von Galerie und Detailseite"
* Feststellmöglichkeit für eine bestimmte Einzelseite wie Inhaltsverzeichnis - siehe auch letzten Punkt "Integrierte Nutzung von Galerie und Detailseite" 

# Galerie
* physische Seitenzahl bei den Thumbnails immer sichtbar statt nur beim Hovern
* Verknüpfen von Seiten über verschiedene Hierachiestufen hinweg nicht möglich - _noch genau zu testen_

# Integrierte Nutzung von Galerie und Detailseite
=> Gleichzeitige Nutzung von Galerie und Detailseite ermöglichen 

# Allgemeine Punkte
* Benutzereinstellungen mit Doku hinterlegen
* Schritt zurück ermöglichen - wahrscheinlich zu aufwändig in der Programmierung??

## gelöst in neuster Version
* Eingabe des Fragezeichens in einem Metadatenfeld => [Issue 5819](https://github.com/kitodo/kitodo-production/issues/5819)



