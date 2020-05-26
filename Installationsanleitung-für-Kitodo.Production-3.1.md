## 1. Vorbereitende Schritte

### 1a) Host-Konfiguration überprüfen

Prüfen Sie vor der Installation mit dem Kommando

    sudo hostname -f

ob der vollqualifizierte Domainname (FQDN) dem geplanten Servernamen entspricht. Dieser wird während der LDAP-Installation für die Bildung des Root Distinguished Name (RDN) und die Basiskonfiguration des LDAP genutzt, was sich später nur umständlich korrigieren lässt. Hier sollte der FQDN, z.B. `rechnername.rz.example.de`, angezeigt werden, nicht bloß `rechnername`. Wenn nicht, konfigurieren Sie zuerst `/etc/hosts` richtig.

### 1b) Datenpartition bereitstellen

Die Digitalisierung erzeugt viele Daten. In der Regel werden diese Daten auf einer eigenen Partition gespeichert, bei der es sich wahrscheinlich um ein Netzwerkgerät (auch bekannt als NAS) handelt. Mit dem folgenden Befehl erstellen wir einen Einhängepunkt für die Datenpartition als `/mnt/data`:

    sudo mkdir /mnt/data

Wie der Datenspeicher bereitgestellt wird, hängt stark von der verwendeten Hardware und den verwendeten Netzwerken ab. Wenn Sie eine Datenpartition verwenden möchten, stellen Sie sicher, dass die Datenpartition am angegebenen Bereitstellungspunkt bereitgestellt ist. Jetzt ist es ein guter Moment, um zu überlegen, ob Sie LVM einrichten möchten.

## 2. Softwarepakete installieren

Installieren Sie mit der Paketverwaltung Tomcat 8, MySQL, ImageMagick, LDAP incl. Utils, Samba, den Apache Webserver und den Jakarta Connector. Für die Installation benötigen wir außerdem HTTPS-Unterstützung für Apt, Unzip und das Tool dos2unix. Während der Installation werden Sie nach dem Passwort für den LDAP-Server gefragt. Das Passwort wird von Production unverschlüsselt in der Datenbank gespeichert. Wählen Sie kein wertvolles Passwort.

```sh
sudo apt-get update
sudo apt-get install tomcat8 mysql-server imagemagick slapd ldap-utils samba \
    apt-transport-https unzip dos2unix
```

## 3. Root Distinguished Name ermitteln

Mit dem Kommando

    sudo slapcat

können wir den Inhalt des LDAP-Servers anzeigen. Die Einträge sind durch Leerzeilen getrennt. Hier finden wir den erzeugten Root Distinguished Name (RDN) im Eintrag mit der Eigenschaft `objectClass:top` unter dem Schlüssel `dn`.

Wenn Sie ein Testsystem einrichten, das keinen DNS-Namen erhalten soll, wird als RDN `dc=nodomain` verwendet. Der LDAP-Admin-Benutzer hat den Common Name (CN) `cn=admin,dc=nodomain`. Diese Angaben werden auch in dieser Installationsanleitung verwendet. Wenn Sie den Rechner in Ihrem Netzwerk installieren, wird hier etwas wie `dc=rz,dc=example,dc=de` stehen. Benutzen Sie dann diese Zeichenkette anstelle von `dc=nodomain` im weiteren Verlauf der Installationsanleitung.

## 4. Name Service Switch installieren

Nun installieren wir noch die Name-Service-Switch-LDAP-Bibliothek:

    sudo apt-get install libnss-ldap

Während der Installation werden Sie nach einigen Einstellungen gefragt:

| | |
--- | ---
**LDAP server Uniform Resource Identifier:** | ldapi:///
**LDAP search base:** | ou=users,dc=nodomain
**LDAP version:** | 3
**Make local root database admin:** | No
**Does the LDAP server require login?** | No

Falls Sie diesen Schritt wiederholen wollen oder müssen, geben Sie dazu nacheinander die beiden folgenden Kommandos ein:

    sudo apt-get purge libnss-ldap
    sudo apt-get install libnss-ldap

## 5. ElasticSearch installieren

Beachten Sie, dass Sie ElasticSearch Version 5 installieren müssen. Aufgrund von Inkompatibilitäten, die mit Version 6 eingeführt wurden, können Sie derzeit keine neuere Hauptversion verwenden.
Die folgende Befehlssequenz installiert ElasticSearch 5 mithilfe der Paketverwaltung:

```sh
export JAVA_HOME=/usr/lib/jvm/default-java
wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo apt-key add -
sudo add-apt-repository "deb https://artifacts.elastic.co/packages/5.x/apt stable main"
sudo apt-get update
sudo apt-get install elasticsearch
sudo systemctl enable elasticsearch
sudo systemctl start elasticsearch
```

## 6. Datenbank vorbereiten

Während die Digitalisierungsdaten in Dateien auf dem Datenbereitstellungspunkt gespeichert werden, werden die Prozessdaten (Projekte, Mitarbeiter, Fortschritt von Objekten im Workflow usw.) in einer Datenbank gespeichert. Sie müssen eine Datenbank auf dem MySQL-Server erstellen und den Zugriff für Production konfigurieren.

```sql
sudo mysql
create database kitodo;
create user 'kitodo'@'localhost' identified by 'kitodo';
grant all on kitodo.* to 'kitodo'@'localhost';
exit;
```

Anschließend laden Sie die Datenbankinhaltsvorlage herunter und laden sie in die Datenbank:

```sh
wget https://github.com/kitodo/kitodo-production/releases/download/kitodo-production-3.1.0\
/kitodo-production-3.1.0.sql
mysql -u kitodo -pkitodo -D kitodo < kitodo-production-3.1.0.sql
```

Melden Sie sich an der Datenbank an. Wandeln Sie alle Benutzernamen in Kleinbuchstaben um:

```sql
mysql -u kitodo -pkitodo -D kitodo
update user set login = lower(login);
exit;
```

## 7. LDAP für Samba vorbereiten

Laden Sie das Samba-Schema in LDAP:

    zcat /usr/share/doc/samba/examples/LDAP/samba.ldif.gz | sudo ldapadd -Q -Y EXTERNAL -H \
        ldapi:///

Erstellen Sie im LDAP einen Eintrag für die Gruppe der Production-Benutzenden. Erstellen Sie dazu eine Datei `users.ldif` mit folgendem Inhalt:

```ldif
dn: ou=users,dc=nodomain
objectClass: organizationalUnit
ou: users
```

Die Datei laden Sie in LDAP mit:

    ldapadd -x -D cn=admin,dc=nodomain -w 'LDAP-Admin-Passwort' < users.ldif

Ermitteln Sie die Gruppennummer für alle Benutzenden:

    grep users /etc/group

Es handelt sich um die Zahl zwischen dem zweiten und dritten Doppelpunkt. (Meistens ist das die 100.)

Ermitteln Sie die höchste vergebene Benutzendennummer. Betrachten Sie dazu die Datei `/etc/passwd`.

    less /etc/passwd

Jede Zeile entspricht einem Benutzendenkonto. Die Benutzendennummer steht zwischen dem zweiten und dritten Doppelpunkt (die erste der beiden Zahlen). Alle Benutzenden, die keine Systemkonten sind, haben eine Benutzendennummer ab 1000 aufsteigend. Suchen Sie die erste Zahl größer 1000, die _nicht mehr_ vorkommt. Dies ist die nächste _freie_ Benutzendennummer. Die Anzeige beenden Sie mit einem Druck auf die Taste <kbd>Q</kbd>.

Erstellen Sie eine Datei `nextfreeunixid.ldap` mit folgendem Inhalt. Setzen Sie dabei die ermittelten Angaben ein:
```ldif
dn: cn=NextFreeUnixId,dc=nodomain
objectClass: inetOrgPerson
sn: NextFreeUnixId
objectClass: posixAccount
cn: NextFreeUnixId
uid: nextfreeunixid
uidNumber: #die nächste freie Benutzendennummer#
gidNumber: #die ermittelte Gruppennummer#
homeDirectory: /dev/null
```
Die Datei laden Sie in LDAP mit:

    ldapadd -x -D cn=admin,dc=nodomain -w 'LDAP-Admin-Passwort' < nextfreeunixid.ldif

## 8. Samba konfigurieren

Bearbeiten Sie die Datei `/etc/samba/smb.conf`: