# Einleitung
In Kitodo.Production werden [Projekte](https://github.com/kitodo/kitodo-production/wiki/Projekt) technisch durch mehrere Einstellungen definiert, die entsprechend der Menü-Reiter zur Konfiguration in den folgenden Abschnitten erläutert werden.
* _Details_
* _Technische Daten_
* _METS Parameter_
* _Produktionsvorlagen_
* _Importkonfiguration_

* [Details](#Details)
* [Technische Daten](#Technische Daten)
* [METS Parameter](#METS Parameter)
* [Produktionsvorlagen](#Produktionsvorlagen)
* [Importkonfiguration](#Importkonfiguration)


Es stehen generell drei Schaltflächen zur Verfügung, um die Bearbeitung eines Projekts zu steuern.  
* _Gesperrt/Entsperrt_
  * Das Projekt ist zunächst für die Bearbeitung gesperrt, um versehentliche Änderungen zu vermeiden. Die Felder und Schaltflächen der jeweiligen Menü-Reiter sind ausgegraut. 
  * Durch Klicken der Schaltfläche wird die Bearbeitung der Felder und Schaltflächen aktiviert.
* _Abbrechen_
  * Das Projekt wird geschlossen, ohne vorgenommene Änderungen zu speichern.
  * Nutzende werden zur Projektliste geleitet.
* _Speichern_
  * Das Projekt wird geschlossen und vorgenommene Änderungen werden gespeichert. 
  * Nutzende werden zur Projektliste geleitet.

![KitodoProject01](https://github.com/user-attachments/assets/f45b15b1-08be-457f-a429-d72f292a5a35)
Das Projekt ist gesperrt.

![KitodoProject02](https://github.com/user-attachments/assets/9172c35c-b36d-462e-ab7e-16399f7e9d32)
Das Projekt ist entsperrt. 


# Details
## Allgemeine Informationen
Die Felder des Bereichs “Details” beschreiben die grundlegenden Projekteinstellungen und Projekteigenschaften.

![KitodoProject03](https://github.com/user-attachments/assets/0825b4b3-d539-46a7-a028-8dd2acdc0e9b)

## Dokumentation
### Titel
In dieses Feld wird der Titel des Projekts eingetragen.

### Anzahl der Seiten
In dieses Feld wird die Anzahl der Seiten eingetragen, die im Projekt bearbeitet werden.

Bezüglich der Auswertung oder Verarbeitung dieser Angaben sind keine Informationen vorhanden.

### Anzahl der Bände
In dieses Feld wird die Anzahl der Bände eingetragen, die im Projekt bearbeitet werden.

Bezüglich der Auswertung oder Verarbeitung dieser Angaben sind keine Informationen vorhanden.

### Startdatum
In dieses Feld wird das Startdatum des Projekts eingetragen.

Bezüglich der Auswertung oder Verarbeitung dieser Angaben sind keine Informationen vorhanden.

### Enddatum
In dieses Feld wird das Enddatum des Projekts eingetragen.

Bezüglich der Auswertung oder Verarbeitung dieser Angaben sind keine Informationen vorhanden.

### Dateinamenlänge für Umbenennung von Medien
In dieses Feld wird die Dateinamenlänge für Umbenennung von Medien eingetragen.

Dies ist notwendig, wenn die Dateinamen der [Medien im Metadateneditor](https://github.com/kitodo/kitodo-production/wiki/Medien-eines-Vorgangs-im-Metadaten%E2%80%90Editor-umbenennen) von Kitodo.Production umbenannt werden.

### Projekt ist aktiv
Das Projekt wird durch die Schaltfläche aktiviert (grün) oder deaktiviert (rot).

Ist das Projekt deaktiviert, werden dessen Vorgänge in den Ergebnissen von [Suchen und Filtern](https://github.com/kitodo/kitodo-production/wiki/Suche-und-Filter) nicht angezeigt.

# Technische Daten
## Allgemeine Informationen
Die Felder des Bereichs “Technische Daten” beschreiben technische Eigenschaften des Projekts.

## Dokumentation
### DMS-Export-Ordner
In dieses Feld wird der Pfad des Export-Ordners eingetragen. 

In diesen Order werden Metadaten-Dateien, Derivate und andere Objekte gespeichert, die in den angeschlossenen Systemen (Post-Processing, Präsentation, …) benötigt werden. 

![KitodoProject04](https://github.com/user-attachments/assets/f0796a16-119a-49ed-8e4a-9e3703e89ebb)

# METS Parameter
## Allgemeine Informationen
Die Werte der im folgenden beschriebenen Felder werden während des Exports in Elemente des METS-Abschnitts `<mets:amdSec ID="AMD">` eingetragen. Dies wird für alle Vorgänge durchgeführt, die dem Projekt zugewiesen sind. 
Der Grund für diese Funktion ist, dass einige Elemente in dem METS-Abschnitt `<mets:amdSec ID="AMD">` im DFG-Viewer oder von der DDB standardisiert ausgewertet werden (vergleiche: [METS-Anwendungsprofil für digitalisierte Medien Version 2.3.1](https://dfg-viewer.de/fileadmin/groups/dfgviewer/METS-Anwendungsprofil_2.3.1.pdf)). 
Durch die Konfiguration im Projekt soll die Zuweisung der Werte erleichtert werden.

Alternativ kann der Inhalt des jeweiligen Feldes durch das Export-XSLT bearbeitet und für einzelne oder mehrere Vorgänge angepasst werden. 
Aus diesem Grund werden im Folgenden für die jeweiligen Felder auch die internen Elemente und deren Pfade benannt.

![KitodoProject05](https://github.com/user-attachments/assets/1f854d50-5d11-449d-966a-94cbf10afcd9)

## Dokumentation
### METS Rechteinhaber
In dieses Feld wird die offizielle Bezeichnung der Institution eingetragen, die die digitalen Objekte des Projekts verwaltet und veröffentlicht.

Der Inhalt des Feldes wird in das METS-Element `<dv:owner>` eingetragen.
Vergleiche: [METS-Anwendungsprofil für digitalisierte Medien Version 2.3.1](https://dfg-viewer.de/fileadmin/groups/dfgviewer/METS-Anwendungsprofil_2.3.1.pdf).

Interner Pfad: 
`mets:amdSec/mets:rightsMD/mets:mdWrap/mets:xmlData/kitodo:kitodo/kitodo:metadata[@name='owner']`

### METS Rechteinhaber Logo
In dieses Feld wird die URL des Speicherorts eingetragen, an dem das Logo der Institution bereitgestellt wird, die in dem Feld METS Rechteinhaber erfasst ist.

Der Inhalt des Feldes wird in das METS-Element `<dv:ownerLogo>` eingetragen.
Vergleiche[ METS-Anwendungsprofil für digitalisierte Medien Version 2.3.1](https://dfg-viewer.de/fileadmin/groups/dfgviewer/METS-Anwendungsprofil_2.3.1.pdf).

Interner Pfad: 
`mets:amdSec/mets:rightsMD/mets:mdWrap/mets:xmlData/kitodo:kitodo/kitodo:metadata[@name='ownerLogo']`

### METS Rechteinhaber URL
In dieses Feld wird die URL der Webseite der Institution eingetragen, die in dem Feld METS Rechteinhaber erfasst ist.

Der Inhalt des Feldes wird in das METS-Element `<dv:ownerSiteURL>` eingetragen. Vergleiche[ METS-Anwendungsprofil für digitalisierte Medien Version 2.3.1](https://dfg-viewer.de/fileadmin/groups/dfgviewer/METS-Anwendungsprofil_2.3.1.pdf).

Interner Pfad: 
`mets:amdSec/mets:rightsMD/mets:mdWrap/mets:xmlData/kitodo:kitodo/kitodo:metadata[@name='ownerSiteURL']`
 
### METS Rechteinhaber Kontakt
In dieses Feld wird eine gültige E-Mail-Adresse der Institution eingetragen, die in dem Feld METS Rechteinhaber erfasst ist.

Der Inhalt des Feldes wird in das METS-Element `<dv:ownerContact>` eingetragen. 
Vergleiche[ METS-Anwendungsprofil für digitalisierte Medien Version 2.3.1](https://dfg-viewer.de/fileadmin/groups/dfgviewer/METS-Anwendungsprofil_2.3.1.pdf).

Interner Pfad: 
`mets:amdSec/mets:rightsMD/mets:mdWrap/mets:xmlData/kitodo:kitodo/kitodo:metadata[@name='ownerSiteURL']`

### METS Digiprov Referenz
In dieses Feld wird die Adresse eingetragen, die zum bibliographischen Nachweis des digitalen Objekts führt. Dies ist zum Beispiel der Katalog der jeweiligen Institution oder ein Verbundkatalog.

Die Adresse wird aus zwei Elementen erstellt: 
* einem Prefix, wie zum Beispiel: `https://katalog.slub-dresden.de/ppn/`
* einer Variablen aus dem Regelsatz, wie zum Beispiel dem Identifikator, der das digitale Objekt in dem jeweiligen Katalog eindeutig bestimmt.
  * der Identifikator (zum Beispiel: `$(meta.CatalogIDDigital)`) wird für jeden Vorgang aus den Metadaten ermittelt und an das Präfix angefügt

Der Inhalt des Feldes wird in das METS-Element `<dv:reference>` eingetragen. 
Vergleiche[ METS-Anwendungsprofil für digitalisierte Medien Version 2.3.1](https://dfg-viewer.de/fileadmin/groups/dfgviewer/METS-Anwendungsprofil_2.3.1.pdf).

Interner Pfad: 
`mets:amdSec/mets:digiprovMD/mets:mdWrap/mets:xmlData/kitodo:kitodo/kitodo:metadata[@name='presentation']`

### METS Digiprov Präsentation
In dieses Feld wird die Adresse eingetragen, die zu dem digitalen Objekt führt. Dies ist zum Beispiel die lokale Präsentation der Institution.

Die Adresse wird aus zwei Elementen erstellt: 
* einem Prefix, wie zum Beispiel: `https://digital.slub-dresden.de/id`
* einer Variablen aus dem Regelsatz, wie zum Beispiel dem Identifikator, der das digitale Objekt in dem jeweiligen System eindeutig bestimmt.
  * der Identifikator (zum Beispiel: `$(meta.CatalogIDDigital)`) wird für jeden Vorgang aus den Metadaten ermittelt und an das Präfix angefügt

Der Inhalt des Elements wird in das METS-Element `<dv:presentation>` eingetragen. Vergleiche[ METS-Anwendungsprofil für digitalisierte Medien Version 2.3.1](https://dfg-viewer.de/fileadmin/groups/dfgviewer/METS-Anwendungsprofil_2.3.1.pdf).

Interner Pfad: 
`mets:amdSec/mets:digiprovMD/mets:mdWrap/mets:xmlData/kitodo:kitodo/kitodo:metadata[@name='reference']`

### METS Pointer Pfad
In dieses Feld wird die Regel eingetragen, mit dem der Speicherort der Metadaten-Datei der übergeordneten Vorgänge gebildet wird.
Dieser Speicherort wird während des Exports in den METS-Dateien der untergeordneten Vorgänge in das Attribut `xlink:href` des Elements `<mets:mptr LOCTYPE="URL">` in dem METS-Abschnitt `<mets:structMap TYPE="LOGICAL">` eingetragen. 

Der Speicherort wird aus mehreren Elementen erstellt: 
* einem Prefix, wie zum Beispiel: `https://digital.slub-dresden.de/id`
* einem Suffix, wie zum Beispiel: `_mets.xml`
* Variablen, wie zum Beispiel der Vorgangstitel des übergeordneten Vorgangs `(processtitle)`, der für jeden Vorgang ermittelt und an der vorgesehenen Stelle eingefügt wird.
* Beispiel:
  * `https://digital.slub-dresden.de/data/kitodo/(processtitle)/(processtitle)_mets.xml`

### METS ContentIDs (physische Struktur)
Zu diesem Element liegen keine Informationen vor.

### METS PURL (logische Struktur)
Zu diesem Element liegen keine Informationen vor.


# Unterordner und METS Dateigruppen
## Einleitung
Die Elemente in diesem Bereich werden benötigt, um unter anderem folgende Funktionen zu ermöglichen.

_Bearbeitung Kitodo.Production_
* Konfiguration der Speicherorte für die Vorschaubilder im Metadateneditor von Kitodo.Production
* Konfiguration der Vorschaubilder im Metadateneditor
* Konfiguration des Speicherorts für die originalen Medien, wie zum Beispiel TIFF-Dateien

_Export METS-Informationen_
* Konfiguration der Dateigruppen in dem METS-Abschnitt `<mets:fileSec>`

Die Konfiguration ist davon abhängig, ob 
* Derivate (JPG, …) für den Metadateneditor in Kitodo.Production erstellt werden
* Derivate (JPG, …) für das jeweilige Präsentationssystem in Kitodo.Production erstellt werden 

Je nach Vorgehen in den Einrichtungen treten Unterschiede auf: 
1. Erstellung der Derivate für den Metadateneditor
2. Erstellung der Derivate für die METS-Datei

Beispiele SLUB Dresden

In der SLUB Dresden werden Derivate in Kitodo.Production konfiguriert, allerdings extern erstellt. Dafür sind Aufgaben definiert, um die Anwendung der externen Skripte zu steuern. 

![KitodoProject06](https://github.com/user-attachments/assets/a0cb47f8-83b9-4eab-bcd9-3584e4e81a64)

![KitodoProject07](https://github.com/user-attachments/assets/2dcd6217-466c-4df4-90ea-d62e8e2cbd43)


## Dokumentation
### Unterordner und METS-Dateigruppen
_Ordner_

In dieses Feld wird die Ordner-Bezeichnung der jeweiligen Dateien eingetragen. 
Für die Derivate, deren Speicherorte in die METS-Datei eingetragen werden, kann zusätzlich die Suffix-Bezeichnung der Dateien in der jeweiligen METS-Dateigruppe eingetragen werden. 

Beispiele:
* Original-Dateien
  * `images/scans_tif`
* Derivate Metadateneditor
  * `images/derivatives/preview`
  * `images/derivatives/media_view`
* Derivate METS-Datei nach Export
  * `images/jpegs/*.tif.original.jpg`
  * `images/jpegs/*.tif.thumbnail.jpg`
  * `ocr/(processtitle)_alto/*.xml`

_Dateityp_

In diesem Feld wird der jeweils passende Dateityp ausgewählt. Die Liste wird aus den Einträgen der Konfigurationsdatei [`kitodo_fileFormats.xml`](https://github.com/kitodo/kitodo-production/blob/15d7936fda8c3b935566e2a55147609257a5ebe8/Kitodo/src/main/resources/kitodo_fileFormats.xml) (Kitodo 3.8.3 - Stand Juli 2025) erzeugt. 

_Leeren Ordner bei der Vorgangserstellung anlegen_

Ist die Schaltfläche aktiviert, wird ein Ordner für die jeweilige Dateigruppe erstellt, wenn ein Vorgang angelegt wird. Dies ist 
* anzuwenden für 
  * originale Medien (TIFF, …), die in der Regel in Kitodo.Production verwaltet und/oder danach archiviert werden
  * Derivate, die für die Anzeige im Metadateneditor benötigt werden
  * Derivate für das jeweilige Präsentationssystem, die in Kitodo.Production erstellt werden
* nicht anzuwenden für
  * Derivate für das jeweilige Präsentationssystem, die nicht in Kitodo.Production erstellt werden, sondern zum Beispiel durch Post-Processing nach dem Export

_Bilder generieren_

In diesem Feld wird die Größe oder Qualität der Derivate bestimmt. Es stehen folgende Möglichkeiten zur Verfügung:
* _Keine Auswahl_
  * Es werden keine Derivate in Kitodo.Production erzeugt. 
* _DPI ändern_
  * -> Neues Feld: _Auflösung (in DPI)_
* _Derivat erstellen_
  * -> Neues Feld: _Skalierung (in %)_
* _Web-Bild erstellen (Breite px)_
  * -> Neues Feld: _Breite (in px)_

_In METS-Datei verlinken_

In diesem Feld wird bestimmt, für welche Dateitypen Referenzen in der METS-Datei erstellt werden.
* Alle Dateien
  * Für jede Original-Datei werden in der METS-Datei Referenzen des Dateityps erstellt.
  * Dies ist notwendig für 
    * Derivate, die für die Präsentations-Systeme außerhalb von Kitodo.Production erstellt werden, wie zum Beispiel Derivate der Dateigruppen entsprechend [METS-Anwendungsprofil für digitalisierte Medien Version 2.3.1](https://dfg-viewer.de/fileadmin/groups/dfgviewer/METS-Anwendungsprofil_2.3.1.pdf) (DEFAULT, THUMBS…)
* Nur tatsächlich existierende Dateien
  * Die Referenzen in der METS-Datei werden nur erstellt, wenn Dateien vorhanden sind. 
  * Dies kann zum Beispiel für OCR-Dateien angewendet werden, wenn diese nicht für alle Vorgänge erstellt werden. 
* Nein
  * Für Dateien des Dateityps werden keine Referenzen in der METS-Datei erstellt.
  * Dies ist zum Beispiel  notwendig für 
    * Original-Dateien, die für die Erstellung der Derivate in Kitodo.Production, das Archiv oder andere interne Zwecke vorgesehen sind
      * Beispiel SLUB: LOCAL
    * Derivate, die nur für die Anzeige im Metadateneditor von in Kitodo.Production vorgesehen sind
      * Beispiel SLUB: MEDIAVIEW, PREVIEW

_METS-Filegroup_

In diesem Feld werden die Dateigruppen angeboten, die in [`kitodo_config.properties`](https://github.com/kitodo/kitodo-production/blob/15d7936fda8c3b935566e2a55147609257a5ebe8/Kitodo/src/main/resources/kitodo_config.properties#L765) (Kitodo 3.8.3 - Stand Juli 2025) konfiguriert sind. 
Zusätzlich können in dieses Feld individuelle Werte eingetragen werden, wenn ein Unterordner neu erstellt wird. 
Voreingestellt sind die Werte: 

* DEFAULT
  * Vergleiche: [METS-Anwendungsprofil für digitalisierte Medien Version 2.3.1](https://dfg-viewer.de/fileadmin/groups/dfgviewer/METS-Anwendungsprofil_2.3.1.pdf)
* DOWNLOAD
  * Vergleiche: [METS-Anwendungsprofil für digitalisierte Medien Version 2.3.1](https://dfg-viewer.de/fileadmin/groups/dfgviewer/METS-Anwendungsprofil_2.3.1.pdf)
* THUMBS
  * Vergleiche: [METS-Anwendungsprofil für digitalisierte Medien Version 2.3.1](https://dfg-viewer.de/fileadmin/groups/dfgviewer/METS-Anwendungsprofil_2.3.1.pdf)
* MIN
* MAX
 
_METS-Pfad_

In diesem Feld wird der METS-Pfad konfiguriert, der in der METS-Datei eingetragen wird. 

Der METS-Pfad definiert die Adresse, unter der die öffentlich zugänglichen Derivate (zum Beispiel nach [METS-Anwendungsprofil für digitalisierte Medien Version 2.3.1](https://dfg-viewer.de/fileadmin/groups/dfgviewer/METS-Anwendungsprofil_2.3.1.pdf)) verfügbar sind. 
Es können Variablen wie in dem Feld METS Pointer Pfad angewendet werden. 

_Inhalt validieren_

Zu diesem Element liegen keine Informationen vor.

_Beim DMS-Export kopieren_

* Ist diese Schaltfläche aktiviert, wird der Unterordner beim Export berücksichtigt. 
* dies ist notwendig, wenn 
  * OCR-Ergebnisse exportiert werden sollen
  * die Derivate für das Präsentationssystem in Kitodo.Production erstellt werden und exportiert werden sollen
  * die Original-Dateien nach dem Abschließen des Vorgangs archiviert werden sollen

### Ordnerverwendung

#### Allgemeine Informationen
In den Feldern werden die Ordner bestimmt, um Mediendaten für den Metadateneditor zu erzeugen und anzuzeigen.
Zur Auswahl stehen alle Ordner, die in dem Abschnitt Unterordner und METS Dateigruppen konfiguriert sind.

#### Dokumentation
_Als Vorschau verwenden_

Die in diesem Ordner enthaltenen Mediendateien werden im Metadateneditor in der Galerie-Ansicht angezeigt. 

_Für die Medienansicht verwenden_

Die in diesem Ordner enthaltenen Mediendateien werden im Metadateneditor in der Detail-Ansicht angezeigt.

_Als Quelle zum Generieren von Inhalten verwenden_

Die Mediendateien in diesem Ordner werden dazu genutzt, um die Mediendateien für die Vorschau- und Medienansicht zu generieren. 

![KitodoProject08](https://github.com/user-attachments/assets/c9aa2794-16aa-4a39-aa72-e88aec0ab374)

### Vorschau

#### Allgemeine Informationen
In diesem Feld wird der Hover-Modus für die Vorschau-Mediendateien in der  Galerie-Ansicht und den Bildlauf in der Detail-Ansicht im Metadateneditor konfiguriert.
Vergleiche: 
* https://github.com/kitodo/kitodo-production/pull/5845

#### Dokumentation

Overlay
* Es wird kein Hover-Effekt angewendet. 

Tooltip Vorschau
* Für den Hover-Effekt wird das Derivat der Vorschau angewendet. 

Tooltip Medienansicht
* Für den Hover-Effekt wird das Derivat der Medienansicht angewendet. 

![KitodoProject09](https://github.com/user-attachments/assets/16f28736-6d3a-495d-92f1-1b86e64af2e3)

# Produktionsvorlagen
In diesem Bereich werden die Produktionsvorlagen des Projekts verwaltet.

# Importkonfiguration
In diesem Bereich wird die Importkonfiguration des Projekts verwaltet. Es stehen folgende Möglichkeiten zur Verfügung. 

_Default-Konfiguration_

Diese Importkonfiguration wird beim Anlegen neuer Vorgänge in diesem Projekt vorausgewählt.

_Default-Konfiguration für das Anlegen von Unterordnungen_

Diese Importkonfiguration wird beim Anlegen neuer Unterordnungen bestehender Vorgänge in diesem Projekt vorausgewählt.

