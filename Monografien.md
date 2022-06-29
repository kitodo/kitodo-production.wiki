Für Monografien oder weitere nicht-hierarchische Dokumenttypen wird in dem Feld "Importtiefe" immer 1 eingetragen. Der Identifier (zum Beispiel die PPN) des Digitalisats wird in das Feld "Wert" eingetragen und die Suche durch "OPAC durchsuchen" ausgelöst.

Nach der erfolgreichen Suche werden unter dem Reiter "Vorgangsmetadaten" die importierten Metadaten angezeigt und können bei Bedarf korrigiert oder ergänzt werden. Zum Beispiel kann der Schrifttyp oder die Kollektion hinzugefügt werden.

ℹ️ **Tipp**: Durch das Import XSLT ist es deutlich einfacher, Werte aus bestimmten Feldern zu transformieren. In der SLUB werden zum Beispiel die K10plus-Felder 4048, 4065, 4110 und 4980 ausgewertet, um den Besitzer des Digitalisats, den Besitzer der Vorlage, die Kollektionen, oder die Rechteinformation maschinell in Kitodo einzutragen. Diese Werte unterscheiden sich in vielen Fällen in K10plus und in Kitodo und werden während des Imports dementsprechend angepasst. 

Ansicht Basisdaten (Vorgangsdaten) und Metadaten

![image](https://user-images.githubusercontent.com/14835770/176440488-9f860cca-b864-414c-8304-dfbf28d7d4f7.jpg)

ℹ️ **Tipp**: Bei umfangreichen Auswahl-Auflistungen, wie zum Beispiel Kollektionen, kann die Browser-Suche (Strg + F) genutzt werden, um den gewünschten Wert zügig zu finden und auszuwählen. Dies ist zum Beispiel notwendig, wenn Kollektionsbezeichnungen nicht aus K10plus importiert werden können. 

![image](https://user-images.githubusercontent.com/14835770/176440625-4f979960-7093-4cca-9cd4-e835c4515618.jpg)


Die Werte in den Feldern "Vorgangstitel", "Tif-Header Documentname", "Tif-Header Image-Beschreibung" und "TSL/ATS" werden maschinell beim Import generiert. Mit dem Symbol "Zahnrad" <img src="https://user-images.githubusercontent.com/66619864/169490363-f09f5aec-eb5f-473f-9072-c61707275312.png" width="25" height="25" /> können die Werte für die Felder "Vorgangstitel" und "Tif-Header Documentname" und "Tif-Header Image-Beschreibung" aktualisert werden, falls der "TSL/ATS" oder eine Zählung nach dem Import der Metadaten angepasst wurden. 

![image](https://user-images.githubusercontent.com/14835770/176441153-7af7443c-a966-4323-9d26-6e967098478a.jpg)

Der jeweilige Wert wurde in das Feld "TSL/ATS" eingetragen. Mit der Schaltfläche "Speichern" wird das Anlegen des Vorgangs abgeschlossen.

***

**HINWEIS (2022-06-29):** Der TSL/ATS wird nicht mehr maschinell eingetragen, sondern muss manuell hinzugefügt werden. Der Wert kann aus dem Feld `Vorgagnstitel` kopiert und eingefügt werden. 
Siehe: [5207 - TSL/ATS is not created and validated anymore during metadata import](https://github.com/kitodo/kitodo-production/issues/5207)

***
![image](https://user-images.githubusercontent.com/14835770/176441500-e1fb7b1b-d06d-4709-affc-439b6e3790cc.jpg)
