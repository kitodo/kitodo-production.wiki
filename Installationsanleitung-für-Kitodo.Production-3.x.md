# Grundinstallation

##1. MySQL-Datenbank und -Nutzer für Kitodo anlegen

- `mysql -uroot -p`
- `create database kitodo;`
- `grant all privileges on kitodo.* to kitodo@localhost identified by ´kitodo´;`
- `flush privileges;`
- `exit;`

Migration machen:
[https://github.com/kitodo/kitodo-production/wiki/Flyway-migration](Flyway migration)