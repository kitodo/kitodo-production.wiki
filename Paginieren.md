# Paginierung einlesen
Seit der Version 1.10 werden die Images automatisch eingelesen und als _uncounted_ bezeichnet. Zudem werden alle Images dem Band, beziehungsweise der Monografie als ungezählte Seite zugewiesen. 

Da dies in aller Regel nicht mit der Paginierung des Originals übereinstimmt, kann die Paginierung anhand des Originals eingegeben werden. Die Paginierung dient jedoch nur der besseren Benutzbarkeit. Technisch gesehen, kann jedem Image eine beliebige Seitenummerierung zugewiesen werden. Bevor der Ablauf an einem Beispiel demonstriert wird, werden einige allgemeine Funktionen beschrieben.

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
	* Für Fortgeschrittene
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

# Paginierung für Fortgeschrittene

Kompliziertere Paginierungen lassen sich mit der Menüfunktion _Für Fortgeschrittene_ erstellen. Diese kann zum Beispiel eingesetzt werden, um die Unterseitenzählung enthaltener Werke zu generieren. Ein Beispiel: In einer Publikumszeitschrift ist auf Seite [26] ein elfseitiger Werbeträger eingeklebt (die Rückseite des Werbeträgers ist vollflächig verklebt). Erreicht werden soll folgende Paginierung:

* …
* 25
* ([26] - [1])
* ([26] - 2 3)
* ([26] - 4 5)
* ([26] - 6 7)
* ([26] - 8 9)
* ([26] - 10 11)
* 27

Während die Zeile `([26] - [1])` am einfachsten durch Freitexteingabe erstellt wird, wäre es schön, die folgenden Zeilen automatisch erzeugen zu lassen. Dies kann durch eingabe des folgenden Textes in das Feld erreicht werden: ``([`26` - 2 3)``. Der von _Accent Graves_ umschlossene Text wird dabei als Text verstanden, übrige Zahlen als Zahlen, die zu inkrementieren sind. Wird einer Zahl eine hochgestellte Ziffer nachgestellt, wird der Zähler um diesen Wert inkrementiert, so erzeugt `1²` die Zahlenfolge 1, 3, 5, …, `1³` die Zahlenfolge 1, 4, 7, …. Die hochgestellte Null (Grad-Zeichen, `°`) verhindert das hochzählen des Zählers nach einer Zahl, das Zeichen `½` führt zur doppelten Zählung (für Blattzählung). Die Eingabe `3½` erzeugt die Zählung 3, 3, 4, 4, …. Mit dem umgekehrten Fragezeichen (`¿`) wird das jeweils nachfolgende Zeichen nur auf der zwischengeschobenen Seite ausgegeben, mit dem umgekehrten Rufzeichen (`¡`) nur auf der eigentlichen Seite. Die Eingabe `1°¡r¿v½` erzeugt die Paginierung 1r, 1v, 2r, 2v, …. (Nach der 1 wird der Zähler noch nicht hochgezählt (sonst bekämen wir 1r, 2v, 4r, 5v, …), am Ende der Sequenz um ½.) Um mit einem halben Zählerstand zu beginnen, kann das `½` auch an den Anfang gestellt werden. Die Eingabe `½2°¡r¿v½` erzeugt die Paginierung 2v, 3r, 3v, …. Auch folgendes wäre möglich: `1° (¡V¡o¡r¡d¡e¡r¿R¿ü¿c¿kseite)½` erzeugt 1 (Vorderseite), 1 (Rückseite), 2 (Vorderseite), 2 (Rückseite), …

Die Paginierung für Fortgeschrittene unterstützt arabische und großgeschriebene sowie kleingeschriebene römische Zahlen. Zur Eingabe der Sonderzeichen werden Buttons angezeigt. Die Paginierung für Fortgeschrittene kann über den Konfigurationsparameter `advancedPaginationEnabled=false` ausgeschaltet werden, falls dieses erforderlich ist.