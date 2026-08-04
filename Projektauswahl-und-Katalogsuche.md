## Auswahl des Projekts

ℹ️ **Änderungen zu Kitodo.Production 2.x**: Um einen neuen Vorgang anzulegen, muss das entsprechende Projekt ausgewählt werden. Danach wird durch Anklicken des Symbols <img src="https://user-images.githubusercontent.com/66619864/169486715-b7ea4a68-26eb-470e-b4b5-c24bc2192c33.png" width="20" height="20" /> ein Vorgang angelegt. Produktionsvorlagen werden in Kitodo.Production 3.x nur indirekt beim Anlegen von Vorgängen verwendet.

Ein Vorgang kann über den Desktop angelegt werden, wenn das entsprechende Projekt angezeigt wird.

![image](https://user-images.githubusercontent.com/66619864/169486888-b497d6ae-ff42-480e-903e-788a24e59b6c.png)

Wird das Projekt nicht auf dem Desktop angezeigt, kann die vollständige Projektliste aufgerufen werden - entweder über das Dashboard, oder über Schaltfläche "Alle Projekte". 

![image](https://user-images.githubusercontent.com/66619864/169487025-6a2a8694-82d2-476f-b61c-80dccc5556ba.png)

Der Vorgang kann über die Projektliste angelegt werden, wenn das Symbol <img src="https://user-images.githubusercontent.com/66619864/169486715-b7ea4a68-26eb-470e-b4b5-c24bc2192c33.png" width="20" height="20" /> des entsprechenden Projekts dort ausgewählt wird.

![image](https://user-images.githubusercontent.com/66619864/169487295-888be941-5620-4a6c-9148-2217db58d2f8.png)

## Import-Konfigurationen

In Kitodo.Production können nun sogenannte "Import-Konfigurationen" als eigentständige Objekte direkt über die UI des Systems erzeugt werden. Diese entsprechen den Katalog- bzw. OPAC-Konfigurationen, die in früheren Versionen über die Datei `kitodo_opac.xml` definiert wurden. 

![Bildschirmfoto 2022-06-24 um 13 57 15](https://user-images.githubusercontent.com/19183925/175529595-221ec5ec-ec69-465f-9b38-6f2c56f6d587.png)

Für jede Import-Konfiguration kann einer der folgenden drei Konfigurationstypen ausgewählt werden:
- `Katalogsuche`: dies entspricht den bisherigen Katalogimporten, bei denen öffentlich zugängliche Suchschnittstellen zur Abfrage von Metadaten angesprochen werden; entspricht `<catalog>`-Einträgen in der `kitodo_opac.xml` _ohne_ `<fileUpload>true</fileUpload>`.
- `Dateiupload`: hierbei handelt es sich um Katalogkonfigurationen, bei denen Metadaten nicht durch das Abfragen von Suchschnittstellen, sondern über vom lokalen Rechner hochgeladene XML-Dateien importiert werden. Dies entspricht `<catalogue>`-Einträgen in der `kitodo_opac.xml` _mit_ `<fileUpload>true</fileUpload>`
- `Vorlagenvorgang`: Import-Konfigurationen von diesem Typ erlauben es dem Benutzer, einen bestehenden Vorgang als Vorlage zur Übernahme von Metadaten für das Anlegen neuer Vorgänge festzulegen

### XML-Validierung

Ab Kitodo.Production 4.0 werden die XML-Daten, die bei einer Katalogabfrage von der entsprechenden Suchschnittstelle zurückgeliefert werden, gegen ihre entsprechenden Schema-Definitionen validiert. Tritt bei der Validierung ein Fehler auf, wird der Metadatenimport abgebrochen und eine entsprechende Fehlermeldung angezeigt. 

Da Kitodo-Nutzende im Normalfall keine Kontrolle über die Beschaffenheit der importierten XML-Daten haben, besteht in der Regel keine Möglichkeit, die Ursache für potentielle Validierungsfehler im abgefragten Katalog oder einer anderen externen Quelle selbst zu beheben. Um eine Verwendung der Daten in einem solchen Fall trotzdem zu ermöglichen, besteht für solche Fälle die Option, die XML-Validierung in der dazugehörigen Importkonfiguration zu deaktivieren. Dies wird über einen Schalter in der Bearbeitungsmaske von Importkonfigurationen kontrolliert:

<img width="1499" height="auto" alt="Bildschirmfoto 2026-06-16 um 10 34 12" src="https://github.com/user-attachments/assets/ddbfd976-d457-4366-9085-8cd12eada6d6" />

### Suchfelder

Import-Konfigurationen vom Typ `Katalogsuche` benötigen Suchfelder, die bei der Anfrage an die Suchschnittstelle verwendet werden. Diese können über die Liste "Suchfelder" hinzugefügt werden.

<img width="1435" alt="Bildschirmfoto 2022-06-24 um 15 36 45" src="https://user-images.githubusercontent.com/19183925/175547280-e39b3fca-8936-41a6-9893-f13310f44d38.png">

Mindestens eines dieser Suchfelder muss als `ID`-Feld festgelegt werden, damit Kitodo beim Metadaten-Import einzelne Datensätze über Anfragen an die Suchschnittstelle eindeutig referenzieren kann.

Über die Konfiguration eines `Default-Suchfeld` kann außerdem festgelegt werden, welches Suchfeld beim Anlegen eines neuen Vorgangs über die Importmaske vorausgewählt sein soll.

Die restlichen Eingabefelder in der Bearbeitungsmaske von Import-Konfigurationen entsprechen den XML-Kindelementen, mit denen Katalog-Konfigurationen früher in der Datei `kitodo_opac.xml` konfiguriert wurden (Suchschnittstellenart, Metadatenformat, Default-Importtiefe etc.)

### Abbildungsdateien

Alle Import-Konfigurationen vom Typ `Katalogsuche` oder `Dateiupload` benötigen Regeln, um die importierten Metadaten aus dem Original-Format in das interne Kitodo-Metadatenformat umzuwandeln. Diese Regeln werden in XSL-Transformationsdateien definiert und anschließend in der UI als Objekt vom Typ "Abbildungsdatei" angelegt. Für jede "Abbildungsdatei" wird neben dem Namen und einer optionen Beschreibung ein Ein- und ein Ausgabe-Metadatenformat gewählt.

<img width="1431" alt="Bildschirmfoto 2022-06-24 um 15 17 09" src="https://user-images.githubusercontent.com/19183925/175543940-7b889e29-7e81-4c44-b8c5-2bcf71dac775.png">

Diese Abbildungsdateien werden anschließend den `Katalogsuche`- und `Dateiupload`-Import-Konfigurationen zugeordnet. Dies entspricht den bisherigen `<mappingFiles>`-Elementen der Datei `kitodo_opac.xml`.

Über das explizite Festlegen von Ein- und Ausgabemetadatenformate kann gewährleistet werden, dass beim Anlegen einer Import-Konfiguration Metadaten in das interne Metadatenformat von Kitodo gewandelt werden und dass bei der Anwendung von mehreren Abbildungen bzw. Transformationen hintereinander das Ausgabe-Metadatenformat einer Abbildungsdatei mit dem Eingabemetadatenformat der folgenden Abbildungsdatei übereinstimmt.

<img width="1434" alt="Bildschirmfoto 2022-06-24 um 15 28 38" src="https://user-images.githubusercontent.com/19183925/175545879-07cbe05c-2a57-44ca-981d-2627b755baa2.png">

Alle Import-Konfigurationen stehen dem Benutzer über die Schaltfläche "Datenübernahme" in der Importmaske zur Verfügung, gruppiert nach den oben beschriebenen Konfigurationstypen `Katalogsuche`, `Dateiupload` und `Vorlagenvorgang`. 

Darüberhinaus kann jedem Projekt eine eigene **Default-Import-Konfiguration** zugeordnet werden, die kontrolliert, welcher Popup-Dialog beim Anlegen eines neuen Vorgangs für das Projekt standardmäßig eingeblendet wird.

### Import von Katalogkonfigurationen bestehender `kitodo_opac.xml`-Dateien

Zur Umwandlung bestehender Katalogkonfigurationen aus der `kitodo_opac.xml` bietet Kitodo einen Konverter an. Dieser kann über den Button "Katalogkonfigurationen importieren" auf dem Tab "Importkonfigurationen" der Projekteseite aufgerufen werden

<img width="1428" alt="katalogkonfigurationen_konvertieren" src="https://user-images.githubusercontent.com/19183925/202459403-95583d25-7d0f-4baf-93a3-9c8c30d7078d.png">

Dieser Button öffnet ein Popup-Dialog, der alle in der `kitodo_opac.xml` gefundenen Katalogkonfigurationen auflistet.

![Bildschirmfoto 2022-11-17 um 14 32 50](https://user-images.githubusercontent.com/19183925/202459934-8bf961a9-8e5e-4d5c-89a0-126b2020e6e7.png)

Der Benutzer kann nun die Katalogkonfigurationen auswählen, die er in Importkonfigurationen umwandeln möchte. Nach einem Klick auf "Start" wird die Konvertierung teilautomatisch durchgeführt. Hierbei werden auch die in den einzelnen Katalogkonfigurationen hinterlegten XSL-Abbildungsdateien in Instanzen der neuen "Abbildungsdatei"-Klasse in Kitodo umgewandelt. Da diese explizite Ein- und Ausgabemetadatenformate enthalten, muss der Benutzer für jede noch nicht umgewandelte Abbildungsdatei angeben, welches Eingabemetadatenformat in welches Ausgabemetadatenformat umgewandelt wird:

![Bildschirmfoto 2022-11-17 um 14 37 58](https://user-images.githubusercontent.com/19183925/202461345-32a7a5c8-b8a9-40c7-a277-b5c0983b3d9a.png)

Über die Option "Vorstrukturierter Import" wird markiert, ob Abbildungsdateien auch die METS-Struktur eines Digitalisierungsvorgangs aus bereits existierenden Strukturen im importierten Datensatz erzeugen oder nur für die Abbildung der Metadaten in das Kitodo-Format verantwortlich sind.

## Katalogsuche und Import Metadaten

Das Fenster "Katalogsuche" mit den folgenden Inhalten wird geöffnet.  

1. Katalog = Auswahl des Katalogs, in dem ein Datensatz gesucht wird
   * Für jedes Projekt kann ein Default-Katalog bzw. eine Default-Import-Konfiguration konfiguriert werden (siehe oben)
2. Feld = Auswahl des Feldes, in dem Wert gesucht wird
   * Für jeden Katalog bzw. jede Import-Konfiguration kann ein Default-Suchfeld konfiguriert werden (siehe oben)
3. Wert = Suchkriterium, wie zum Beispiel ein Identifier
4. Importtiefe = Anzahl der Hierarchie-Ebenen, die importiert werden
   * Dies ist hauptsächlich für mehrbändige Werke relevant 
5. Zusätzlicher Import = Hinzufügen von Metadaten
   * Wenn diese Option aktiviert ist, dann werden die Metadaten des vorangegangenen Imports beibehalten und mit den Metadaten aus dem aktuellen Import ergänzt. Bestehende Metadaten werden dabei nicht überschrieben. (Die Importierung prüft aktuell nur, ob der Metadatenschlüssel vorhanden ist. Aus diesem Grund ist das Importieren von mehrfach vorkommenden Metadaten und/oder die Unterscheidung von verschachtelte Metadaten z.B. zu einer Person aktuell nicht implementiert.)

![image](https://user-images.githubusercontent.com/3832618/205084776-55e4c505-9230-4398-8924-cdb68bcc2bd4.png)

Das Anlegen der Vorgänge unterscheidet sich nach Dokumenttypen. Die Abläufe werden deshalb in gesonderten Abschnitten beschrieben. 

