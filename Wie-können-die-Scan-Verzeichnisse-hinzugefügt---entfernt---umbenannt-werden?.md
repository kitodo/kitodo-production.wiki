Das Hinzufügen / Entfernen / Umbenennen von Scan-Verzeichnissen kann in Goobi.Production nicht einfach umgesetzt werden. Der Grund ist die Auswirkung der Ordnerstruktur auf die Verlinkung in das Homeverzeichnis. Wenn die Ordnerstruktur geändert wird, muss auch das Shell-Skript für die Verlinkung geändert werden.

In der Installationsanleitung finden sich Informationen zu diesem Thema an zwei Stellen unter _WEB-INF/classes/goobi_config.properties anpassen_ [1]:

* Unter „Verzeichnisse für Scans konfigurieren“ sind die Konfigurationsparameter genannt  
* Unter „Shell-Skripte konfigurieren (Vorlagen in Github unter Goobi/scripts/)“ sind die Pfade zu den Shell-Skripten genannt. Vorlagen finden sich in GitHub [2].



[1] https://github.com/goobi/goobi-production/wiki/Installationsanleitung-f%C3%BCr-Goobi.Production-CE-1.10#3-web-infclassesgoobi_configproperties-anpassen

[2] https://github.com/goobi/goobi-production/tree/master/Goobi/scripts