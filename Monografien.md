Für Monografien oder weitere nicht-hierarchische Dokumenttypen wird in dem Feld "Importtiefe" immer 1 eingetragen. Der Identifier (zum Beispiel die PPN) des Digitalisats wird in das Feld "Wert" eingetragen und die Suche durch "OPAC durchsuchen" ausgelöst.

Nach der erfolgreichen Suche werden unter dem Reiter "Vorgangsmetadaten" die importierten Metadaten angezeigt und können bei Bedarf korrigiert oder ergänzt werden. Zum Beispiel kann der Schrifttyp oder die Kollektion hinzugefügt werden.

ℹ️ **Tipp**: Durch das Import XSLT ist es deutlich einfacher, Werte aus bestimmten Feldern zu transformieren. In der SLUB werden zum Beispiel die K10plus-Felder 4048, 4065, 4110 und 4980 ausgewertet, um den Besitzer des Digitalisats, den Besitzer der Vorlage, die Kollektionen, oder die Rechteinformation maschinell in Kitodo einzutragen. Diese Werte unterscheiden sich in vielen Fällen in K10plus und in Kitodo und werden während des Imports dementsprechend angepasst. 

Ansicht Basisdaten (Vorgangsdaten)

![image](https://user-images.githubusercontent.com/66619864/169489130-e7df1f7b-5196-43af-b465-f864987bec90.png)

Ansicht Metadaten

![image](https://user-images.githubusercontent.com/66619864/169489210-2965168b-a001-4a5f-b433-b8a244681cc2.png)

ℹ️ **Tipp**: Bei umfangreichen Auswahl-Auflistungen, wie zum Beispiel Kollektionen, kann die Browser-Suche (Strg + F) genutzt werden, um den gewünschten Wert zügig zu finden und auszuwählen. Dies ist zum Beispiel notwendig, wenn Kollektionsbezeichnungen nicht aus K10plus importiert werden können. 

![image](https://user-images.githubusercontent.com/66619864/169489361-9f4ed594-fae9-49e5-a830-70baa7359df3.png)

Die Werte in den Feldern "Vorgangstitel", "Tif-Header Documentname", "Tif-Header Image-Beschreibung" und "TSL/ATS" werden maschinell beim Import generiert. Mit dem Symbol "Zahnrad" <img src="https://user-images.githubusercontent.com/66619864/169490363-f09f5aec-eb5f-473f-9072-c61707275312.png" width="25" height="25" /> können die Werte für die Felder "Vorgangstitel" und "Tif-Header Documentname" und "Tif-Header Image-Beschreibung" aktualisert werden, falls der "TSL/ATS" oder eine Zählung nach dem Import der Metadaten angepasst wurden. 

![image](https://user-images.githubusercontent.com/66619864/169489520-409081a8-35b7-47a9-a821-dc36dd37911b.png)

Der jeweilige Wert wurde in das Feld "TSL/ATS" eingetragen. Mit der Schaltfläche "Speichern" wird das Anlegen des Vorgangs abgeschlossen.


***

**HINWEIS:** Der TSL/ATS wird nicht mehr maschinell eingetragen, sondern muss manuell hinzugefügt werden. Es kann der Wert aus dem Feld `Vorgagnstitel` kopiert und eingefügt werden. 
Siehe: [5207 - TSL/ATS is not created and validated anymore during metadata import](https://github.com/kitodo/kitodo-production/issues/5207)

***


![image](https://user-images.githubusercontent.com/66619864/169489604-ed7e419d-3a03-4a4a-9064-2d1f758716bf.png)

