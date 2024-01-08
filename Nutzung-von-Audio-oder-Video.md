* [Konfiguration der Medienformate](#konfiguration-der-medienformate)
* [Konfiguration des Projektes](#konfiguration-des-projektes)

## Konfiguration der Medienformate

Aktuell werden die Audioformate MP3, WAV oder OGG (https://www.w3schools.com/tags/tag_audio.asp) und Videoformate MP4, WebM und OGG (https://www.w3schools.com/tags/tag_video.asp) durch die gängigsten Browser und damit auch von Kitodo.Production unterstützt.

In der Konfigurationsdatei `kitodo_fileFormats.xml` muss das gewünschte Medienformat als `<fileFormat>` existieren. Bei einem neu aufgesetzten Kitodo.Production sind alle unterstützten Formate bereits in der Konfigurationsdatei vorhanden. Falls nicht, dann kann die Konfigurationsdatei mit einem oder mehreren der folgenden unterstützten Dateiformate erweitert werden:

```
    <fileFormat extension="mp4" formatName="mp4" mimeType="video/mp4">
        <label>MP4 (video/mp4, *.mp4)</label>
    </fileFormat>
    <fileFormat extension="ogv" formatName="ogv" mimeType="video/ogg">
        <label>OGG (video/ogg, *.ogv)</label>
    </fileFormat>
    <fileFormat extension="webm" formatName="webm" mimeType="video/webm">
        <label>WEBM (video/webm, *.webm)</label>
    </fileFormat>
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

Im Dialog zum Hinzufügen eines Unterordners werden alle Dateiformate aus der Konfigurationsdatei `kitodo_fileFormats.xml` sortiert in der Auswahl des Dateityps angezeigt.

![image](https://github.com/kitodo/kitodo-production/assets/3832618/8bbb1dd3-6b2c-4f35-819b-72a06f896742)

Falls ein Unterordner mit einem Audio oder Video-Dateitypen hinzugefügt wurden, dann erscheinen je Typ neue Konfigurationsfelder unter dem Punkt Ordnerverwendung.

**Konfigurationsfelder für Audio-Dateityp**
![image](https://github.com/kitodo/kitodo-production/assets/3832618/bc9a7b69-eaa1-4937-bfa9-df1ad36630b9)

**Konfigurationsfelder für Video-Dateityp**
![image](https://github.com/kitodo/kitodo-production/assets/3832618/e00f4b82-e70c-4ebb-8b37-be3b435152d4)


Hier können jetzt die Ordner zur Vorschau und zur Medienansicht des Videos konfiguriert werden. Es ist z.B. möglich in der Listenansicht ein generiertes Thumbnail aus dem Video und für die Detailansicht das Video anzuzeigen.

Falls für die Vorschau des Videos der Unterordner mit dem Videotypen gewählt wird, dann erscheinen die Videos neben den Bildern von Seiten in der Listenansicht.

## Ansichten im Metadataeditor

### Listenansicht
![image](https://user-images.githubusercontent.com/3832618/205124634-883550d0-99d1-4345-afb5-7d64b426670d.png)

### Detailansicht
![image](https://user-images.githubusercontent.com/3832618/205123670-211b71a3-78a3-4031-9ed8-25c4deae2959.png)

## Medienteil (Media Partial)


