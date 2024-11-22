# Systemanforderungen

Diese Auflistung ist work-in-progress und Änderungen sollten bis zur offiziellen Freigabe nur in Abstimmung mit dem Release Management erfolgen.

## produktiver Betrieb

- Offizielle Unterstützung nur für Linux/Unix basierende Umgebungen. Andere Betriebssysteme sind möglich, jedoch ist eine Unterstützung bzgl. des Betriebs und bei Fehlern nur (sehr) eingeschränkt möglich.
- Die Linux/Unix Umgebung 
  - sollte folgende Software Pakete mit bringen
    - Version 3.7.x:
      - Oracle Java / OpenJDK: Version 11
      - Apache Tomcat: Version 9
      - Oracle MySQL oder MariaDB:
        - Oracle MySQL Version 5.5 bis 8.1 (?)
        - MariaDB Version 10.5 bis 10.11
      - ElasticSearch: Version >= 7.17.10 und < 8.0.0
    - Version 3.8.x:
      - analog zu Version 3.7.x
      - OpenSearch als Alternative zu ElasticSearch: Version 2
    - master Branch:
      - analog zu Version 3.7.x bzw. 3.8.x
 - sollte den folgenden Hardware / VM Anforderungen (Minimal-Anforderungen, bei größeren Datenmengen (> 5.000 Vorgänge) sind mehr Ressourcen notwendig) zur Verfügung stellen:
   - Arbeitsspeicher: 4 bis 8 GB
   - CPU Kerne: 2 bis 4 
   - Festplattenspeicher:
     - das genutzte Dateisystem sollte zwischen Groß- und Kleinschreibung in Datei- und Verzeichnisnamen unterscheiden können (case sensitive)
     - je Digitaliserungsmenge und Anforderungen mindestens 25 GB
   - Bei Nutzung von VMs ist eine Aufteilung in mehrere VMs möglich: bspw. Anwendungs-VM, Datenbank-VM, ElasticSearch/OpenSearch-VM
