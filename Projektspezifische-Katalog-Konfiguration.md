# Einleitung
Im Zuge der Entwicklung des aDIS-Imports wurde die projektspezifische Katalog-Konfiguration realisiert. Dadurch können je Projekt die gewünschten angezeigten Kataloge definiert werden, beziehungsweise werden nicht mehr alle definierten Kataloge angezeigt. Für Die Umsetzung/Anpassung der Erweiterung sind folgende Konfigurationsdateien zu beachten: 

* `goobi_projects.xml`
* `kitodo_mods_opac.xml`
* `goobi_opac.xml`

Diese Konfiguration wird in der `goobi_projects.xml` vorgenommen, in dem in dem Element <opac use="true"> die jeweiligen Kataloge für die Anzeige eingetragen werden. Es ist zu unbedingt zu beachten, dass der Name des Katalogs auch dem Namen in der `kitodo_mods_opac.xml`, beziehungsweise in der `goobi_opac.xml` entspricht. Über das Attribut _default_ kann zusätzlich ein Standard-Katalog definiert werden. 

# Katalog-Konfiguration
## `goobi_projects.xml`

```
<project name="default">
  ...
  <opac use="true">
    <catalogue>aDIS Datei-Upload</catalogue>
    <catalogue default="true">aDIS Katalog</catalogue>
    <catalogue>GBV</catalogue>
  </opac>
  ...
</project>
<project name="Zeitungen">
  ...
  <opac use="true">
    <catalogue>GBV</catalogue>
  </opac>
  ...
</project>
```

## `kitodo_mods_opac.xml`

```
<catalogue title="aDIS Datei-Upload">
  ...
</catalogue>
<catalogue title="aDIS Katalog">
  ...
</catalogue>
```

## `goobi_opac.xml`

```
<catalogue title="GBV">
  ...
</catalogue>
```