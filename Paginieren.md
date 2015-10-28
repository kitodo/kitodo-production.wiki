# Paginierung einlesen
Seit der Goobi Version 1.10 werden die Images automatisch eingelesen und als uncounted bezeichnet. Zudem werden alle Images dem Band, bzw. der Monografie als ungezählte Seite zugewiesen. 

Da dies in aller Regel nicht mit der Paginierung des Originals übereinstimmt, kann die Paginierung anhand des Originals eingegeben werden. Die Paginierung dient jedoch nur der besseren Benutzbarkeit. Technisch gesehen, kann in Goobi jedem Image eine beliebige Seitenummerierung zugewiesen werden. Bevor der Ablauf an einem Beispiel demonstriert wird, werden einige allgemeine Funktionen beschrieben.

# Auswahlflächen

Die Funktionen der Paginierung sind auf zwei Felder aufgeteilt:

* *Auswahl der Seiten*
* *Paginierung festlegen*

![](images/paginierung2.jpg)

## Auswahl der Seiten

Hier können die Images ausgewählt werden, die umbenannt werden sollen und es wird die bestehende Paginierung der Images angezeigt. Die linke Ziffer ist die Nummer des Images, die rechte Ziffer stellt die Seitenzählung des Mediums dar.

## Paginierung festlegen

Hier können unterschiedliche Funktionen genutzt werden:

* Auswahl der Zählung
	* arabisch
	* römisch
	* unnummeriert
	* Freitext
* Eingabe der Ziffer, mit der die Zählung beginnen soll
	* Wenn eine Seitenzählung erst mit 5 beginnt, kann hier 5 eingetragen werden.
* Auswahlbox fikitve Paginierung
	* die ausgewählte Zählung wird in eckigen Klammern dargestellt
* Seitenzählung
	* Seitenzählung
	* Spaltenzählung
	* Blattzählung
	* RectoVerso
	* Blattzählung
	* RectoVerso
	* Seitenzählung
* Auswahl der Images, die von der Zählung betroffen sind ( oder )
	* *Nur die markierten Seiten*: Zuweisung der ausgewählten Zählung auf bestimmte Images
	* *Ab der ersten markierten Seite*: Zuweisung der ausgewählten Zählung auf alle Images ab einem bestimmten Image

# Ablauf

![](images/Images einlesen2.jpg)

Die verschiedenen Zählungen innerhalb einer Vorlage werden nacheinander abgebildet. Über die Funktion *Ab dem gewählten Image* kann eine neue Zählung die vorher Gewählte überschreiben.

Arbeitsschritt Paginierung ausführen:

Ungezählte Seiten am Anfang und/oder am Ende der Vorlage (Einband, Titel, sonstiges):

* Imagenummern markieren
* Paginierung festlegen: unnummeriert –> Funktion *Nur die markierten Seiten*

oder:

* erstes Image markieren
* Paginierung festlegen: unnummeriert –> Funktion *Ab der ersten markierten Seite*

Erste gezählte Seite ermitteln:

* erstes Image mit eingedruckter Seitenzählung aufblättern und in der Auswahl markieren
* Paginierung festlegen
	* Art der Zählung arabisch/römisch/Freitext
	* erste eingedruckte Seitenzahl eingeben
	* Art der Zählung: Seitenzählung/Spaltenzählung/Blattzählung/Recto-Verso
	* Funktion *Ab der markierten Seite* für Übernahme als fortlaufende Zählung

Weitere Seitenzählungen einfügen:

* oben genannten Ablauf wiederholen: Images auswählen - Paginierung festlegen - Funktion Ab der ersten markierten Seite (neu beginnende Zählung) oder Nur die markierten Seiten (zwischengeschobene, abweichende Zählung)

![](images/Images einlesen3.jpg)


Abschließen der Paginierung:

* Funktion *Speichern*: Zwischenspeichern der Eingaben
* Funktion *Speichern und Zurück*: Speichern der Eingaben und Beenden der Bearbeitung des Vorgangs im Metadateneditor
* Funktion *Zurück*: Beenden der Bearbeitung des Vorgangs im Metadateneditor ohne Speichern
 