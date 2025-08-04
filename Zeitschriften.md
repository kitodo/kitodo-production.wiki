## Allgemeines

ℹ️ **Änderung zu Kitodo.Production 2.x**: In Kitodo.Production werden auch für die Überordnungen Vorgänge angelegt.

Um einen neuen Vorgang für einen Zeitschriftenband anzulegen, muss zuerst ein Vorgang für die Zeitschrift angelegt werden. 

Der Vorgang für einen Band kann mit oder ohne Vorlage erstellt werden, zumindest wenn es schon einen Vorgang gibt, der als Vorlage genutzt werden kann. Ob ein Vorgang für einen Band mit oder ohne Vorlage angelegt wird, hängt hauptsächlich davon ab, wie ähnlich die Werte sind: 

* Band mit Vorlage: Diese Option wird gewählt, wenn viele ähnliche Werte vorhanden sind, wie zum Beispiel: "Digitale Kollektionen", "Rechtehinweis / Nutzungshinweis", "Schrifttyp", "Fußleiste", "Sprache",  ...
* Band ohne Vorlage: Diese Option wird gewählt, wenn noch kein Vorgang der Zeitschrift vorhanden ist oder wenn viele unterschiedliche Werte vorhanden sind, wie zum Beispiel "Signatur", "Erscheinungsjahr", "PPN (Digitalisat)", "Schrifttyp", "Digitale Kollektionen", "Sprache",  ...

## Überordnung

Das Anlegen des Vorgangs einer Überordnung gleicht dem [Anlegen eines Vorgangs einer Monografie](https://github.com/kitodo/kitodo-production/wiki/Monografien). Es können Metadaten hinzugefügt oder geändert werden.

![image](https://user-images.githubusercontent.com/66619864/169494459-6292c67a-6299-4558-b1bd-d816dd4e73f9.png)

## Band - ohne Vorlage

Der Vorgang für einen Zeitschriftenband wird in der Vorgangsliste durch das Symbol "Plus" ![plus](https://user-images.githubusercontent.com/66619864/170940508-ee46ba76-dc81-42a3-921a-07ff695a46be.png) des Vorgangs der jeweiligen Zeitschrift angelegt.

![image](https://user-images.githubusercontent.com/66619864/169494701-b69cf3c0-93f6-4e4a-9c3f-1e84f706cabf.png)

Das Fenster "Katalogsuche" wird angezeigt, aber nicht benötigt. Es wird mit "Abbrechen" geschlossen. 

![image](https://user-images.githubusercontent.com/66619864/169494810-86305b6d-ede6-48bf-b24d-29f757706ba9.png)

Es wird die Seite des Reiters "Vorgangsdaten" angezeigt, welche zunächst nicht benötigt wird, sondern es wird die Seite des Reiters "Titelsatzverknüpfung" aufgerufen. Dort wird wie bei den Bänden mehrbändiger Werke die Position des angelegten Zeitschriften-Bandes bestimmt, in dem der Auswahlpunkt zwischen vorhandenen Bänden ausgewählt wird.

Die Metadaten "Band-/Heft-Nummer (oder Jahr)" und "BandNr-Sortierung" und deren Werte ermöglichen die Bestimmung der korrekten Position. Die angezeigten Werte können im Regelsatz definiert werden. 

![image](https://user-images.githubusercontent.com/66619864/169494919-7c219992-8001-47cf-8d5d-3bd83db58d3b.png)

Unter dem Reiter "Vorgangsdaten" werden die Metadatenfelder angezeigt, die manuell ausgefüllt werden müssen, wie zum Beispiel:

* PPN (Digitalisat)
* PPN (Digitalisat) Überordnung
* Band-/Heft-Nummer (oder Jahr)
* BandNr-Sortierung
* Sprache
* Erscheinungsjahr
* Erscheinungsjahr (Sortierung)
* Rechteinformation
* Rechtehinweis / Nutzungshinweis
* TSL/ATS
* Signatur (Vorlage)
* Schrifttyp
* Fußleiste
* ...

![image](https://user-images.githubusercontent.com/66619864/169495089-93759831-27c5-4980-b53c-9da3c98f5cdb.png)

Mit dem Symbol "Zahnrad" <img src="https://user-images.githubusercontent.com/66619864/169490363-f09f5aec-eb5f-473f-9072-c61707275312.png" width="25" height="25" /> werden die Werte für die Felder "Vorgangstitel", "Tif-Header Documentname" und "Tif-Header Image-Beschreibung" generiert. 

![image](https://user-images.githubusercontent.com/66619864/169495241-7e01e59f-d778-461e-acab-6c19eb3693e2.png)

Danach kann das Anlegen des Vorgangs mit "Speichern" abgeschlossen werden.

![image](https://user-images.githubusercontent.com/66619864/169495343-e7218711-a6c1-469a-91fe-b4d1ec54404c.png)

## Band - mit Vorlage

Es ist auch möglich, auf die Erfassung der Metadaten des Bandes zu verzichten, indem ein bestehender Vorgang als Vorlage genutzt wird. Dessen Metadaten werden kopiert und müssen gegebenenfalls angepasst werden. 

Zuerst werden die Vorgangseigenschaften eines Bandes geöffnet, der als Vorlage genutzt werden soll. 

![image](https://user-images.githubusercontent.com/66619864/169495470-62023692-c0b7-4d44-94ac-75426355dec1.png)

Unter "Vorgangsdetails" wird der Schieber "Vorgangsvorlage" auf grün gestellt und die Änderungen gespeichert. 

![image](https://user-images.githubusercontent.com/66619864/169495535-a4ec14e2-1316-416d-81c5-c0d04833bdf3.png)

In der Vorgangsliste wird die Überordnung gesucht und über die Überordnung wird ein neuer Vorgang angelegt. 

![image](https://user-images.githubusercontent.com/66619864/169495609-49b99934-db05-4fbc-9e8e-cb13aba71e9b.png)

Das Fenster "Katalogsuche" wird mit "Abbrechen" geschlossen.

![image](https://user-images.githubusercontent.com/66619864/169495669-406c5dae-67cc-4684-baf5-bef483ab07de.png)

Unter "Datenübernahme" wird "Vorgangsvorlage" ausgewählt. 

![image](https://user-images.githubusercontent.com/66619864/169495729-d1ff2e97-a514-4619-9c77-a70e28949b84.png)

Es wird ein Fenster angezeigt, in dem die Vorgangsvorlage ausgewählt wird und mit "Übernehmen" bestätigt wird.

![image](https://user-images.githubusercontent.com/66619864/169495786-489429cb-a6c3-413e-a7ac-fc9d082c07c8.png)
 
In dem Reiter "Titelsatzverknüpfung" wird die Position bestimmt, an der der neue Band eingefügt werden soll. Die Metadaten "Band-/Heft-Nummer (oder Jahr)" und "BandNr-Sortierung" und deren Werte ermöglichen die Bestimmung der korrekten Position. Die angezeigten Werte können im Regelsatz definiert werden. 

![image](https://user-images.githubusercontent.com/66619864/169495857-c658ff33-da3d-42b0-8510-139b4b906d94.png)

In den Vorgangsmetadaten werden die Werte angepasst. 

ℹ️ **Hinweis**: In den Vorgangsmetadaten müssen alle individuellen Werte, wie zum Beispiel "PPN (Digitalisat)", "Erscheinungsjahr", "BandNr-Sortierung", "Signatur" ... angepasst werden

ℹ️ **Tipp**: Andere Werte "Digitale Kollektionen", "Rechtehinweis / Nutzungshinweis", "Schrifttyp", ... können übernommen werden.

![image](https://user-images.githubusercontent.com/66619864/169496196-ccde43ae-9155-4888-a027-b36eadc0147d.png)

![image](https://user-images.githubusercontent.com/66619864/169496236-72060655-36e5-4c63-ab67-b34cd07f7b78.png)

Unter "Vorgangsdaten" wird der _Vorgangstitel_ generiert und das Anlegen des Vorgangs abgeschlossen.

![image](https://user-images.githubusercontent.com/66619864/169496334-cc31c14c-2508-4337-b9e8-8cea6da92cda.png)

In der Vorgangsliste wird der Vorgang des neuen Bandes angezeigt und ist mit der Überordnung verknüpft.

![image](https://user-images.githubusercontent.com/66619864/169496398-73f9e154-062b-444c-a9c8-00a1615bb816.png)

In den Vorgangseigenschaften des "Vorlagen-Vorgangs" sollte nach dem Anlegen aller Bände die "Vorgangsvorlage" wieder deaktiviert werden. Ansonsten wird die Liste der auswählbaren Vorlagen unübersichtlich. 

![image](https://user-images.githubusercontent.com/66619864/169496488-33f57293-e713-464e-86a0-7dd81e5aa2c2.png)
