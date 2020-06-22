## Änderungen an der goobi_opac.xml Datei

Bei jedem aufgeführten Katalog ist es nun möglich, dass verwendete Schema zu definieren. Standardmäßig wird das HTTP Schema genommen, wenn das `schema` Attribut nicht vorhanden ist.

alter Eintrag:
```
<catalogue title="GBV">
    <config address="gso.gbv.de" database="2.1" description="Gemeinsamer Bibliotheksverbund" port="80" ucnf="UCNF=NFC" />
    <!-- weitere Einträge -->
</catalogue>
```

neuer Eintrag für eine HTTPS-Verbindung:
```
<catalogue title="GBV">
    <config scheme="https" address="gso.gbv.de" database="2.1" description="Gemeinsamer Bibliotheksverbund" port="80" ucnf="UCNF=NFC" />
    <!-- weitere Einträge -->
</catalogue>
```

## Änderungen an der kitodo_mods_opac.xml

Es ist nun möglich zu bestimmen, wie viele Kind-Elemente mit importiert werden. Standardmäßig werden 50 Kind-Elemente importiert. Durch die Option `maximumChildRecords` pro Katalog kann man auch deutlich mehr Kind-Elemente importieren lassen.

neuer, beispielhafter Eintrag:
```
<catalogue title="Kalliope">
    <config address="kalliope-verbund.info" description="Kalliope Verbundkatalog"/>
    <maximumChildRecords>500</maximumChildRecords>
    <!-- weitere Einträge -->
</catalogue>
```