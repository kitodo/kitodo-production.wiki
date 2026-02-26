> [!Note]
> Verfügbar ab Kitodo.Production [3.9.0](https://github.com/kitodo/kitodo-production/releases/tag/kitodo-production-3.9.0)

Kitodo.Production kann sowohl Originaldateien als auch Derviate automatisiert auf bestimmte Merkmale hin überprüfen. Dies kann entweder als Teil einer Aufgabe des Typs "Bilder validieren" geschehen, oder nach dem Upload einer Datei im Metadateneditor. Um festzulegen, welche Dateien auf welche Merkmale geprüft werden sollen, müssen zunächst Validierungskonfigurationen angelegt und einem oder mehreren Ordnern zugewiesen werden. Mit einem Klick auf "Bilder validieren" werden alle Dateien aller Unterordner eines Vorgangs validiert. Im Anschluss erscheint ein Dialog über den Erfolg oder Misserfolg der Validierung. 

## LZA Validierungskonfigurationen anlegen

Eine Validierungskonfiguration entscheidet darüber, welche Prüfkriterien auf eine Datei angewendet werden. Sie können eine Konfiguration im Bereich `Projekte` mit einem Klick auf `Neu` und `Neue LZA Validierungskonfiguration` hinzufügen. 

![Screenshot From 2025-04-25 11-49-09](https://github.com/user-attachments/assets/a7870766-6743-4f9c-8f11-ca9d9fd4628c)

![Screenshot From 2025-04-25 11-53-35](https://github.com/user-attachments/assets/297d9e01-d609-4bc8-b4f5-5d6b2bfd5427)

Ein eingeloggter Nutzer kann die Validierungskonfigurationen nur einsehen und bearbeiten, wenn er die passenden Berechtigungen besitzt:

- `Alle LZA Validierungskonfigurationen anzeigen` - ob die Liste der Konfigurationen einsehbar ist
- `LZA Validierungskonfiguration anzeigen` - ob die Details einer Konfiguration einsehbar sind
- `LZA Validierungskonfiguration bearbeiten` - ob die Konfiguration geändert werden darf
- `LZA Validierungskonfiguration hinzufügen` - ob neue Konfigurationen hinzugefügt werden dürfen
- `LZA Validierungskonfiguration löschen` - ob eine Konfiguration entfernt werden darf

Eine Validierungskonfiguration besteht aus den folgenden Informationen:

- `Titel` - eine allgemeine Beschreibung der Konfiguration
- `Dateityp` - der Dateityp bzw. das Dateiformat der Dateien, die geprüft werden sollen
- Ob das Abschließen einer Aufgabe verhindert werden soll, falls bei der Validierung ein Fehler auftritt
- Ob das Hochladen einer neuen Datei verhindert werden soll, falls bei der Validierung ein Fehler auftritt
- eine Liste von Prüfkriterien

![Screenshot From 2025-04-25 11-55-05](https://github.com/user-attachments/assets/85f3dca2-b6f2-49bd-9e84-0f509de643b3)

Die Liste der Prüfkriterien entscheidet, welche Dateimerkmale einen schwerwiegenden Fehler implizieren und welche Merkmale eine optionale Warnung auslösen sollen. Die genauen Prüfkriterien hängen vom Dateiformat ab. Je nach Format können verschiedene Kriterien geprüft werden. Aktuell werden die folgenden Dateitypen unterstützt:

- `TIFF` - mithilfe von JHove
- `JPEG` - mithilfe von JHove
- `JPEG 2000` - mithilfe von JHove
- `GIF` - mithilfe von JHove
- `PDF` - mithilfe von JHove

### Prüfkriterien für die Validierung mit JHove

Die Software [JHove](https://jhove.openpreservation.org/) ist in der Lage, verschiedene Dateitypen zu validieren und Dateimerkmale zu extrahieren. Die von JHove extrahierten Dateimerkmale können dann durch Hinzufügen passender Prüfkriterien kontrolliert werden.

Für alle von JHove unterstützten Dateiformate stehen die folgenden Eigenschaften zur Verfügung:

- `wellFormed` - ob eine Datei den syntaktischen Anforderungen an das Dateiformat entspricht (mögliche Werte sind `true`, `false` oder `undetermined`)
- `valid` - ob eine Datei syntaktisch korrekt ist und zusätzliche semantische Anforderungen des Dateiformats erfüllt (mögliche Werte sind `true`, `false` oder `undetermined`)

Des Weiteren können Dateityp-spezifische Merkmale geprüft werden. Dafür müssen Sie zunächst identifizieren, wie die Merkmale von JHove genannt werden. Installieren Sie JHove auf Ihrem PC, starten Sie die Anwendung `jhove-gui`, wählen Sie den passenden Dateityp im Menü aus (siehe `Configuration` - `Select Module`) und öffnen Sie dann eine Mediendatei. Es erscheinen die extrahierten Dateimerkmale vergleichbar zu folgendem Beispiel:

![jhove](https://github.com/user-attachments/assets/2b9cb5d2-40df-4cb8-9180-ab8237673bad)

Aufgrund der Komplexität der extrahierten Dateimerkmale und deren hierarchischer Struktur können leider nicht alle Merkmale in Kitodo.Production verwendet werden. Zur Vereinfachung werden die Merkmale allein anhand des tiefst liegenden Namens der Eigenschaft identifiziert. Das Merkmal `RepInfo.TIFFMetadata.IFDs.IFD.Entries.NisoImageMetadata.ColorSpace` wird also nur anhand des Namens `ColorSpace` in Kitodo.Production identifiziert. Sollte eine Datei mehrere Merkmale des gleichen Namens in verschiedenen Hierarchieebenen enthalten, so ist der Wert des Merkmals unbestimmt und kann je nach Verarbeitungsreihenfolge den einen oder anderen Wert annehmen.

Folgende Merkmale sind vermutlich häufig relevant:

- `Version` - die Version der Tiff-Spezifikation mit Werten `4`, `5`, `6`
- `ColorSpace` - der Farbraum des Tiff-Bildes mit Werten wie `RGB`, `CMYK`, `YCbCr`, `transparency mask`
- `ImageWidth` - die Breite des Bildes
- `ImageLength` - die Höhe des Bildes

Einige Bildmerkmale der [NISO-Spezifikation](https://www.niso.org/publications/ansiniso-z3987-2006-r2017-data-dictionary-technical-metadata-digital-still-images) sind im Datenformat "Rational" abgespeichert. Das heißt, eine rationale Zahl wird als Bruch mit Zähler und Nenner gespeichert, z.B. `30000` (Zähler) / `100` (Nenner). Um die Prüfung dieser Merkmale zu vereinfachen, werden die Werte auch als ganze Zahl und Gleitkommazahl zur Verfügung gestellt, falls diese berechenbar sind (Nenner != 0). Die passenden Bildmerkmale sind mit dem Suffix `_long` (ganze Zahl) und `_double` (Gleitkommazahl) versehen. Die Eigenschaft `XSamlingFrequency` wird also auch als `XSamlingFrequency_long` und `XSamlingFrequency_double` bereitgestellt.

Einige Bildmerkmale der [NISO-Spezifikation](https://www.niso.org/publications/ansiniso-z3987-2006-r2017-data-dictionary-technical-metadata-digital-still-images) sind als Liste bzw. Array abgespeichert. Vergleichswerte für Listen können im Schema `[Wert1, Wert2, Wert3]` angegeben werden. Für das Bildmerkmal `BitsPerSample` könnte z.B. `[16, 16, 16, 16]` angegeben werden, um zu prüfen, dass das Bild in 4-Channeln zu je 16bit kodiert ist.

### Hinzufügen eines Prüfkriteriums

Basierend auf den von JHove extrahierten Dateimerkmalen können verschiedenste Prüfkriterien definiert werden. 

![image](https://github.com/user-attachments/assets/53add285-47a2-49bb-adde-bf9c15802632)

Bestimmen Sie dazu die folgenden Angaben:

- `Eigenschaft` - der Name des Dateimerkmals, z.B. `valid`, `ColorSpace` (Groß- und Kleinschreibung wird ignoriert)
- `Vergleichsoperation` - die angewendete Prüfoperation, z.B.
  - `ist exakt` - prüft, ob das extrahierte Merkmal exakt dem angegebenen Wert entspricht
  - `eines von` - prüft, ob das extrahierte Merkmal einem der angegebenen Werten entspricht
  - `keines von` - prüft, dass das extrahierte Merkmal keines der angegebenen Werten entspricht
  - `nicht leer` - prüft, ob das extrahierte Merkmal irgendeinen nicht-leeren Wert hat
  - `größer als` - prüft, ob das extrahierte Merkmal eine Zahl und größer als die angebene Zahl ist (oder gleich, `>=`)
  - `kleiner als` - prüft, ob das extrahierte Merkmal eine Zahl und kleiner als die angebene Zahl ist (oder gleich, `<=`)
  - `im Interval von` - prüft, ob das extrahierte Merkmal eine Zahl ist und im Intervall der zwei angegebenen Zahlen liegt (inklusive der Grenzen)
  - `passt zu` - prüft, ob das extrahierte Merkmale zu dem angegebenen regulären Ausdruck passt (siehe [Dokumentation](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/util/regex/Pattern.html), ohne Berücksichtigung von Groß- und Kleinschreibung)
- `Vergleichswerte` - die Werte, die zur Prüfung herangezogen werden
- `Schweregrad` - der Schweregrad, falls das Prüfkriterium nicht erfüllt ist
  - `Fehler` - das Nichteinhalten des Prüfkriteriums zählt als Fehler und unterbricht je nach Einstellung das Abschließen einer Aufgabe oder das Hochladen einer Datei
  - `Warnung` - das Nichteinhalten des Prüfkriteriums hat keine weiteren Auswirkungen, aber wird dem Nutzer angezeigt

### Dateinamen prüfen

Zur Prüfung des Dateinamens wird zusätzlich zu den extrahierten Eigenschaften auch der Dateiname der Datei inklusive Dateiendung (z.B. `00000001.tif`) unter der Eigenschaft `filename` bereitgestellt. Mithilfe der Vergleichsoperation `passt zu` können Sie damit prüfen, dass der Dateiname einem bestimmten Muster folgt (ohne Berücksichtigung der Groß- und Kleinschreibung). 

Das Muster muss als regulärer Ausdruck angegeben werden (siehe [Dokumentation](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/util/regex/Pattern.html)). Typische Muster für Dateinamen könnten z.B. sein:

- `^\d{8}\.tif$` - 8-stellige Zahl mit Tif-Dateiendung (die Reihenfolge wird nicht geprüft)
- `^.*\.tif$` - eine beliebiger Dateiname mit Tif-Dateiendung
- `^image-\d+\.jpg$` - erlaubt die Dateien `image-1.jpg`, `image-2.jpg`, ... `image-101.jpg`, usw.

### Prüfung auf lückenlose, fortlaufende Dateinamen

Kitodo.Production ist in der Lage, für das Standard-Dateimuster "achtstellige Zahlen" (also `00000001.tif`, `00000002.tif`, usw.), die Dateien im Quellordner (TIF-Dateien) auf eine lückenlose, fortlaufende Reihenfolge zu prüfen. Für alle anderen Muster ist dies derzeit nicht möglich.

Die Prüfung für fortlaufende, lückenlose Dateinamen ist aktuell gesondert zur LZA-Validierung umgesetzt und ist nicht mit den Einstellungen zur LZA-Validierung verknüpft. Etwaige Validierungsprobleme werden auch nicht im Validierungsbericht angezeigt, sondern als einfache Fehlermeldungen. Es findet auch keine Prüfung beim Hochladen einer Datei im Metadateneditor statt.

Um die Prüfung zu aktivieren, muss für eine Aufgabe die Eigenschaft `Image Write` und `Validate on Exit` im Workflow aktiv, und in der Kitodo-Konfiguration `kitodo_config.properties` das Muster für achtstellige fortlaufende Zahlen `\\d{8}` im Parameter `image.prefix` festgelegt sein. Beim Abschließen der Aufgabe durch Klick auf `Bearbeitung dieser Aufgabe abschließen` werden die Dateien im Quellordner (TIF-Dateien) auf eine fortlaufende, lückenlose Reihenfolge geprüft. Falls Probleme auftreten, erscheint eine Fehlermeldung, und die Aufgabe wird nicht abgeschlossen.

## LZA Validierungskonfigurationen zuordnen

Eine Validierungskonfiguration kann einem oder mehreren Ordnern eines Projekts zugeordnet werden. Sie können die Zuordnung auf der Seite `Projekt bearbeiten` im Tab `METS Parameter` im Dialog `Unterordner bearbeiten` vornehmen.

![image](https://github.com/user-attachments/assets/e321d05f-6a39-47ba-ad2a-c8f6033e0a4e)

Folgende Optionen stehen zur Verfügung:

- `Inhalt validieren` - ob die Validierung grundsätzlich stattfindet
- `LZA Validierungskonfiguration` - die Konfiguration, die angewendet werden soll

Es werden nur Validierungskonfigurationen aufgelistet, die dem Dateityp des Unterordners entsprechen. Ist die Option `Inhalt validieren` aktiv, aber keine Konfiguration ausgewählt, findet keine inhaltsbezogene Validierung statt. Aus historischen Gründen steuert diese Option jedoch auch, ob eine Prüfung der Dateinamen stattfindet, falls in der Kitodo-Konfiguration (`image.prefix`) das Muster für 8-stellige fortlaufende Zahlen (`\\d{8}`) festgelegt ist. 

## Validieren der Bilder in einer Aufgabe

Die Bilder eines Vorgangs können in einer Aufgabe validiert werden, wenn für die Aufgabe im Workflow die Eigenschaft `Validate Images` hinterlegt ist.

![Screenshot From 2025-04-25 11-57-51](https://github.com/user-attachments/assets/010cbb2a-e6ea-4cfb-bebc-cd309d5c6d5c)

Beim Bearbeiten der Aufgabe erscheint dann die Option `Bilder validieren`.

![image](https://github.com/user-attachments/assets/660eabc9-8ece-491b-96aa-9cc9170cedc7)

Nach der Validierung aller Dateien aller Unterordner erscheint ein Bericht mit dem Ergebnis der Validierung.

![image](https://github.com/user-attachments/assets/73317300-7743-4030-91a7-acf7a4445712)

Es werden nur Fehler oder Warnungen aufgelistet. Dateien, die alle Prüfkriterien erfüllen, werden nicht angezeigt. Um die Anzeige nicht zu überfordern, werden außerdem standardmäßig maximal 5 Dateien pro Ordner und 3 Ordner mit Fehlern oder Warnungen aufgelistet. Diese Einschränkung kann in der Konfigurationsdatei `kitodo_config.properties` je nach Belieben abgeändert werden:

- `LongTermPreservationValidation.maxReportedFilesPerFolder=5` - die maximale Anzahl an angezeigten Dateien pro Ordner
- `LongTermPreservationValidation.maxReportedFolders=3` - die maximale Anzahl an angezeigten Ordnern mit mindestens einer Datei mit Warnungen oder Fehlern

Ist für eine Aufgabe die Eigenschaft `Validate on Exit` im Workflow aktiv, findet die Validierung auch beim Abschließen der Aufgabe statt, wenn in der Validierungskonfiguration zusätzlich die passende Option `Abschließen verhindern` ausgewählt ist. Beim fehlerhaften Abschließen einer Aufgabe wird jedoch kein Bericht angezeigt. Es erscheint lediglich die Fehlermeldung zum zuerst gefundenen Problem.

## Validieren der Bilder nach dem Upload

Ist für den Unterordner, der die Originaldateien enthält, die Option `Inhalt validieren` und eine Validierungskonfiguration hinterlegt, findet beim Upload neuer Dateien im Metadateneditor eine Validierung statt. 

![image](https://github.com/user-attachments/assets/0c461886-37a8-433a-b37d-4f6194016df0)

Nachdem die Medien hochgeladen wurden, erscheint das Ergebnis der Validierung in einem Dialog, sollten Fehler oder Warnungen aufgetreten sein. Sind alle hochgeladenen Dateien valide, erscheint kein Dialog.

![image](https://github.com/user-attachments/assets/b2c398c5-bf1f-4e9f-9507-59224bb087b3)

Ist in der Validierungskonfiguration hinterlegt, dass das Hochladen einer Datei abgebrochen werden soll, falls ein Validierungsfehler auftritt, wird die fehlerhafte Datei automatisch gelöscht und nicht zum Vorgang bzw. zum Metadateneditor hinzugefügt.