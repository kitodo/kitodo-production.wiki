# Allgemeine Informationen

Es ist aufgefallen, dass abweichende interne Referenz-Informationen (Dateien, Strukturelemente, Metadaten) für die Erzeugung der Excel-Dateien in der Datenbank und im Suchindex gespeichert werden. Die Informationen im Suchindex sind derzeit korrekt und werden für die Erzeugung der Excel-Liste angewendet. 
Mit Einführung der Hibernate Search werden die Informationen aus der Datenbank ausgewertet. Dies wird zu fehlerhaften Ergebnissen in den Excel Listen führen. Vergleiche Diskussion: 
* [Keine Synchronsierung zwischen Datenbank und Suchindex #6543](https://github.com/kitodo/kitodo-production/discussions/6543). 

Im folgenden wird die Anwendung der Lösung beschrieben. 

# Anwendung
:exclamation: Die Korrektur wird in einem Thread im Taskmanager ausgeführt und folgende Threads (Export, Skripte, ...) werden blockiert. Insbesondere bei der Korrektur umfangreicher Projekte über mehrere Stunden/Tage kann dies Probleme verursachen. Die Korrektur sollte gut vorbereitet werden. 



1 In dem Bereich System/Migrieren wird die Schaltfläche "Aktualisieren der internen Meta Informationen" ausgewählt. 
![AktualisierungReferenzen01](https://github.com/user-attachments/assets/697c0174-02bf-4302-a592-8d952b34d150)

2 Es wird eine Liste der vorhandenen Projekte angezeigt, in der ein oder mehrere Projekte ausgewählt werden können. 
![AktualisierungReferenzen02](https://github.com/user-attachments/assets/def6c734-69cd-456e-a142-b84ab2870a81)

3 Start oder Abbruch der Korrektur
* `OK`: die Korrektur der ausgewählten Projekten wird begonnen
* `Abbrechen`: Anzeige des Reiters "Migrieren"
![AktualisierungReferenzen03](https://github.com/user-attachments/assets/1961d45b-2644-430a-bd1b-4e4dcbc13af7)
