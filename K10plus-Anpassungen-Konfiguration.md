# Anpassungen K10plus - Konfiguration in der SLUB
## Wichtige Hinweise
**ACHTUNG!!!** 

* **Die Inhalte dieser Seite sollen die Leserinnen und Leser auf die notwendigen Anpassungen von Kitodo.Production aufmerksam machen. Es ist an dieser Stelle nicht möglich, konkrete Empfehlungen zu geben. Die aufgeführten Beispiele sind nur Beispiele !**
* **Es besteht kein Anspruch auf vollständige Beschreibung der verwendeten PICA-Felder!**
* **Die Informationen aus dem K10plus-Wiki (Format-Informationen, ...) werden nicht regelmäßig auf Änderungen überprüft!**
* **Die aufgeführten Beispiele sind so realistisch wie möglich, eine direkte Anwendung muss jedoch immer geprüft werden!**
* **Es wird empfohlen, sich auf den jeweiligen Quell-Seiten direkt zu informieren!**

Siehe auch: [K10plus Anpassungen Anwendungsfälle](https://github.com/kitodo/kitodo-production/wiki/K10plus-Anpassungen-Anwendungsf%C3%A4lle)

## OPAC-Konfiguration
Stand: 2019-02-18

Beim Import aus dem K10plus muss berücksichtigt werden, dass sich einige Metadatenfelder mit Informationen zum Datenträger oder Inhaltstyp geändert haben. Dies betrifft nur Kitodo-Instanzen, die Oa- oder Ob-Aufnahmen weiter spezifizieren. Zum Beispiel können Ob-Aufnahmen folgenden Dokumenttypen entsprechen: 

* Zeitschrift
* Zeitung
* Ephemera

Um den korrekten Dokumenttyp maschinell zu erkennen, ist die Auswertung weiterer Metadatenfelder notwendig, wie zum Beispiel 1130, 1131 oder 1140. Einige Metadatenfelder, beziehungsweise die Inhalte der Metadatenfelder stehen mit K10plus-Einführung nicht mehr zur Verfügung. In der SLUB ist dadurch das maschinelle Erkennen von Handschriften (1140 hand) nicht mehr möglich. 

In der SLUB wird deshalb das Metadatenfeld 1131 (013D) genutzt, um die Dokumenttypen zu spezifizieren 

| 0500 | Dokumenttyp | PICA+ (K10plus) | Wert |
| -- |-----------|-----------------|------|
| Obu | Zeitung | 013D $8 | Zeitung |
| Obu | Ephemera | 013D $8 | Programmheft |
| Oau | Handschrift | 013D $8 | Handschrift |
| Oau | Handschrift | 013D $8 | Musikhandschrift |


In der goobi_opac.xml-Datei wird dies zum Beispiel für Programmhefte in folgender Weise konfiguriert: 

---
            <setvalue tag="002@" subtag="0" value="Ae">
                <condition tag="002@" subtag="0" value="Ab.*" />
                <condition tag="013D" subtag="8" value="Programmheft" />
            </setvalue>
            <setvalue tag="002@" subtag="0" value="Oe">
                <condition tag="002@" subtag="0" value="Ob.*" />
                <condition tag="013D" subtag="8" value="Programmheft" />
            </setvalue>
---

## Regelsatz
### Import
Stand: 2019-02-18

* "-" entspricht "keine Änderung"
* "+" entspricht "Änderung"
* "?" entspricht "Klärungsbedarf"

| Pica+ (SWB) | Pica+ (K10plus) | Änderung | Benennung K10plus |
| --- | --- | - | -- |
| 003@ $0 | 003@ $0 | - | [Pica-Produktionsnummer](http://swbtools.bsz-bw.de/cgi-bin/k10plushelp.pl?cmd=kat&val=0100&kattype=Standard) |
| 006V $0 | 006V $0 | - | [VD16-Nummer - *Feld in Bearbeitung!*](http://swbtools.bsz-bw.de/cgi-bin/k10plushelp.pl?cmd=kat&val=2190&kattype=Standard) |
| 006R $0 | 006W $0 | + | **[VD17-Nummer - *Feld in Bearbeitung!*](http://swbtools.bsz-bw.de/cgi-bin/k10plushelp.pl?cmd=kat&val=2191&kattype=Standard)** |
| 006W $0 | 006M $0 | + | **[VD18-Nummer - *Feld in Bearbeitung!*](http://swbtools.bsz-bw.de/cgi-bin/k10plushelp.pl?cmd=kat&val=2192&kattype=Standard)** |
| 006Z $0 | 006Z $0 | - | [ZDB-Nummer](http://swbtools.bsz-bw.de/cgi-bin/k10plushelp.pl?cmd=kat&val=2110&kattype=Standard) |
| 007S $0 | 007S $0 | - | [Bibliografische Zitate (Alte Drucke)](http://swbtools.bsz-bw.de/cgi-bin/k10plushelp.pl?cmd=kat&val=2277&kattype=Standard) |
| 010@ $a | 010@ $a | - | [Sprachcodes](http://swbtools.bsz-bw.de/cgi-bin/k10plushelp.pl?cmd=kat&val=1500&kattype=Standard) |
| 011@ $n | 011@ $n | - | [Erscheinungsdatum/Entstehungsdatum - Datum in Vorlageform](http://swbtools.bsz-bw.de/cgi-bin/k10plushelp.pl?cmd=kat&val=1100&kattype=Standard) |
| 011@ $a | 011@ $a | - | [Erscheinungsdatum/Entstehungsdatum - Jahr (Anfang) in Sortierform](http://swbtools.bsz-bw.de/cgi-bin/k10plushelp.pl?cmd=kat&val=1100&kattype=Standard) |
| 021A $a | 021A $a | - | [Haupttitel, Titelzusatz, Verantwortlichkeitsangabe](http://swbtools.bsz-bw.de/cgi-bin/k10plushelp.pl?cmd=kat&val=4000&kattype=Standard) | 
| 021A $d | 021A $d | - | [Hauptsachtitel, zu ergänzender Urheber, allg. Materialbenennung, Zusätze, Verfasserangabe](http://swbtools.bsz-bw.de/cgi-bin/k10plushelp.pl?cmd=kat&val=4000&kattype=Standard) | 
| 022A $a | 022A/00 $a | + | **[Werktitel und sonstige unterscheidende Merkmale des Werks](http://swbtools.bsz-bw.de/cgi-bin/k10plushelp.pl?cmd=kat&val=3210&kattype=Standard)** | 
| 025@ $a | - | + | **[Ansetzungssachtitel *(Nicht-RDA)*](http://swbtools.bsz-bw.de/cgi-bin/k10plushelp.pl?cmd=kat&val=3220&kattype=Standard)**
| 022A $a | 022A/00 $a | + | **[Werktitel und sonstige unterscheidende Merkmale des Werks](http://swbtools.bsz-bw.de/cgi-bin/k10plushelp.pl?cmd=kat&val=3210&kattype=Standard)** | 
| 027A $a | 027A $a | - | [Abweichender Titel (Sucheinstieg)](http://swbtools.bsz-bw.de/cgi-bin/k10plushelp.pl?cmd=kat&val=3260&kattype=Standard) | 
| 028A $a | 028A $a | - | [Person/Familie als 1. geistiger Schöpfer](http://swbtools.bsz-bw.de/cgi-bin/k10plushelp.pl?cmd=kat&val=3000&kattype=Standard) | 
| 028A $d | 028A $d | - | [Person/Familie als 1. geistiger Schöpfer](http://swbtools.bsz-bw.de/cgi-bin/k10plushelp.pl?cmd=kat&val=3000&kattype=Standard) | 
| 028A $8 | 028A $8 | - | [Person/Familie als 1. geistiger Schöpfer](http://swbtools.bsz-bw.de/cgi-bin/k10plushelp.pl?cmd=kat&val=3000&kattype=Standard) | 
| 028A $9 | 028A $9 | - | [Person/Familie als 1. geistiger Schöpfer](http://swbtools.bsz-bw.de/cgi-bin/k10plushelp.pl?cmd=kat&val=3000&kattype=Standard) | 
| 031@ $a | 031@ $a | - | [Zählung von fortlaufenden Ressourcen](http://swbtools.bsz-bw.de/cgi-bin/k10plushelp.pl?cmd=kat&val=4025&kattype=Standard) | 
| 032@ $a | 032@ $a | - | [Ausgabevermerk](http://swbtools.bsz-bw.de/cgi-bin/k10plushelp.pl?cmd=kat&val=4020&kattype=Standard) | 
| 033A $n | 033A $n | - | [Veröffentlichungsangabe](http://swbtools.bsz-bw.de/cgi-bin/k10plushelp.pl?cmd=kat&val=4030&kattype=Standard) | 
| 033A $p | 033A $p | - | [Veröffentlichungsangabe](http://swbtools.bsz-bw.de/cgi-bin/k10plushelp.pl?cmd=kat&val=4030&kattype=Standard) | 
| 033Q $a | 009A $a | - | [Besitznachweis des reproduzierten Exemplars - *Feld in Bearbeitung!*](http://swbtools.bsz-bw.de/cgi-bin/k10plushelp.pl?cmd=kat&val=4065&kattype=Standard) | 
| 033Q $a | 009A $a | - | [Besitznachweis des reproduzierten Exemplars - *Feld in Bearbeitung!*](http://swbtools.bsz-bw.de/cgi-bin/k10plushelp.pl?cmd=kat&val=4065&kattype=Standard) | 
| 034D $a | 034D $a | - | [Besitznachweis des reproduzierten Exemplars - *Feld in Bearbeitung!*](http://swbtools.bsz-bw.de/cgi-bin/k10plushelp.pl?cmd=kat&val=4065&kattype=Standard) | 
| 036C $a | 036C $a | ? | [Gesamttitel der mehrteiligen Monografie - *Feld in Bearbeitung!*](http://swbtools.bsz-bw.de/cgi-bin/k10plushelp.pl?cmd=kat&val=4150&kattype=Standard) | 
| 036C $y | 036C $d | + | **[Gesamttitel der mehrteiligen Monografie - *Feld in Bearbeitung!*](http://swbtools.bsz-bw.de/cgi-bin/k10plushelp.pl?cmd=kat&val=4150&kattype=Standard)** | 
| 036D $l | 036D/00 $l | ? | [Verknüpfung zur mehrteiligen Monografie (Überordnung) - *Feld in Bearbeitung!*](http://swbtools.bsz-bw.de/cgi-bin/k10plushelp.pl?cmd=kat&val=4150&kattype=Standard) | 
| 036E/00 $a | 036E $a | ? | [Gesamttitel der fortlaufenden Ressource](http://swbtools.bsz-bw.de/cgi-bin/k10plushelp.pl?cmd=kat&val=4170&kattype=Standard) | 
| 039D $9 | 039I $9 | + | **[Reproduktion andere physische Form](http://swbtools.bsz-bw.de/cgi-bin/k10plushelp.pl?cmd=kat&val=4256&kattype=Standard)** | 



### Export
Stand: 2019-02-18

Wenn Metadatenfelder wie SWB-PPN beim Export durch reguläre Ausdrücke geprüft werden, müssen diese angepasst werden. Es ist auch möglich ein neues Feld für die KXP-PPN zu definieren. Es stehen drei Methoden zur Verfügung: 
 
#### SWB-PPN (9-stellig) und KXP-PPN (10-stellig)
Es wird eindeutig zwischen 9-stellligen und 10-stelligen PPN unterschieden und in das jeweilige Feld eingetragen.  

---
	<Metadata>
		<InternalName>CatalogIDSource</InternalName>
		<ValueCondition>/^[0-9]{8}[0-9X]{1}$/</ValueCondition>
		<WriteXPath>./mods:mods/#mods:identifier[@type='swb-ppn']</WriteXPath>
	</Metadata>
---

---
	<Metadata>
		<InternalName>CatalogIDSource</InternalName>
		<ValueCondition>/^[0-9]{9}[0-9X]{1}$/</ValueCondition>
		<WriteXPath>./mods:mods/#mods:identifier[@type='kxp-ppn']</WriteXPath>
	</Metadata>
---

Diese Änderung muss auch in der Präsentation berücksichtigt werden, wenn zum Beispiel mit der SWB-PPN in den SWB-OPAC verlinkt, oder wenn der Wert für andere Funktionen genutzt wird. 

* KXP-PPN können spezifisch ausgewertet werden.
* SWB-PPN können spezifisch ausgewertet werden.


#### SWB-PPN (9- und 10-stellig) und KXP-PPN (10-stellig)
Gegebenenfalls kann eine Mischung angewendet werden, so dass in SWB-PPN 9- und 10-stellige PPN eingetragen werden und in KXP-PPN nur 10-stellige PPN eingetragen werden. 

---
	<Metadata>
		<InternalName>CatalogIDSource</InternalName>
		<ValueCondition>/^([0-8]{8}[0-9X]{1})$|^([0-9]{9}[0-9X]{1})$/</ValueCondition>
		<WriteXPath>./mods:mods/#mods:identifier[@type='swb-ppn']</WriteXPath>
	</Metadata>
---

---
	<Metadata>
		<InternalName>CatalogIDSource</InternalName>
		<ValueCondition>/^[0-9]{9}[0-9X]{1}$/</ValueCondition>
		<WriteXPath>./mods:mods/#mods:identifier[@type='kxp-ppn']</WriteXPath>
	</Metadata>
---

Dadurch ist in folgenden Anwendungen keine Auswertung beider Metadatenfelder notwendig. 

* KXP-PPN können spezifisch ausgewertet werden. 
* SWB-PPN können nicht spezifisch ausgewertet werden.


#### SWB-PPN (9- und 10-stellig)
Wenn keine Trennung der PPN gewünscht ist, können beide PPN in SWB-PPN eingetragen werden. 

---
	<Metadata>
		<InternalName>CatalogIDSource</InternalName>
		<ValueCondition>/^([0-8]{8}[0-9X]{1})$|^([0-9]{9}[0-9X]{1})$/</ValueCondition>
		<WriteXPath>./mods:mods/#mods:identifier[@type='swb-ppn']</WriteXPath>
	</Metadata>
---

Dadurch ist in folgenden Anwendungen keine Auswertung beider Metadatenfelder notwendig. 

* KXP-PPN können nicht spezifisch ausgewertet werden. 
* SWB-PPN können nicht spezifisch ausgewertet werden.

