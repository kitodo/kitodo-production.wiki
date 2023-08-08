# Allgemeines
In Kitodo.Production 3 werden die Metadaten beim Anlegen der Vorgänge in zwei Typen unterteilt: 
* Basisdaten
* Metadaten

In den Vorgangseigenschaften bestehen grob folgende Beziehungen: 
* Basisdaten -> Vorgangsdetails
* Metadaten -> Vorlageneigenschaften/Werkstückeigenschaften

# Basisdaten
Basisdaten werden funktional erstellt und werden von der Anwendung immer benötigt - zum Beispiel, um den Vorgangstitel zu erzeugen. Die Regeln zur Bildung des Vorgangstitels erfolgt zwar je Dokumenttyp im Regelsatz, aber die Werte müssen für die Recherche auch in die Datenbank eingetragen werden. 

# Metadaten
Metadaten werden im Regelsatz konfiguriert und werden in Regel durch Import (Katalog, Upload, Massenimport) hinzugefügt und können im Metadateneditor bearbeitet werden.