## Hinzufügen des Video Typs

In der kitodo_fileFormats.xml muss der Video Type als neuer `fileformat` Tag hinzufügt werden.

```
  <fileFormat extension="mp4" formatName="mp4" mimeType="video/mp4">
     <label>MP4 (video/mp4, *.mp4)</label>
  </fileFormat>
```

## Konfiguration des Projektes

Im Dialog zum Hinzufügen eines Unterordners erscheint der Video Typ kann in die bestehende Liste von Unterordnern hinzugefügt werden.

![image](https://user-images.githubusercontent.com/3832618/205120050-4c75a782-8ba9-4040-a704-9d9587950110.png)

Falls ein Unterordner mit einem Video Typen existiert, dann erscheinen zwei neue Felder unter Ordnerverwendung.

![image](https://user-images.githubusercontent.com/3832618/205121441-ad2c3649-7c78-48ef-ab14-94993ca1a515.png)

Hier können jetzt die Ordner zur Vorschau und zur Medienansicht des Videos konfiguriert werden. Es ist z.B. möglich in der Listenansicht ein generiertes Thumbnail aus dem Video und für die Detailansicht das Video anzuzeigen.

Falls für die Vorschau des Videos der Unterordner mit dem Videotypen gewählt wird, dann erscheinen die Videos neben den Bildern von Seiten in der Listenansicht.

## Ansichten im Metadataeditor

### Listenansicht
![image](https://user-images.githubusercontent.com/3832618/205123213-1053cba2-0734-460c-9269-1907e90ba2ae.png)

### Detailansicht
![image](https://user-images.githubusercontent.com/3832618/205123670-211b71a3-78a3-4031-9ed8-25c4deae2959.png)
