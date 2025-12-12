## Allgemeines

### Neu in Kitodo.Production 3.x

1 - Das Paginierungsfenster wird angezeigt, wenn der blaue Kreis mit der weißen Spitze bei "Paginierung" ausgewählt wird und danach das Fenster "Metadaten" hochgeklappt wird

2 - Es stehen mehrere Möglichkeiten zur Auswahl des ersten zu paginierenden Images zur Verfügung:

* Im Bereich Strukturbaum
* Im Bereich Vorschaubilder/Detailansicht 
* Im Bereich Paginierung

### Allgemeine Funktionen
Die Paginierung wird ansonsten mit den gleichen Elementen und Werten durchgeführt wie in [Kitodo.Production 2.x](https://github.com/kitodo/kitodo-production/wiki/Paginieren). 

**Paginierung**
* _arabisch_
* _römisch_
* _unnummeriert_
* _Freitext_
* _alphabetisch_ [ab Version 4.0]
* _Für Fortgeschrittene_

**Paginierungsstartwert**
* _Wenn eine Seitenzählung erst mit 5 beginnt, kann hier 5 eingetragen werden_

**Paginierungsumfang**
* _Nur die markierten Seiten_: Zuweisung der ausgewählten Zählung auf bestimmte Images
* _Ab der ersten markierten Seite_: Zuweisung der ausgewählten Zählung auf alle Images ab einem bestimmten Image

**Zählung**
* _Seitenzählung_
* _Spaltenzählung_
* _Blattzählung_
* _Blattzählung recto-verso_
* _Blattzählung verso-recto_ [ab Version 4.0]
* _Seitenzählung recto-verso_
* _Seitenzählung Doppelseiten_

**Fingierte Paginierung**
* _die ausgewählte Zählung wird in eckigen Klammern dargestellt_


### Seitenauswahl

Wenn der _Paginierungsumfang_ auf den Wert _"Nur die markierten Seiten"_ gestellt wurde, werden nur die markierten Seiten paginiert.
Die Seiten können dafür über verschiedene Wege ausgewählt werden. Einzelne Seiten können durch einen Linksklick im Strukturbaum und der Galerie ausgewählt werden.
Durch folgende Kombinationen können mehrere Seiten ausgewählt werden:
- `Strg + Linksklick` im Strukturbaum oder Galerie fügt die angeklickte Seite zur bestehenden Auswahl hinzu (oder entfernt diese, wenn diese bereits ausgewählt war)
- `Umschalttaste + Linksklick` im Strukturbaum oder Galerie wählt alle Seiten zwischen der als erstes und als zweites angeklickten Seite aus, inklusive der beiden angeklickten Seiten (Beim zweiten Klick muss die Umschalttaste/Shift gedrückt gehalten werden).
- Über das Kontextmenü im Strukturbaum können mit der Option _"Zugewiesene Medien auswählen"_ alle Seite des entsprechenden Strukturelements ausgewählt werden [Ab Version 4.0]
- Im Paginierungsbereich können die gewünschten Seiten durch markieren der entsprechenden Checkboxen in der Liste aller Seiten ausgewählt werden (Nur Versionen 3.x)

## Beispiele

### Bereich Strukturbaum

**Einfache Paginierung**

![PaginierungStrukturbaumEinfach](https://user-images.githubusercontent.com/66619864/170947078-50b2414e-2d31-4961-9e04-bb07b9075a9a.gif)

**Unterbrochene Paginierung**

![PaginierungStrukturbaumUnterbrochen](https://user-images.githubusercontent.com/66619864/170952538-a3fc9d6b-ddda-4a66-bdf6-86bdfd7fcacb.gif)

### Bereich Vorschaubilder/Detailansicht

**Einfache Paginierung**

![PaginierungGalerieEinfach](https://user-images.githubusercontent.com/66619864/170952837-9f75b89e-d78c-4c4f-9943-7efaa21f7992.gif)

### Bereich Paginierung
ℹ️ _Die hier gezeigte Seitenauswahl im Paginierungsbereich ist nur in den Versionen 3.x verfügbar.  
Ab Version 4.0 sollten die Seiten über den Strukturbaum oder die Galerie ausgewählt werden. Die Box zur Seitenauswahl im Paginierungsbereich wird mit Version 4.0 entfernt, da Strukturbaum und Galerie erweitert werden und die selben Möglichkeiten bieten._

**Paginierung mit Unterbrechungen in der Zählung**

In diesem Beispiel wird die Paginierung von vereinzelten ungezählten Seiten unterbrochen.

![Paginierung_Unterbrechung](https://user-images.githubusercontent.com/66619864/169508205-36348b51-e6bb-4af9-84c4-980dd14aace2.gif)

**Paginierung mit wenigen vereinzelten gezählten Seiten**

In diesem Beispiel wird die Mehrfachauswahl der Seiten genutzt.

![Paginierung_Mehrfachauswahl](https://user-images.githubusercontent.com/66619864/169549850-92b0cf9b-8412-42d4-9ba4-ccdcc7d50703.gif)

**Paginierung mit arabischer und römischer Seitenzählung**

![Paginierung-Arabisch-Römisch](https://user-images.githubusercontent.com/66619864/169521229-50717932-ea7c-46fc-a55d-a8be7a2eef12.gif)

## Paginierung für Fortgeschrittene

Kompliziertere Paginierungen lassen sich mit der Menüfunktion _Für Fortgeschrittene_ erstellen. In einfachen Fällen verhält sich die Paginierung intuitiv, erkennt Wörter, Ziffern, groß- und kleingeschriebene römische Zahlen sowie Doppelseitenpaginierung in beiden Richtungen automatisch.

| Beispiel | Eingabe | Erwartbare Paginierung |
| --- | --- | --- |
| Ziffer in Klammern | `(4)` | (4), (5), (6), … |
| Wort und Ziffer | `Seite 1` | Seite 1, Seite 2, Seite 3, … |
| Fiktive kleine römische Zahlen | `[iii]` | [iii], [iv], [v], … |
| Spaltenzählung, teils fikitiv | `[4] [5] 6` | [4] [5] 6, [7] [8] 9, [10] [11] 12, … |
| Doppelseitenpaginierung rechts-nach-links | `3 2` | 3 2, 5 4, 7 6, … |
| Zahlen überspringen | `3 6` | 3 6, 9 12, 15 18, … |
| Gemischte Zahlentypen | `[ii] 3` | [ii] 3, [iv] 5, [vi] 7, … |

Die Schrittweite des Zählers lässt sich auch explizit durch anhängen einer hochgestellten Ziffer bestimmen. Diese lassen sich durch Buttons oder, je nach Betriebssystem und Tastatureinstellungen durch Tastenkombinationen eingeben:

| Zeichen | Schrittweite | Button | QWERTZ, Windows | Neo |
| --- | --- | --- | --- | --- |
| `°` | 0 | <kbd>+0</kbd> | <kbd>⇧</kbd> + <kbd>^</kbd> | <kbd>⇧</kbd> + <kbd>1</kbd> |
| `½` | +½ | <kbd>+½</kbd> | <kbd>Alt</kbd> + (<kbd>1</kbd>, <kbd>7</kbd>, <kbd>1</kbd>)* | <kbd>Mod3</kbd> + <kbd>Tab</kbd>, <kbd>1</kbd>, <kbd>2</kbd> |
| `¹` | +1 | <kbd>+1</kbd> | <kbd>Alt</kbd> + (<kbd>0</kbd>, <kbd>1</kbd>, <kbd>8</kbd>, <kbd>5</kbd>)* | <kbd>^</kbd>, <kbd>1</kbd> |
| `²` | +2 | <kbd>+2</kbd> | <kbd>AltGr</kbd> + <kbd>2</kbd> | <kbd>^</kbd>, <kbd>2</kbd> |
| `³` | +3 | <kbd>+3</kbd> | <kbd>AltGr</kbd> + <kbd>3</kbd> | <kbd>^</kbd>, <kbd>3</kbd> |

*) <kbd>Alt</kbd> gedrückt halten, die Ziffernfolge _auf dem Nummernblock_ eingeben, <kbd>Alt</kbd> loslassen

Das Zeichen `½` führt zur halben Schrittweite, das heißt zur doppelten Zählung (für Blattzählung).  
Die Eingabe `3½` erzeugt die Zählung 3, 3, 4, 4, ….  
Mit dem umgekehrten Fragezeichen (`¿`) wird das jeweils nachfolgende Zeichen nur auf der zwischengeschobenen Seite ausgegeben.  
Mit dem umgekehrten Rufzeichen (`¡`) wird das jeweils nachfolgende Zeichen nur auf der eigentlichen Seite ausgegeben.  
Die Eingabe `1°¡r¿v½` erzeugt die Paginierung 1r, 1v, 2r, 2v, …. (Nach der 1 wird der Zähler noch nicht hochgezählt (sonst bekämen wir 1r, 2v, 4r, 5v, …), am Ende der Sequenz um ½.)  
Um mit einem halben Zählerstand zu beginnen, kann das `½` auch an den Anfang gestellt werden.  
Die Eingabe `½2°¡r¿v½` erzeugt die Paginierung 2v, 3r, 3v, ….  
Auch folgendes wäre möglich: ``1° (¡`Vorder`¿`Rück`seite)½`` erzeugt 1 (Vorderseite), 1 (Rückseite), 2 (Vorderseite), 2 (Rückseite), …

Von _Accent Graves_/_Gravis_ umschlossener Text (z.B. `` `mil.` ``, die römische Zahl MIL ≙ 1049) wird als Text verstanden. Dies kann eingesetzt werden, um die Unterseitenzählung enthaltener Werke zu generieren.

**Beispiel:** In einer Publikumszeitschrift ist auf Seite [26] ein elfseitiger Werbeträger eingeklebt (die Rückseite des Werbeträgers ist vollflächig verklebt). Erreicht werden soll folgende Paginierung:

* …
* 25
* ([26] - [1])
* ([26] - 2 3)
* ([26] - 4 5)
* ([26] - 6 7)
* ([26] - 8 9)
* ([26] - 10 11)
* 27

Während die Zeile `([26] - [1])` am einfachsten durch Freitexteingabe erstellt wird, wäre es schön, die folgenden Zeilen automatisch erzeugen zu lassen. Dies kann durch Eingabe des folgenden Textes in das Feld erreicht werden: ``([`26` - 2 3)``. 

Von _Acute Accents_/_Akuten_ umschlossener Text (z.B. `´a´`) wird als alphabetische Nummerierung verstanden und erzeugt eine Paginierung nach dem Muster `a, b, c, d, …`. (Nach `z` folgen `aa, ab, ac, …, zz, aaa, aab, …`) [Ab Version 4.0]

Die Paginierung für Fortgeschrittene kann über den Konfigurationsparameter `advancedPaginationEnabled=false` ausgeschaltet werden, falls dieses erforderlich ist.

