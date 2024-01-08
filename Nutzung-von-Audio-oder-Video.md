## Konfiguration der Medienformate

Aktuell werden die Audioformate MP3, WAV oder OGG und Videoformate MP4, WebM und OGG unterstützt.


Dazu muss in der Konfigurationsdatei `kitodo_fileFormats.xml` der jeweilige Medientyp hinzugefügt werden.

  <fileFormat extension="mp4" formatName="mp4" mimeType="video/mp4">
     <label>MP4 (video/mp4, *.mp4)</label>
  </fileFormat>
```


```
    <fileFormat extension="mp3" formatName="mp3" mimeType="audio/mpeg">
        <label>MP3 (audio/mpeg, *.mp3)</label>
    </fileFormat>
    <fileFormat extension="oga" formatName="oga" mimeType="audio/ogg">
        <label>OGG (audio/ogg, *.oga)</label>
    </fileFormat>
    <fileFormat extension="weba" formatName="weba" mimeType="audio/webm">
        <label>WEBM (audio/webm, *.weba)</label>
    </fileFormat>
```

## Konfiguration des Projektes

Im Dialog zum Hinzufügen eines Unterordners erscheint der Video Typ kann in die bestehende Liste von Unterordnern hinzugefügt werden.

![image](https://user-images.githubusercontent.com/3832618/205120050-4c75a782-8ba9-4040-a704-9d9587950110.png)

Falls ein Unterordner mit einem Video Typen existiert, dann erscheinen zwei neue Konfigurationsfelder unter dem Punkt Ordnerverwendung.

![image](https://user-images.githubusercontent.com/3832618/205121441-ad2c3649-7c78-48ef-ab14-94993ca1a515.png)

Hier können jetzt die Ordner zur Vorschau und zur Medienansicht des Videos konfiguriert werden. Es ist z.B. möglich in der Listenansicht ein generiertes Thumbnail aus dem Video und für die Detailansicht das Video anzuzeigen.

Falls für die Vorschau des Videos der Unterordner mit dem Videotypen gewählt wird, dann erscheinen die Videos neben den Bildern von Seiten in der Listenansicht.

## Ansichten im Metadataeditor

### Listenansicht
![image](https://user-images.githubusercontent.com/3832618/205124634-883550d0-99d1-4345-afb5-7d64b426670d.png)

### Detailansicht
![image](https://user-images.githubusercontent.com/3832618/205123670-211b71a3-78a3-4031-9ed8-25c4deae2959.png)
