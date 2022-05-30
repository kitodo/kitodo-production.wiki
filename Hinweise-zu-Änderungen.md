## Anlegen der Vorgänge - Projektabhängige Werte

### Allgemeines

In Kitodo.Production 3.x sind keine projektspezifischen Anpassungen beim Anlegen der Vorgänge mehr möglich. Dies betrifft unter anderem die Felder:

* Digitale Kollektionen
* Fußleiste
* Mit-Herausgeber des Digitalisats 

Dafür werden beim Import einige PICA-Felder ausgewertet, um diese Felder beim Import zu belegen.

### Digitale Kollektionen

Im Feld "Digitale Kollektionen" werden die ausgewählten Kollektionen - unabhängig ob maschinell beim Import oder manuell beim Ergänzen der Metadaten - mit einem grünem Haken und einer grauen Hintergrundfarbe gekennzeichnet

![Kollektionen01](https://user-images.githubusercontent.com/66619864/170958108-5f657776-4e6b-4987-a238-f9fd32fa5929.jpg)

## Vorgangsliste - Überordnungen erhalten eigene Vorgänge

Überordnungen bei Zeitschriften, mehrbändigen Werken, Zeitungen etc. erhalten einen eigenen Vorgang, der mit den darunter liegenden Vorgängen verknüpft ist. Im Metadateneditor werden Bände als Strukturelemente angezeigt, die nicht bearbeitet werden können. In der Vorgangsliste sind die Vorgänge mit Symbolen gekennzeichnet und enthalten Links zu den Vorgängen. 

Überordnungen in der Vorgangsliste - ohne weitere Informationen. 

![Überordnung02](https://user-images.githubusercontent.com/66619864/170958391-e492cb67-331e-4c20-80d9-51ed6e84ae86.jpg)

Überordnungen in der Vorgangsliste - mit weiteren Informationen zu den verknüpften Bänden.

![Überordnung01](https://user-images.githubusercontent.com/66619864/170958598-165f00e0-1a86-4f46-96ad-1907ceffc7ef.jpg)

Bände in der Vorgangsliste - ohne weitere Informationen.

![Überordnung03](https://user-images.githubusercontent.com/66619864/170958723-2c3c3798-9eef-4abf-be0d-48a482342e88.jpg)

Bände in der Vorgangsliste - mit weiteren Informationen zu den verknüpften Überordnungen.

![Überordnung04](https://user-images.githubusercontent.com/66619864/170958874-bc79bbd7-5d09-4fe7-b6d4-6ba0bb61ec4c.jpg)

## Aufgabe - Generieren von Vorschaubildern

Die Bilder für den Metadateneditor (Galerie und Vollansicht) werden in Kitodo.Production in einer zusätzlichen Aufgabe nach der Aufgabe "Scannen" generiert. Dies muss beim Hoch- und Runtersetzen der Vorgänge in der Vorgangsliste berücksichtigt werden.

![AufgabeGenerieren01](https://user-images.githubusercontent.com/66619864/170959123-8384dce1-2089-4314-99e2-f2bfcaab2af8.jpg)
 