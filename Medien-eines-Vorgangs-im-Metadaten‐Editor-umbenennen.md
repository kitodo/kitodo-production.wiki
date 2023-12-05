(_Diese Funktion wurde in Version_ [3.6.0](https://github.com/kitodo/kitodo-production/releases/tag/kitodo-production-3.6.0) _hinzugefügt_.)

Die Dateinamen von in einem Vorgang verlinkten Medien (d.h. z.b. Bild-, Audio- und Video-Dateien) und OCR-Volltextdateien können im Metadaten-Editor gemäß ihrer Reihenfolge in dem Vorgang umbenannt werden. Die Reihenfolge der Medien in einem Vorgang entspricht dem `ORDER`-Attribut der dazugehörenden `mets:div`-Elemente in der `mets:structMap TYPE="PHYSICAL"` in der METS-Datei eines Vorgangs. D.h. die Dateinamen entsprechen nach der Umbenennung den `ORDER`-Attributen und damit der Reihenfolge der Medien.

Der Dateiname von Medien wird im Strukturbaum des Metadaten-Editors vor dem Doppelpunkt in der Beschriftung eines Blattknotens angezeigt:

![Bildschirmfoto 2023-11-16 um 14 39 23](https://github.com/kitodo/kitodo-production/assets/19183925/da5ccc3d-3a53-4101-87fd-125a3581e4e0)
In diesem Beispiel ist also das Bild mit dem Namen "02.png" an erster Stelle bzw. hat als `ORDER`-Attribut den Wert "1".

Um die Umbenennung auszulösen, klickt man auf den entsprechenden Knopf mit der Beschriftung "Medien umbenennen" in der Kopfzeile des Metadaten-Editors:

![Bildschirmfoto 2023-11-16 um 14 32 43](https://github.com/kitodo/kitodo-production/assets/19183925/4aa8b0a6-c704-4bc8-a9c2-db90e94f4bf2)

Ein Popup-Dialog informiert anschließend darüber, wieiviele Dateien insgesamt umbenannt wurden. Hierbei handelt es sich um die Gesamtanzahl aller umbenannten Dateien, d.h. es werden alle Medienvarianten eines Mediums, die im Projekt konfiguriert wurden (z.B. Thumbnail, Original-Scan, Web-Derivat etc.) einzeln gezählt und die im Ergebnis-Popup angezeigte Anzahl ist in den allermeisten Fällen größer als die Anzahl der angezeigten Seiten (sie entspricht also quasi dem Produkt von Seiten und Dateigruppen):

![Bildschirmfoto 2023-11-16 um 14 41 07](https://github.com/kitodo/kitodo-production/assets/19183925/cb105751-fd77-47c8-9e80-6a9af4c5e513)

**Wichtig**: um die neuen Dateinamen beizubehalten muss im Metadaten-Editor explizit gespeichert werden. Andernfalls werden die Umbenennungen beim Schließen des Editors rückgängig gemacht!

Nach erfolgreicher Umbenennung entsprechen die Dateinamen und damit die Beschriftungen im Strukturbaum ihrer Reihenfolge im Vorgang:

![Bildschirmfoto 2023-11-16 um 14 41 39](https://github.com/kitodo/kitodo-production/assets/19183925/b19701f0-823c-4811-ad77-28df9672ef53)

Ob der Knopf zur Medienumbenennung und damit die dazugehörige Funktion überhaupt zur Verfügung steht, wird über ein neues Recht mit dem gleichen Namen "Medien umbenennen" geregelt und steht bei der Konfiguration einer Rolle zur Verfügung:

![Bildschirmfoto 2023-11-16 um 14 35 11](https://github.com/kitodo/kitodo-production/assets/19183925/47ecd44c-698d-401b-b90b-60fe4d03b3c1)

Dieses Recht ist standardmäßig keiner Rolle zugewiesen und muss bei Bedarf zunächst vergeben werden.

In den Projekteinstellungen kann außerdem eine Zieldateinamenlänge für die Medienumbenennung konfiguriert werden. Diese kontrolliert, wieviele Zeichen die Dateinamen nach der Umbenennung mindestens haben sollen. Wenn der Dateiname nach der Umbenennung kürzer als die hier konfiguriert Länge ist, wird er auf der linken Seite mit Nullen aufgefüllt:

![Bildschirmfoto 2023-11-16 um 14 37 54](https://github.com/kitodo/kitodo-production/assets/19183925/a89ef150-9aae-4367-be09-5267eca82de2)
