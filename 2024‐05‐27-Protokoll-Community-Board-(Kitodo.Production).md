Teilnehmende: Christoph Bartmann, André Hohmann, Matthias Kissler, Armin Möller, Anja Piller, Nils Reichert, Kerstin Wendt, Lole Westedt

Protokoll: Armin Möller

# TOP 1 Freigabe Protokoll Community Treffen
https://docs.google.com/document/d/1_PZPObWGteCetP3rGugno7v6xM3Y-xqCfD0tlshAMDA/edit#heading=h.dg085fkhcfj6
  - Ranking der Bugs fehlt noch
  - Benutzeroberfläche (Paginierung- vs Metadaten-Editor) zu viele Klicks um zu wechseln
  - Zeilenumbruch im Titel ist nur "tiny Bug"
  - Paginierung default Werte behalten. Arved hat schon Issue angelegt
  - Enter im Formular ist gefixt mit 3.6.3
  - Multiline besser erkennen
  - Paginierungs-Verbesserung ist beauftragt
- Neuer Termin für Community Treffen
  - noch nicht genug Themen
  - Bar-Camp fester Bestandteil des Praxis-Treffens

# TOP 2 Aktuelle Fragen in GitHub

 Issue [#6024](https://github.com/kitodo/kitodo-production/issues/6024) - “processTitle”

Grundsätzliche Diskussion: https://github.com/kitodo/kitodo-production/discussions/6094

Es ist default. Was ist Sonderfall?
- Division PAGE lieber ohne Metadaten 
    - kann man mit <restriction division="page" unspecified="forbidden"> und <setting key="ORDERLABEL" excluded="true"/> korrigieren
    - PAGE, PhySeq sollte Bestandteil des Regelsatzes sein sonst komisches Verhalten
    - zukünftige Regelsatz-Überprüfung meldet fehlende Defaults (PAGE usw. )
Speicher-Manager
    - Speicher-Fehler bei Tomcat oder Elastic-Search oder beide

# TOP 3 Bericht vom Treffen mit der TU Berlin
Kitodo 2 kann mehr als Kitodo 3 
- Physisch wird nicht geändert, wenn logisch geändert wird (letztes Bild wird an 1. Strukturelement angehängt)
- zweiter Struktur-Editor in Kitodo 3 vielleicht unnötig
- Es gibt keine einfache Lösung, wurde weiter gemeldet, TU-Berlin soll sich kümmern

# TOP 4 Bericht CB auf der Mitgliederversammlung
- Kerstin übernimmt den Part in der MV
- Bündel in Entwicklung
- Metadaten-Editor ist in Ausschreibung
- keine Erweiterung der TN des Community Boards
- OCR-D mit Kitodo auf Tagesordnung

# TOP 5 Organisatorisches
- Kitodo-Praxis-Treffen vor November Nils klärt das mit Vorstand
- Termin Community Board Termin 01.07.2024 14:00 - 15:30

# Tagesordnung: Treffen am 01.07.2024
- Hibernate Search
- Dresden: Beauftragung weiterer Metadateneditorverbesserungen
- SBB: Mehrere v-Stufen einer b-Stufe anlegen funktioniert nicht bzw. führt zu Fehlermeldung (mit unspecified: forbidden):„Sie können den Vorgang nicht mit diesem Titelsatz verknüpfen, da der ausgewählte DocType an keiner Stelle als Kind erlaubt ist“. 
Nimmt man unspecified: forbidden aus dem Regelsatz raus, lassen sich die v-Stufen zwar anlegen, aber es sind beliebige Metadaten / Strukturdatentypen verfügbar.
Lösungsvorschläge? Ähnliches Problem: https://github.com/kitodo/kitodo-production/issues/5596
- Sonstiges
