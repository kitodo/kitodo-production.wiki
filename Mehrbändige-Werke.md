## Allgemeines

ℹ️ **Änderung zu Kitodo.Production 2.x**: In Kitodo.Production werden auch für die Überordnungen Vorgänge angelegt.

Beim Metadatenimport mehrbändiger Werke muss berücksichtigt werden, ob die Überordnung schon in Kitodo.Production vorhanden ist oder nicht. Davon ist abhängig, welcher Wert in Importtiefe eingetragen wird. 

1. Die Überordnung ist nicht in Kitodo.Production vorhanden und soll mit dem Band importiert und verknüpft werden → Importtiefe = 2
2. Die Überordnung soll nicht mit dem Band importiert und verknüpft werden → Importtiefe = 1
  * Diese Option wird angewendet, wenn neue Vorgänge angelegt werden, diese aber mit Überordnungen mit einer SWN verknüpft werden müssen. 
3. Die Überordnung ist in Kitodo.Production vorhanden und soll mit dem Band verknüpft werden → Importtiefe = 1

## Überordnungen

Es wird empfohlen, zuerst den Vorgang der Überordnung anzulegen, um die Kollektionen oder andere Metadaten zu ergänzen oder zu bearbeiten.

Das Anlegen des Vorgangs einer Überordnung gleicht dem [Anlegen eines Vorgangs einer Mongrafie](https://github.com/kitodo/kitodo-production/wiki/Monografien_3x). Es können Metadaten hinzugefügt oder geändert werden.

