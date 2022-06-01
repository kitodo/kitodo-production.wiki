## Allgemeines

Um Vorgänge für Ausgaben für eine Zeitung anzulegen, muss zuerst ein Vorgang für die Zeitung angelegt werden.

## Überordnung

Das Anlegen des Vorgangs einer Überordnung gleicht dem [Anlegen eines Vorgangs einer Monografie](https://github.com/kitodo/kitodo-production/wiki/Monografien). Es können Metadaten hinzugefügt werden und es muss der Vorgangstitel gebildet werden.

![image](https://user-images.githubusercontent.com/66619864/169500438-08c7deaa-7312-4d65-a891-4f84cd39bac9.png)

Unter dem Reiter "Vorgangsmetadaten" werden die importierten Metadaten angezeigt und können bei Bedarf korrigiert oder ergänzt werden. Zum Beispiel kann die Kollektion hinzugefügt werden. Unter dem Reiter "Vorgangsdaten" wird das Symbol angeklickt, um die Werte für die Felder "Vorgangstitel", "Tif-Header Documentname" und "Tif-Header Image-Beschreibung" zu generieren. 

## Ausgaben

### Auswahl Zeitung

Die Vorgänge für die Ausgaben werden in der Vorgangsliste durch Anklicken des Symbols "Vorgänge mit dem Kalender anlegen" ![IconKalender](https://user-images.githubusercontent.com/66619864/170942348-5dfbe517-e160-4449-8d5e-82a2852e0e9f.jpg) bei dem Vorgang der jeweiligen Zeitung angelegt.

![image](https://user-images.githubusercontent.com/66619864/169500735-58470047-c2b4-48c7-94ec-ba639bb60337.png)

Danach wird der Kalender zum Anlegen der Ausgaben angezeigt. 

![image](https://user-images.githubusercontent.com/66619864/169500806-3592cd05-0ee6-4147-a172-084c8cf1bb9f.png)

### Anlegen einer Ausgabe am Tag

Im folgenden wird gezeigt, wie der Block für die Ausgaben einer Zeitung bestimmt werden.

ℹ️ Das Anlegen der Vorgänge ist damit nicht beendet! Es müssen immer Metadaten eingetragen werden.

![AnlegenZeitungMehrereAusgaben](https://user-images.githubusercontent.com/66619864/169501737-3ed9aa70-5dce-441c-8383-1b97d72f8391.gif)

### Löschen der Ausgabenblöcke

Im folgenden wird gezeigt, wie die Blöcke für die Ausgaben einer Zeitung gelöscht werden.

![AnlegenZeitungBlockLöschen](https://user-images.githubusercontent.com/66619864/169502083-ec260633-ef36-467f-9430-9866b139ff12.gif)

### Anpassung der Ausgaben

In der Regel weichen einzelne Ausgaben einer Zeitung von der grundlegenden Erscheinungsweise ab. Im Folgenden wird gezeigt, wie die Ausgaben eines Tages entfernt oder hinzugefügt werden. 

![AnlegenZeitungAnpassungAusgaben](https://user-images.githubusercontent.com/66619864/169502313-84a2755a-5fff-4c45-a2cc-dbcfbf03bd6b.gif)

### Erfassen der Metadaten der Ausgaben

Den Ausgaben müssen die individuellen Metadaten (siehe Beispiele - Metadaten unten) zugewiesen werden. Die Bearbeitung bei einer Ausgabe und mehreren Ausgaben unterscheidet sich. 

**Zuweisung der Metadaten bei einer Ausgabe**

Zuweisung der Metadaten bei einer Ausgabe über "Metadatum hinzufügen". 

![ZeitungMetadatenAusgabe01](https://user-images.githubusercontent.com/66619864/169502701-445578dc-87ce-4b6b-b2cd-62f66174ad4c.gif)

**Zuweisung gleicher Metadaten für mehrere Ausgaben**

Zuweisung gleicher Metadaten für mehreren Ausgaben über "Metadatum allen Ausgaben hinzufügen". 

![ZeitungMetadatenAusgabe02](https://user-images.githubusercontent.com/66619864/169502943-bb42e266-e777-4655-a789-9b90c196cbec.gif)

**Zuweisung unterschiedlicher Metadaten für mehrere Ausgaben**

Wird erstellt, wenn folgendes Problem behoben ist: https://github.com/kitodo/kitodo-production/issues/5106

**Verpflichtende Metadaten**

| Metadatum | Wert | Verpflichtungsgrad | Bemerkung |
| :-: | :-: | :-: | :-: |
| Dokumenttyp | Ausgabe | Pflicht - immer | Neu in 3.x |
| Besitzer der Vorlage<br />(Körperschaft) | individuell | Pflicht - immer | Neu in 3.x |
| Besitzer des Digitalisats<br />(Körperschaft) | individuell | Pflicht - immer | Neu in 3.x |
| Digitale Sammlung | individuell | Pflicht - immer | Pflichtfeld schon in 2.x |
| Schrifttyp | individuell | Pflicht - immer | Pflichtfeld schon in 2.x |
| Sprache | individuell | Pflicht - immer | Pflichtfeld schon in 2.x |
| Rechtehinweis/<br />Nutzungshinweis | individuell | Pflicht - immer | Pflichtfeld schon in 2.x |

