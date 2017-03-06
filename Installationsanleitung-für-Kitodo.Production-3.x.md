# Grundinstallation
 Die folgende Anleitung beschreibt exemplarisch die Installation von Kitodo.Production auf einem Debian-System mit lokaler Datenbank. Für andere Distributionen sind insbesondere die Pfadangaben entsprechend anzupassen. Soll ein separater Datenbankserver verwendet werden, ist dies beim Anlegen des Datenbanknutzers für Kitodo bei der Rechtevergabe zu beachten (Schritt 3 der Grundinstallation).

Kitodo.Production benötigt mindestens 1 leistungsstarke CPU und 2 GB RAM sowie ca. 10 GB Festplattenspeicher. Darin ist der Speicherplatzbedarf der Digitalisierungsdaten nicht enthalten!

Stand: Oktober 2016.

# Grundinstallation

##1. Debian 8 (Jessie) installieren

- OpenJDK7
- Tomcat7
- MySQL-Server 5.5 / MariaDB

##2. MySQL-Konfiguration für InnoDB anpassen (in `/etc/mysql/my.cnf`)

- `[mysqld] innodb_file_per_table`
- MySQL-Dienst neustarten

##3. MySQL-Datenbank und -Nutzer für Kitodo anlegen

- `mysql -uroot -p`
- `create database kitodo;`
- `grant all privileges on kitodo.* to kitodo@localhost identified by ´kitodo´;`
- `flush privileges;`
- `exit;`

Migration machen:
[https://github.com/kitodo/kitodo-production/wiki/Flyway-migration](Flyway migration)