# Einleitung
In Kitodo.Production besteht die Möglichkeit, nach dem Anlegen eines [Vorgangs](https://github.com/kitodo/kitodo-production/wiki/Vorgang) einen Laufzettel zu erstellen, der die wichtigsten Informationen eines Vorgangs (Vorgangstitel, Signatur, ...) beinhaltet.

# Laufzettel drucken 
Es gibt zwei Möglichkeiten, den Druck von Laufzetteln in Kitodo.Production auszulösen. Zum einen nach dem Anlegen eines Vorgangs (siehe: [Weiteren Vorgang anlegen](https://github.com/kitodo/kitodo-production/wiki/Neuen-Vorgang-anlegen#weiteren-vorgang-anlegen)). Zum anderen kann in der Trefferliste von _Vorgang suchen_ unter _Aktionen_ ein Laufzettel jedes angezeigten Vorgangs aufgerufen werden. 

![](images/Laufzettel3.jpg)


# Konfiguration
Das Layout oder die Inhalte des Laufzettels kann in Kitodo.Production jedoch nicht bearbeitet werden. Die Laufzettelvorlagen werden im Hintergrund gespeichert und können in Kitodo.Production unter dem Menüpunkt Laufzettel angezeigt werden:

![](images/Laufzettel1.jpg)

Beim Anlegen eines neuen Laufzettels kann in Kitodo.Production nur dessen Benennung gewählt werden. In das zweite Feld wird der Name der Datei des Laufzettels (docket.xsl) eingetragen, die in einem bestimmten Ordner im Kitodo-Verzeichnis liegen muss. Änderungen am Aufbau und Aussehen des Laufzettels müssen in dieser Datei durchgeführt werden.

Nach der [Installationsanleitung](https://github.com/kitodo/kitodo-production/wiki/Installationsanleitung-f%C3%BCr-Goobi.Production-CE-1.10) befindet sich die Datei (oder die Dateien) in dem in *goobi_config.properties* angegebene *xsltFolder*. 
Eine Beispiel-Datei findet sich unter: [https://github.com/kitodo/kitodo-production/blob/1.11.x/Goobi/config/docket.xsl](https://github.com/kitodo/kitodo-production/blob/1.11.x/Goobi/config/docket.xsl). 

![](images/Laufzettel2.jpg)

In der Goobi-Mailing-Liste gibt es einen Thread zu diesem Thema: https://maillist.slub-dresden.de/pipermail/goobi-community/Week-of-Mon-20130923/000310.html. 

