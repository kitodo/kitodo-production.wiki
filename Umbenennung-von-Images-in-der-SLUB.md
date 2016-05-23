## Einleitung

In der SLUB werden die Images eines Vorgangs nach einem bestimmten Muster benannt (acht Stellen, jeweils um eine Stelle erhöht und tif klein geschrieben): 

- 00000001.tif 

- 00000002.tif

- 00000003.tif

Auch nach Korrekturen muss diese Regel eingehalten werden. In der SLUB wird für das Batch-Umbenennen die Software IrfanView genutzt. Auf dieser Seite wird beschriben, wie sie angewendet wird und welche Voreinstellungen vorgenommen werden müssen. 

**HINWEIS**: Wenn Dateien in mehreren Ordnern gleichzeitig umbenannt werden sollen, empfiehlt sich der [Advanced Renamer](https://advancedrenamer.com/). Mit diesem Programm können über den Befehl `<Inc NrDir:00000001>.<Ext>` Dateien in mehreren Unterordnern Goobi-konform umbenannt werden. 

## Voreinstellungen

Zuerst wird die Batch-Funktion von IrfanView aufgerufen: 

![](images/Batch_Umbenennen01.jpg =550x)

Es öffnet sich ein neues Fenster, in dem einige Voreinstellungen vorgenommen werden müssen. 

- *Batch-Umbenennen* 
- *Optionen*
- *Sortieren*
- *Hinzufügen*, *Entfernen*, ...

![](images/Batch_Umbenennen02.jpg =550x)


*Batch-Umbenennen* auswählen 

**ACHTUNG**: ansonsten werden die Images in ein anderes Format konvertiert, das in der Auswahlbox darunter ausgewählt ist! 


*Optionen* 

Hier wird definiert, wie die Dateien benannt werden. 

![](images/Batch_Umbenennen03.jpg =225x)

- *Name (Muster)*: Die Anzahl der Rauten gibt die Anzahl der Stellen des Dateinamens an (SLUB: acht). 
- *Start-Zähler*: Hier wird die Ziffer eingetragen, die die erste Datei benennt (SLUB: eins). 
- *Erhöhung*: Hier wird die Ziffer eingetragen, um die die Benennung der Dateinamen erhöht wird (SLUB: eins). 
- *Eingangs/Original-Dateien umbenennen (auf eigenes Risiko !!!)*: Hier wird eingestellt, dass die bestehende Benennung überschrieben wird. 
- *wenn der gleiche Dateiname existiert*: Hier kann eingestellt werden, ob gleiche Dateinamen überschrieben werden. 

*Sortieren* 

![](images/Batch_Umbenennen04.jpg =225x) 

Hier wird definiert, wie die Dateien sortiert werden. Es muss darauf geachtet werden, dass sie immer so sortiert sind, dass eine Umbennung keine Umsortierung verursacht. 
In der SLUB werden die Dateien in aller Regel *nach Name (aufsteigend)* sortiert. 

Zudem wird der Haken bei *Automatisch sortieren nach Einfügen* gesetzt, um ein ständiges Einstellen der Sortierung zu vermeiden. 

## Ablauf

Zunächst wird die Batch-Funktion von IrfanView aufgerufen. Es wird das zuvor beschriebene Fenster angezeigt. 

![](images/Batch_Umbenennen05.jpg =550x)

Hier muss der Ordner ausgewählt werden, in dem sich die Images befinden, welche umbenannt werden sollen. 

Die Dateien werden in dem großen Fenster angezeigt. Um sie umbenennen zu können, müssen diese jedoch in dem kleineren Fenster darunter angezeigt werden. Dies wird erreicht durch die Buttons *Hinzufügen* und *Alle hinzufgen*. Mit den Buttons *Entfernen*, *Alle entfernen* können Dateien wieder aus dem Fenster entfernt werden. 

Wenn alle Dateien korrekt sortiert angezeigt werden und die Voreinstellungen korrekt sind, wird mit *Start* der Batch-Umbenennungsprozess gestartet.