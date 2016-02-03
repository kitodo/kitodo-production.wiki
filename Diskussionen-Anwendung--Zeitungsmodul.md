# Erkenntnisaustausch rund um die Anwendung des Zeitungsmoduls

##Grundlegende Informationen 
In diesem Wiki sind folgende Informationen zum Zeitungsmodul vorhanden: 

_Anlegen von Vorgängen mit dem Zeitungsmodul auf Ausgabenebene_: 

https://github.com/goobi/goobi-production/wiki/Neuen-Vorgang-anlegen-I-Zeitungen 

_Zeutschel-Dokumentation des Zeitungsmoduls_: 

http://www.goobi.org/fileadmin/groups/goobi/pdf/TS-1090_TechnInfo_Zeitungsdigital.pdf

##Auswahl Granularität
Es muss entschieden werden, in welcher Granularität die Zeitungen in Goobi.Production bearbeitet werden sollen. 
###Ausgaben-Granularität

Vorteile: 
* Flexibles Hinzufügen und Löschen von Ausgaben ohne Auswirkung auf andere Ausgaben 
* Keine Strukturierung in den Vorgängen notwendig, um Ausgaben auszuzeichnen 

Nachteile: 
* Sehr großer Aufwand, um die Images aufzuteilen und nach Goobi zu verschieben 
* Es muss vor dem Anlegen der Vorgänge bekannt sein, welche Ausgaben tatsächlich vorhanden sind (ansonsten sind „leere“ Vorgänge  vorhanden oder die Vorgänge müssen gelöscht werden)

###Tages-, Wochen-, Monats-, Quartals-,  Jahres-Granularität
Theoretisch müssen die Ausgaben in den Vorgängen strukturiert werden, wenn man die einzelnen Ausgaben identifizieren will. Es muss unbedingt sichergestellt werden, dass diese Strukturelemente auch von der jeweiligen Präsentation (Kalenderansicht) erkannt und verarbeitet werden können. 

