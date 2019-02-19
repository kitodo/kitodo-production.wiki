# Anpassungen K10plus - Anwendungsfälle
## Wichtige Hinweise
**ACHTUNG!!!** 

* **Die Inhalte dieser Seite sollen die Leserinnen und Leser auf die Auswirkungen der K10plus-Einführung auf die Anwendung von Kitodo.Production aufmerksam machen. Es ist an dieser Stelle nicht möglich, konkrete Lösungen zu beschreiben!**
* **Es besteht kein Anspruch auf die vollständige Erfassung oder Beschreibung der Probleme!**

Siehe auch: [K10plus Anpassungen Konfiguration](https://github.com/kitodo/kitodo-production/wiki/K10plus-Anpassungen-Konfiguration)

## Anwendungsfall Hierarchien

### Einleitung
Es muss berücksichtigt werden, dass die Umstellung auf 10-stellige PPN Auswirkungen auf die Bearbeitung und Darstellung von Hierarchien hat. 

### Beschreibung
Wenn Bände oder Ausgaben einer Zeitschrift, einer Zeitung oder eines mehrbändigen Werkes in Kitodo.Production angelegt werden, werden zusätzlich die Identifier der Gesamtheit in den Vorgängen gespeichert.  

Bei abgeschlossenen Zeitschriftentiteln bestehen keine Probleme. Wenn jedoch Bände mit sowohl 9-stelliger als auch mit 10-stelligen PPN angelegt werden, wird jeweils eine Überordnung mit der 9-stelligen PPN als auch eine Überordnung mit der 10-stelligen PPN erzeugt. Dies wird in der Regel nicht den Anforderungen.

### Bearbeitungshinweis

#### Vorgänge ohne bestehenden Bänden

Wenn für einen Titel keine Bände in Kitodo.Production bearbeitet wurden, kann in allen Feldern die 10-stellige PPN eingetragen werden. 
Wenn es möglich ist, sollten die Bände eines Titels entweder vor oder nach der K10plus-Einführung angelegt werden. So kann jeweils die 9-stellige oder die 10-stellige PPN als Identifier der Gesamtheit genutzt werden. 


#### Vorgänge mit bestehenden Bänden

Existiert schon eine Überordnung mit der 9-stelligen PPN muss dies beim [Anlegen der Vorgänge](https://github.com/kitodo/kitodo-production/wiki/Neuen-Vorgang-anlegen) berücksichtigt werden. Beim Anlegen der Bände muss in diesen Fällen vor dem Abspeichern die 10-stellige PPN der Überordnung durch die 9-stellige PPN der Überordnung ersetzt werden. 
