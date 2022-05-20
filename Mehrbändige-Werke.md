## Allgemeines

ℹ️ **Änderung zu Kitodo.Production 2.x**: In Kitodo.Production werden auch für die Überordnungen Vorgänge angelegt.

Beim Metadatenimport mehrbändiger Werke muss berücksichtigt werden, ob die Überordnung schon in Kitodo.Production vorhanden ist oder nicht. Davon ist abhängig, welcher Wert in Importtiefe eingetragen wird. 

1. Die Überordnung ist nicht in Kitodo.Production vorhanden und soll mit dem Band importiert und verknüpft werden → Importtiefe = 2
2. Die Überordnung soll nicht mit dem Band importiert und verknüpft werden → Importtiefe = 1
  * Diese Option wird angewendet, wenn neue Vorgänge angelegt werden, diese aber mit Überordnungen mit einer SWN verknüpft werden müssen. 
3. Die Überordnung ist in Kitodo.Production vorhanden und soll mit dem Band verknüpft werden → Importtiefe = 1

## Überordnungen

Es wird empfohlen, zuerst den Vorgang der Überordnung anzulegen, um die Kollektionen oder andere Metadaten zu ergänzen oder zu bearbeiten.

Das Anlegen des Vorgangs einer Überordnung gleicht dem [Anlegen eines Vorgangs einer Monografie](https://github.com/kitodo/kitodo-production/wiki/Monografien). Es können Metadaten hinzugefügt oder geändert werden.

![image](https://user-images.githubusercontent.com/66619864/169492849-4f7fa7b4-9e2b-43c0-a113-cd2b9a094166.png)

![image](https://user-images.githubusercontent.com/66619864/169492885-ee0abb0d-0e9c-4f5e-8793-47fece75c3b8.png)

## Band

Nachdem die Überordnung importiert wurde, kann der Vorgang für einen zugehörigen Band angelegt werden.

Um die Vorgänge zu verknüpfen, kann bei der Katalogsuche in "Importtiefe" der Wert 1 oder 2 eingetragen werden. 

![image](https://user-images.githubusercontent.com/66619864/169493022-ac6e330f-2899-4c39-856e-890e07d30de6.png)

Nach dem Import wird der Reiter "Titelsatzverknüpfung" geöffnet und es muss die Position ausgewählt werden, an der der Band eingefügt wird. 

Zur Orientierung werden die Metadatenfelder "Band-/Heft-Nummer (oder Jahr)" und "BandNr-Sortierung" und deren Werte angezeigt. 

![image](https://user-images.githubusercontent.com/66619864/169493120-395ec2fd-2687-46eb-8f60-bf4924cd0119.png)

Unter dem Reiter "Vorgangsdaten" werden nur die Metadaten des gesuchten Bandes angezeigt, nicht die Metadaten der Überordnung. Je nach Konfiguration der Metadaten müssen bandspezifische Felder ausgefüllt werden, wie zum Beispiel: 

* BandNr-Sortierung
* Nummer (Benennung)

![image](https://user-images.githubusercontent.com/66619864/169493226-7e6394da-8f12-4e81-b440-8fe432527566.png)

Danach muss der Vorgangstitel aktualisiert werden, um den Wert aus "Nummer (Benennung)" in den Vorgangstitel einzutragen. Der Vorgang wird durch "Speichern" angelegt. 

![image](https://user-images.githubusercontent.com/66619864/169493309-8a9deea1-15c0-4255-95f8-cbc1c250ba39.png)
