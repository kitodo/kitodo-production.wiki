Diese Auflistung beschreibt die Mindestanforderungen, die für den Produktivbetrieb von Kitodo.Production erfüllt sein sollten.

## Server

Offizielle Unterstützung nur für Linux/Unix basierende Umgebungen.  
Andere Betriebssysteme sind möglich, jedoch ist eine Unterstützung bzgl. des Betriebs und bei Fehlern nur (sehr) eingeschränkt möglich.

### Hardware-/VM-Anforderungen
_Minimal-Anforderungen, bei größeren Datenmengen (> 5.000 Vorgänge) sind mehr Ressourcen notwendig_
- Arbeitsspeicher: 4 bis 8 GB
- CPU Kerne: 2 bis 4 
- Festplattenspeicher:
  - das genutzte Dateisystem sollte zwischen Groß- und Kleinschreibung in Datei- und Verzeichnisnamen unterscheiden können (case sensitive)
  - mindestens 25 GB, je Digitalisierungsmenge und Anforderungen
- Bei Nutzung von VMs ist eine Aufteilung in mehrere VMs möglich: bspw. Anwendungs-VM, Datenbank-VM, ElasticSearch/OpenSearch-VM

### Softwarepakete
<details>

<summary><b>Version 3.7.x</b></summary>

- Oracle Java / OpenJDK Version 11
- Apache Tomcat Version 9
- Datenbank:
  - Oracle MySQL Version 5.5 bis 8.1 (?) _oder_
  - MariaDB Version 10.5 bis 10.11
- ElasticSearch Version >= 7.17.10 und < 8.0.0

</details>

<details>

<summary><b>Version 3.8.x</b></summary>

- Oracle Java / OpenJDK Version 11
- Apache Tomcat Version 9
- Datenbank:
  - Oracle MySQL Version 5.5 bis 8.1 (?) _oder_
  - MariaDB Version 10.5 bis 11.4.2
- Index:
  - ElasticSearch Version >= 7.17.10 und < 8.0.0 _oder_
  - OpenSearch Version 2

</details>


<details open>
<summary><b>Version 3.9.x</b></summary>

- Oracle Java / OpenJDK Version 11
- Apache Tomcat Version 9
- Datenbank:
  - Oracle MySQL Version 5.5 bis 8.1 (?) _oder_
  - MariaDB Version 10.5 bis 11.4.2
- Index:
  - ElasticSearch Version >= 7.17.10 und < 8.0.0 _oder_
  - OpenSearch Version 2

</details>

<details open>

<summary><b>Version 4.0.x</b></summary>

- Oracle Java / OpenJDK Version 21
- Apache Tomcat Version 10
- Datenbank:
  - Oracle MySQL Version 5.5 bis 8.1 (?) _oder_
  - MariaDB Version 10.5 bis 11.4.2
- Index:
  - ElasticSearch Version >= 7.17.10 und < 8.0.0 _oder_
  - OpenSearch Version 2

</details>

## Clients

- Fenstergröße/Mindestauflösung: 1200 x 768
- Chrome, Firefox, Edge oder Safari in aktueller Version
