Goobi.Production CE kann standardmäßig nur PICA OPACs nutzen. Die Verbindungsdaten werden in der goobi_opac.xml [1] angegeben. Nur wenn diese korrekt angegeben sind, ist es möglich, Metadaten automatisch beim Anlegen der Vorgänge zu importieren.

In der goobi_opac.xml können mehrere PICA-OPACs als Quelle angegeben werden. Beim Anlegen von Vorgängen kann über ein Drop-Down-Menü der jeweilige Katalog ausgewählt werden.

Zum Beispiel: 

```
...
<catalogue title="SWB">
<config
    description="Südwestdeutscher Bibliotheksverbund Baden-Württemberg, Saarland, Sachsen (SWB)"
    address="swb.bsz-bw.de" port="80" database="2.1" iktlist="IKTLIST-SWB.xml" charset="UTF-8" />
</catalogue>
 
<catalogue title="GBV">
<config
    description="Gemeinsamer Bibliotheksverbund"
    address="gso.gbv.de" port="80" database="2.1" iktlist="IKTLIST-GBV.xml" />
</catalogue>
...
```

Über einen Identifier werden die Metadaten abgerufen. Je nach Dokumenttyp müssen noch zusätzliche Felder belegt werden [2]. 


[1] https://github.com/goobi/goobi-production/blob/master/Goobi/config/goobi_opac.xml

[2] https://github.com/goobi/goobi-production/wiki/Neuen-Vorgang-anlegen