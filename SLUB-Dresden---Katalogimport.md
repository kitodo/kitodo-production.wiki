# Einleitung
Auf dieser Seite werden die für den Metadaten-Import (Kitodo.Production 3.x) in der SLUB Dresden angewendeten Kataloge beschrieben und Beispiele genannt. 

Siehe auch: [Import-Konfigurationen](https://github.com/kitodo/kitodo-production/wiki/Projektauswahl-und-Katalogsuche#import-konfigurationen)

# K10plus (SWB)
## SRU-Schnittstellen

* Basis-URL: https://sru.k10plus.de/opac-de-627
* Beispiel Anfrage: https://sru.k10plus.de/opac-de-627?version=1.1&operation=searchRetrieve&maximumRecords=10&recordSchema=picaxml&query=pica.ppn%3d1755428529

* Basis-URL: https://sru.bsz-bw.de/swb
* Beispiel Anfrage: https://sru.bsz-bw.de/swb?version=1.1&operation=searchRetrieve&maximumRecords=10&recordSchema=picaxml&query=pica.ppn%3d1755428529

## Beispiele 

* [1755428529](https://sru.k10plus.de/opac-de-627?version=1.1&operation=searchRetrieve&maximumRecords=10&recordSchema=picaxml&query=pica.ppn%3d1755428529) Handschrift
* [1449010784](https://sru.k10plus.de/opac-de-627?version=1.1&operation=searchRetrieve&maximumRecords=10&recordSchema=picaxml&query=pica.ppn%3d1449010784) Band (Mehrbändiges Werk) - ohne Titel
* [142865559X](https://sru.k10plus.de/opac-de-627?version=1.1&operation=searchRetrieve&maximumRecords=10&recordSchema=picaxml&query=pica.ppn%3d142865559X) Band (Mehrbändiges Werk) - mit Titel
* [1468113976](https://sru.k10plus.de/opac-de-627?version=1.1&operation=searchRetrieve&maximumRecords=10&recordSchema=picaxml&query=pica.ppn%3d1468113976) Band (Mehrbändiges Werk) - ohne Titel
* [1454349158](https://sru.k10plus.de/opac-de-627?version=1.1&operation=searchRetrieve&maximumRecords=10&recordSchema=picaxml&query=pica.ppn%3d1454349158) Band (Mehrbändiges Werk) - ohne Titel
* [741170620](https://sru.k10plus.de/opac-de-627?version=1.1&operation=searchRetrieve&maximumRecords=10&recordSchema=picaxml&query=pica.ppn%3d741170620) Zeitschrift
* [1761630636](https://sru.k10plus.de/opac-de-627?version=1.1&operation=searchRetrieve&maximumRecords=10&recordSchema=picaxml&query=pica.ppn%3d1761630636) Monografie

# Kalliope
## SRU-Schnittstelle

* Basis-URL: https://kalliope-verbund.info/sru
* Beispiel Anfrage: https://kalliope-verbund.info/sru?version=1.2&operation=searchRetrieve&recordSchema=mods&query=ead.id=DE-611-HS-3634955

## Beispiele

* [DE-611-BF-33989](https://kalliope-verbund.info/sru?version=1.2&operation=searchRetrieve&recordSchema=mods&query=ead.id=DE-611-BF-33989) = Bestand (Bestand - 85 Kindelemente)
* [DE-611-BF-87031](https://kalliope-verbund.info/sru?version=1.2&operation=searchRetrieve&recordSchema=mods&query=ead.id=DE-611-BF-87031) = Bestand (Bestand - 175 Kindelemente)
* [DE-611-BF-82384](https://kalliope-verbund.info/sru?version=1.2&operation=searchRetrieve&recordSchema=mods&query=ead.id=DE-611-BF-82384) = Unterbestand 2 (Bestand - Unterbestand 1 - Unterbestand 2 - 22 Kindvorgänge)

## Konfiguration in Kitodo.Production 3.x (Projekte)

Stand: 2022-05-25 - Version 3.4.4-SNAPSHOT

### Abbildungsdateien

<details>

Feld | Wert | Bemerkung
-------- | -------- | --------
Titel   | Kalliope-Kitodo   | -
Metadateneingabeformat | MODS | -
Datei   | kalliope_slub2kitodo.xsl   | -
Metadatenausgabeformat   | KITODO  | -

</details>

### Importkonfiguration

<details>

#### Details

Feld | Wert | Bemerkung
-------- | -------- | --------
Konfigurationstyp   | Katalogsuche   | -
-------- | -------- | --------
Art der Suchschnittstelle   | SRU   | -
URL   | `_http_ kalliope-verbund.info _Port_ /sru`  | -
-------- | -------- | --------
SRU-Version   | 1.2   | -
SRU-Record-Schema   | mods36   | -
-------- | -------- | --------
Dateiformat   | XML   | -
Metadatenformat   | MODS   | -
XPath für Katalog-ID einzelner Datensätze   | `.//*[local-name()='recordInfo']/*[local-name()='recordIdentifier']/text()`  | -
XPath für Titelinformationen einzelner Datensätze   | `.//*[local-name()='titleInfo']/*[local-name()='title']/text()`  | -
-------- | -------- | --------
ID-Parameter   | Identifier   | -
Default-Suchfeld   | Identifier   | -
ID-Parameter der Überordnung   | ParentID   | -
-------- | -------- | --------

Suchfelder

Label | Wert | Sichtbar
-------- | -------- | --------
Identifier   | ead.id   | Haken
Title   | ead.title   | Haken
ParentID   | context.ead.id   | Haken

#### Abbildungsdateien

Kalliope-Kitodo (MODS -> KITODO)

</details>

