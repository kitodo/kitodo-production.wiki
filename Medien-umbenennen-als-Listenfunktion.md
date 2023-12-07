(_Diese Funktion wurde in Version_ [3.6.1](https://github.com/kitodo/kitodo-production/releases/tag/kitodo-production-3.6.1) _hinzugefügt_.)

Medien können für einzelne Vorgänge über den Metadaten-Editor gemäß ihrer Reihenfolge umbenannt werden (siehe [Medien umbenennen im Metadaten-Editor](https://github.com/kitodo/kitodo-production/wiki/Medien-eines-Vorgangs-im-Metadaten%E2%80%90Editor-umbenennen)). Um die Medien größerer Mengen von Vorgängen auf einmal umzubenennen, existiert außerdem eine entsprechende Funktion für die Vorgangsliste. Diese Listenfunktion wird über "Aktionen" -> "Medien umbenennen" für alle ausgewählten Vorgänge gestartet:

<img width="1498" alt="Bildschirmfoto 2023-11-16 um 15 18 34" src="https://github.com/kitodo/kitodo-production/assets/19183925/de7e19ac-b711-42ca-944f-19708af20e4e">

Da die neuen Dateinamen bei der Listenfunktion sofort abgespeichert werden, wird zunächst ein Bestätigungsdialog angezeigt, bevor die Umbenennung gestartet wird:
<img width="1501" alt="Bildschirmfoto 2023-11-16 um 15 19 44" src="https://github.com/kitodo/kitodo-production/assets/19183925/4558240b-e79d-4bd5-a875-1a83b3c6e8d3">

Sobald die Funktion über Klicken auf den "Ok"-Knopf des Bestätigungsdialogs gestartet wurde, kann ihr Bearbeitungsfortschritt im Taskmanager des Systems mitverfolgt werden:
<img width="1498" alt="Bildschirmfoto 2023-11-16 um 15 23 16" src="https://github.com/kitodo/kitodo-production/assets/19183925/9ef5d420-58f3-4315-abfd-a1acb0ec52e9">

Das Vorhandensein der Listenfunktion wird über das gleiche Recht "Medien umbenennen" gesteuert, das in [Medien umbenennen im Metadaten-Editor](https://github.com/kitodo/kitodo-production/wiki/Medien-eines-Vorgangs-im-Metadaten%E2%80%90Editor-umbenennen) beschrieben wurde.

Über einen neuen Parameter `maxNumberOfProcessesForMediaRenaming` in der Konfigurationsdatei `kitodo_config.properties` kann die Menge der gleichzeitig für die Medienumbenennung auswählbaren Vorgänge begrenzt werden. Wenn dieser Parameter existiert und beim Start der Listenfunktion zum Umbenennen von Medien mehr Vorgänge selektiert sind als über den erwähnten Parameter erlaubt wurden, wird eine entsprechende Fehlermeldung angezeigt:
<img width="1500" alt="Bildschirmfoto 2023-11-16 um 15 28 36" src="https://github.com/kitodo/kitodo-production/assets/19183925/8522b815-c3d7-4913-a6db-2e7cbb970d89">
Wenn der Parameter in der `kitodo_config.properties` nicht existiert oder einen negativen oder nicht-numerischen Wert hat, wird keine Grenze für die Vorgangsanzahl gesetzt.

Sollten bei der Umbenennung von Medien einzelner Vorgänge Fehler auftreten (z.B. weil ein in der METS-Datei eines Vorgangs referenzierte Datei nicht existiert), werden bis zu diesem Zeitpunkt im gleichen Vorgang potenziell bereits vorgenommene Umbenennungen rückgängig gemacht, eine Information darüber, welcher Vorgang betroffen ist in die Log-Datei `kitodo.log` geschrieben und die Umbenennung mit dem nächsten ausgewählten Vorgang fortgesetzt.