# Erstellung der METS-Attribute `LABEL` und `ORDERLABEL` in Kitodo.Production
In Kitodo.Production 3 werden bis zu den Versionen 3.8.X die METS-Attribute `LABEL` und `ORDERLABEL` der untergeordneten Vorgänge nicht in den exportierten METS-Dateien der übergeordneten Vorgänge eingetragen. Dies wurde behoben, indem im Import-XSLT die Attribut erzeugt wurden, oder indem Skripte in die Workflows integriert wurden. 

Mit Kitodo.Production Version 3.9 werden die Attribute `LABEL` und `ORDERLABEL` in `<mets:structMap TYPE="LOGICAL">` der internen meta.xml während des Exports eingetragen, wenn sie von den bisherigen Inhalten abweichen. 
Dies führt dazu, dass auch in den übergeordneten Vorgängen die Attribute LABEL und ORDERLABEL der untergeordneten eingetragen werden.
Die Logik des Export XSLT zur Erzeugung der METS-Attribute `LABEL` und `ORDERLABEL` wird somit in allen Fällen angewendet und muss nur an einer Stelle gepflegt werden.


# Weitere Informationen
- [Anwendung der METS-Attribute `LABEL` und `ORDERLABEL` in Kitodo](https://github.com/kitodo/kitodo-production/discussions/6277)
- [TYP, LABEL und ORDERLABEL in Überordnung speichern](https://github.com/kitodo/kitodo-production/discussions/6184)
- [[3.9] Add logic for enriching LABELs on export](https://github.com/kitodo/kitodo-production/pull/6705)