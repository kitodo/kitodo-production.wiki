# Einleitung 
Ein Thema, das die Anwender von Goobi schon länger beschäftigt und im Zuge der [RAK-RDA-Umstellung](https://github.com/goobi/goobi-production/wiki/RAK-RDA-Umstellung) noch dringlicher wurde, ist der Import von Personen- und Körperschafts-Metadaten. 

In GitHub ist dieses Thema schon an zwei Stellen teilweise beschrieben worden: 
- [New features for METS Editor](https://github.com/goobi/goobi-production/wiki/New-features-for-METS-Editor)
- [Import of personal and corporate names / missing identifier #195 ](https://github.com/goobi/goobi-production/issues/195)

In der Mailing-Liste wurde unter dem Thread „_[Goobi] RDA-Umstellung_“ ein [Dokument](images/Personenimport_GOOBI_Anforderungen_2016_ver4_FDHohmann.pdf) zur Diskussion gestellt, in dem die grundlegenden Wünsche beschrieben wurden. Auf dessen Grundlage sollten die Anforderungen der unterschiedlichen Anwender und der Entwickler zusammengebracht werden, um zu einer guten und transparenten Lösung zu gelangen. 

Auf dieser Seite werden die wichtigsten Diskussionspunkte und Hinweise gesammelt. Diese Inhalte dienen nur der Ideensammlung! Konkrete Ergebnisse für Entwickler müssen als [Issue](https://github.com/goobi/goobi-production/issues) formuliert werden. Es ist hilfreich, wenn dort die Anforderung knapp beschrieben wird und gegebenenfalls auf diese Stelle verwiesen wird. 

# Diskussionsthemen
## MODS / `termsOfAddress`

Es ist nach [MODS](http://www.loc.gov/standards/mods/userguide/name.html) erlaubt, das Attribut `termsOfAddress` mehrfach zu verwenden. Jedoch wurde von den Entwicklern darauf aufmerksam gemacht, dass wenn mehrere Felder wie zum Beispiel: 

- Präfix
- Zählung
- Beiname
- Gattungsname
- Territorium
- Titulatur
- Beziehungskennzeichnung (Code)

mit dem gleichen Attribut `termsOfAddress` ausgezeichnet werden, eine "kontrollierte" Prozessierung der Daten nicht möglich ist. Dies betrifft zum Beispiel die Reihenfolge der Felder in der Anzeige oder auch "zurück mappen" nach PICA. 

Wenn MODS keine anderen Felder oder Attribute bietet, um diese Informationen zu speichern, muss natürlich mit den gegebenen Möglichkeiten eine Lösung gefunden werden. 

## Gruppieren von Metadaten

Da der Import von Körperschafts-Metadaten bisher nicht implementiert ist, kann eine Gruppierung der Metadaten genutzt werden, wie sie in der [Zeutschel Dokumentation](http://www.goobi.org/fileadmin/groups/goobi/dokumentation/TS-1105_Weiterentwicklungen-GOOBI-WLB.pdf) auf Seite 14 ff. beschrieben ist. 

Es muss unbedingt beachtet werden, dass die Prozessierung der Metadaten grundlegend anders durchgeführt wird, als bei Personennamen. Zudem muss untersucht werden, ob es möglich ist, gruppierte Metadaten zu gruppieren. Dies wäre notwendig, wenn die Metadaten der Körperschaft mit anderen Metadaten gruppiert werden sollen. 

Die andere Möglichkeit ist die Anpassung der [ugh](https://github.com/goobi/goobi-ugh/tree/master/ugh). Die größte Hürde bei diesem Lösungsansatz ist deren sehr lückenhafte bis nicht vorhandene Dokumentation. 
