  Die folgende Anleitung beschreibt exemplarisch die Installation von Kitodo.Production auf einem Debian-System mit lokaler Datenbank. Für andere Distributionen sind insbesondere die Pfadangaben entsprechend anzupassen. Soll ein separater Datenbankserver verwendet werden, ist dies beim Anlegen des Datenbanknutzers für Kitodo bei der Rechtevergabe zu beachten (Schritt 3 der Grundinstallation).

Kitodo.Production benötigt mindestens 1 leistungsstarke CPU und 2 GB RAM sowie ca. 10 GB Festplattenspeicher. Darin ist der Speicherplatzbedarf der Digitalisierungsdaten nicht enthalten!

Stand: Oktober 2016.

# Grundinstallation

##1. Debian 8 installieren

- OpenJDK7
- Tomcat7
- MySQL-Server 5.5

##2. MySQL-Konfiguration für InnoDB anpassen (in `/etc/mysql/my.cnf`)

- `[mysqld] innodb_file_per_table`
- MySQL-Dienst neustarten

##3. MySQL-Datenbank und -Nutzer für Kitodo anlegen

- `mysql -uroot -p`
- `create database kitodo;`
- `grant all privileges on kitodo.* to kitodo@localhost identified by ´kitodo´;`
- `flush privileges;`
- `exit;`

##4. Tomcat-Konfiguration für Speichermanagement anpassen (in /`etc/default/tomcat7`)

- `JAVA_OPTS="-Djava.awt.headless=true -Xmx1920m -XX:MaxPermSize=128m -XX:+UseConcMarkSweepGC"`
- Tomcat-Dienst neustarten

##5. Datenbank für Kitodo anlegen

- Schema [schema.sql von Github](https://github.com/kitodo/kitodo-production/tree/kitodo-2.0.0/Goobi/setup/) herunterladen
- Vorlage [default.sql von Github](https://github.com/kitodo/kitodo-production/tree/kitodo-2.0.0/Goobi/setup/) herunterladen
- Dateikodierung beachten (muss UTF-8 sein)!
- `mysql -ukitodo -Dkitodo --password=kitodo < schema.sql`
- `mysql -ukitodo -Dkitodo --password=kitodo < default.sql`

##6. Kitodo.Production WAR-Datei von Github ins `webapps` Verzeichnis des Tomcat kopieren

- Deployment läuft automatisch
- `WEB-INF/classes/hibernate.cfg.xml` anpassen
  - `hibernate.connection.url`
  - `hibernate.connection.username`
  - `hibernate.connection.password`
- ggf. den Tomcat neu starten, damit die geänderten Werte übernommen werden

# Grundkonfiguration

##1. Verzeichnisse anlegen (Pfade nach Bedarf anpassen)

- `/usr/local/kitodo/config/` (Konfiguration)
- `/usr/local/kitodo/debug/` (*) (Debug-Meldungen des OPAC-Beautifiers)
- `/usr/local/kitodo/import/`
- `/usr/local/kitodo/logs/` (*) (Log-Meldungen)
- `/usr/local/kitodo/messages/` (Lokalisierungsdateien)
- `/usr/local/kitodo/metadata/` (*) (Vorgangsverzeichnisse)
- `/usr/local/kitodo/plugins/` (Funktionsmodule)
  - `./command/`
  - `./import/`
  - `./opac/`
  - `./step/`
  - `./validation/`
- `/usr/local/kitodo/rulesets/` (Regelsätze)
- `/usr/local/kitodo/scripts/` (Shell-Skripte)
- `/usr/local/kitodo/swap/` (*) (ausgelagerte Vorgänge)
- `/usr/local/kitodo/temp/` (*) (Temporäre Dateien)
- `/usr/local/kitodo/users/` (Benutzer-Verzeichnisse)
- `/usr/local/kitodo/xslt/` (XSL-Stylesheets)

##2. Zugriffsrechte für Tomcat-User (z.B. tomcat7) für die Verzeichnisse anpassen

- Lese-/Schreibzugriff als auch Ausführungsrecht für mit * markierte Verzeichnisse
- Lesezugriff und Ausführungsrecht für alle anderen Verzeichnisse

##3. `WEB-INF/classes/goobi_config.properties` anpassen

- Verzeichnisse konfigurieren
  - `MetadatenVerzeichnis=/usr/local/kitodo/metadata/`
  - `RegelsaetzeVerzeichnis=/usr/local/kitodo/rulesets/`
  - `KonfigurationVerzeichnis=/usr/local/kitodo/config/`
  - `xsltFolder=/usr/local/kitodo/xslt/`
  - `dir_Users=/usr/local/kitodo/users/`
  - `debugFolder=/usr/local/kitodo/debug/`
  - `pluginFolder=/usr/local/kitodo/plugins/`
  - `swapPath=/usr/local/kitodo/swap/`
  - `tempfolder=/usr/local/kitodo/temp/`
  - `localMessages=/usr/local/kitodo/messages/`

- Verzeichnisse für Scans konfigurieren
  - `DIRECTORY_SUFFIX=tif`
  - `DIRECTORY_PREFIX=orig`
  - `useOrigFolder=true` (Orig-Verzeichnis wird als Standard verwendet)
  - `createOrigFolderIfNotExists=true` (Kitodo legt Orig-Verzeichnis automatisch an)

- Visuelle Konfiguration
  - `language.force-default=en`
  - `ApplicationHeaderTitle=Kitodo`
  - `ApplicationTitle=Kitodo.Production`
  - `ApplicationTitleStyle=font-size:17; font-family:verdana; color:white;`
  - `ApplicationLogo=kitodo-header-logo.svg` (in newpages/images/template/)
  - `ApplicationHeaderBackground=goobi_meta_verlauf.jpg` (in newpages/images/template/)
  - `ApplicationWebsiteMsg=goobiWebseite` (Key aus der messages-Datei)
  - `ApplicationHomepageMsg=allgemeinesTextDem*` (Key aus der messages-Datei)
  - `ApplicationTechnicalBackgroundMsg=technischerHintergrundTextDem*` (Key aus der messages-Datei)
  - `ApplicationImpressumMsg=impressumTextDem*` (Key aus der messages-Datei)
  - `ApplicationIndividualHeader=<a href\="http://www.kitodo.org" target="_blank">Kitodo Community</a>`
  - `ApplicationHomepageMsg=`
  - `ApplicationVersionLogo=` (URL der Logo-Datei)
  - `ApplicationWebsiteUrl=` (Base-URL der Kitodo-Installation)
  - `showStatisticsOnStartPage=true` (Statistik auf Startseite anzeigen)

- Sicherheitseinstellungen
  - `superadminpassword=098f6bcd4621d373cade4e832627b4f6` (MD5-Hash des Kennworts für Zugang zur Administrationsoberfläche)
  - `anonymize=false` (Benutzerinformationen in Statistik anonymisieren)

- Shell-Skripte konfigurieren (Vorlagen in Github unter Goobi/scripts/)
  - `script_createDirUserHome=/usr/local/kitodo/scripts/script_createDirUserHome.sh` (Neues Benutzerverzeichnis anlegen)
  - `script_createDirMeta=/usr/local/kitodo/scripts/script_createDirMeta.sh` (Neues Vorgangsverzeichnis anlegen)
  - `script_createSymLink=/usr/local/kitodo/scripts/script_createSymLink.sh` (Vorgang im Home-Verzeichnis verlinken)
  - `script_deleteSymLink=/usr/local/kitodo/scripts/script_deleteSymLink.sh` (Vorgang aus dem Home-Verzeichnis entfernen)

- Versionierung der Metadaten-Dateien:
  - `formatOfMetaBackups=meta.*\\.xml.*+`
  - `numberOfMetaBackups=8` (Anzahl der aufzuhebenden Versionen)

- Error-Handling
  - `err_userHandling=true` (Hinweistext zur Exception anzeigen)
  - `err_linkToPage=../newpages/statischTechnischerHintergrund.jsf` (Hinweislink bei Exception)
  - `err_emailEnabled=false` (Ansprechpartner bei Exception anzeigen)
  - `err_emailAddress1=` (Adresse des ersten Ansprechpartners)
  - `err_emailAddressX=` (Adresse des X-ten Ansprechpartners)

- LDAP-Konfiguration
  - `ldap_use=false`
  - `ldap_cert_root=/usr/local/kitodo/config/cacert.crt`
  - `ldap_cert_pdc=/usr/local/kitodo/config/pdc.crt`
  - `ldap_keystore_password=`
  - `ldap_keystore=/usr/local/kitodo/config/mykeystore.ks`
  - `ldap_url=ldap://localhost:389/`
  - `ldap_nextFreeUnixId=cn\=NextFreeUnixId,dc\=kitodo,dc\=org`
  - `ldap_adminLogin=cn\=Manager,dc\=ldap,dc\=kitodo,dc\=org`
  - `ldap_adminPassword=`
  - `ldap_sslconnection=false`
  - `ldap_useTLS=false`
  - `ldap_readonly=true`
  - `ldap_encryption=SHA`
  - `ldap_AttributeToTest=memberUid`
  - `ldap_ValueOfAttribute=cn\=kitodo\,cn\=groups\,dc\=kitodo\,dc\=org`

- Module aktivieren
  - `show_modulmanager=false` (ModulManager in der Navigation einblenden)
  - `goobiModuleServerPort=8000` (Port für die Modul-Kommunikation)
  - `massImportAllowed=false` (Massendaten-Import aktivieren; erfordert separates Modul)
  - `useWebApi=true` (Schnittstelle zu "command"-Plugins aktivieren)

- Seitenbasierte OCR im Metadateneditor
  - `showOcrButton=false` (OCR im Editor aktivieren)
  - `ocrUrl=` (URL des OCR-Servers mit Parametern)

- Namenskonventionen
  - `ImagePrefix=\\d{8}` (Namenskonvention für Image-Dateien)
  - `ImageSorting=number` (Numerische oder alphanumerische Sortierung)
  - `validateProzessTitelRegex=[\\w-]+` (Zulässige Zeichen für Vorgangstitel)

- Kitodo ContentServer für PDF-Erzeugung
  - `pdfAsDownload=true` (PDF mit externem ContentServer erzeugen)
  - `goobiContentServerUrl=` (URL des externen Kitodo-ContentServers)
  - `goobiContentServerTimeOut=30000` (Timeout für Aufrufe des Kitodo-ContentServers)

- Metadateneditor konfigurieren
  - `MetsEditorDisplayFileManipulation=false` (Seiten in der Paginierungsansicht umsortieren)
  - `MetsEditorDefaultSuffix=jpeg` (Standardverzeichnis für Vorschaubilder)
  - `MetsEditorDefaultPagination=uncounted` (Standardpaginierungswert)
  - `MetsEditorMaxTitleLength=0` (Titel gekürzt anzeigen)
  - `MetsEditorEnableDefaultInitialisation=true` (Standardwerte auch für Unterelemente setzen)
  - `MetsEditorLockingTime=1800000`
  - `useMetadatenvalidierung=true` (Metadateneditor validiert gegen Regelsatz)
  - `batchMaxSize=500` (Maximale Anzahl angezeigter Vorgänge eines Batches)

- Konfiguration für DMS-Export
  - `createSourceFolder=false`
  - `automaticExportWithImages=true` (Image-Verzeichnisse exportieren)
  - `automaticExportWithOcr=true` (OCR-Verzeichnisse exportieren)
  - `exportWithoutTimeLimit=true` (Kein Timeout beim Export)

- ActiveMQ-Schnittstelle konfigurieren
  - `activeMQ.hostURL=failover:(tcp://localhost:61616?closeAsync=false)` (URL des ActiveMQ-Servers)
  - `activeMQ.results.topic=KitodoProduction.ResultMessages.Topic`
  - `activeMQ.results.timeToLive=604800000` (entspricht 7 Tagen in Millisekunden)
  - `activeMQ.createNewProcess.queue=KitodoProduction.CreateNewProcesses.Queue` (Lese-Queue für Kitodo.Production zum Anlegen eines Vorgangs)
  - `activeMQ.finaliseStep.queue=KitodoProduction.FinaliseStep.Queue` (Lese-Queue für Kitodo.Production zum Beenden eines Arbeitsschritts)

- Kitodo internen Taskmanager konfigurieren
 - `taskManager.autoRunLimit=1`
 - `taskManager.inspectionIntervalMillis=2000`
 - `taskManager.keepThreads.failed.count=10`
 - `taskManager.keepThreads.failed.minutes=250`
 - `taskManager.keepThreads.successful.count=3`
 - `taskManager.keepThreads.successful.minutes=20`
 - `taskManager.showInSidebar=true` (vorher bekannt unter `show_taskmanager=true`)
 - `taskManager.showSampleTask=false`

- weitere Parameter
  - `storageCalculationSchedule=-1` (automatische Ermittlung des Speicherbedarfs)
  - `useSwapping=false`
  - `importUseOldConfiguration=false`
  - `ContentServerUrl`
  - `DatabaseAutomaticRefreshList`
  - `DatabaseRefreshSessionWithoutUser`
  - `DatabaseShareHibernateSessionWithUser`
  - `doneDirectoryName`
  - `ExportValidateImages`
  - `MassImportUniqueTitle`
  - `runHotfolder`
  - `TiffHeaderArtists`
  - `useLocalDirectory`
  - `UserForImageReading`
  - `useSimpleAuthentification`

##4. `WEB-INF/classes/log4j.properties` anpassen:

- `log4j.appender.rolling.File=/usr/local/kitodo/logs/kitodo.log`
- `log4j.logger.de.sub.goobi=ERROR, stdout, rolling`
- `log4j.logger.org.goobi=ERROR, stdout, rolling`
- `log4j.logger.ugh=ERROR, stdout, rolling`
- `log4j.rootLogger=ERROR, stdout, rolling`

##5. Schritt:
- Alle `goobi_*.xml` und `modules.xml` aus `WEB-INF/classes/` in das in `goobi_config.properties` angegebene `KonfigurationVerzeichnis` verschieben 

##6. Schritt
- `docket.xsl` aus `WEB-INF/classes/` in das in `goobi_config.properties` angegebene `xsltFolder` verschieben

##7. Schritt:
- Shell-Skripte unter `Goobi/scripts/*.sh` von [Github](https://github.com/kitodo/kitodo-production/tree/kitodo-2.0.0/Goobi/scripts/) an die in `goobi_config.properties` angegebenen Stellen (`script_*`) legen, Ausführungsrechte geben und ggf. anpassen

##8. _Optional_: 
- Verzeichnis `pages/imagesTemp/` in der WebApp als symbolischen Link auf ein temporäres Verzeichnis anlegen
  - Damit Tomcat symbolischen Links folgt, muss auch dessen Konfiguration angepasst werden!

##9. Datei `goobi_projects.xml` im `KonfigurationVerzeichnis` anpassen:

- `<project name="default">` wird als Standard-Projekt verwendet, weitere Projekte können definiert werden
- `<item>/<hide>` definiert das Mapping einzelner Metadatenfelder, wobei "hide"-Felder in der Oberfläche nicht angezeigt, aber dennoch prozessiert werden
  - `from="werk"` speichert Wert in Werkstückeigenschaften, `from="vorlage"` speichert Wert in Vorlageneigenschaften
  - `isdoctype`/`isnotdoctype` bestimmt, ob ein Feld für bestimmte Dokumenttypen angezeigt/nicht angezeigt werden soll; mehrere Dokumenttypen können durch "|" getrennt werden
  - `ughbinding` bestimmt, ob der Wert in der meta.xml gespeichert wird
  - `metadata` bestimmt, in welches Metadatenfeld der Wert gespeichert werden soll
  - `required` definiert Pflichtfelder
  - `docstruct="topstruct"` speichert den Wert im obersten Strukturelement (z.B. mehrbändiges Werk), docstruct="firstchild" speichert den Wert im ersten Kind-Strukturelement (z.B. Band)
- `<processtitle>` bestimmt die Bildungsvorschrift für Vorgangstitel
- `<opac use="true">` definiert, ob ein Katalogimport möglich sein soll
- `<catalogue>` gibt den Standard-Katalog aus goobi_opac.xml an
- `<defaultdoctype>` gibt den voreingestellten Standard-Dokumenttyp aus goobi_opac.xml an
- `<templates use="true"/>`
- `<metadatageneration use="true"/>`
- `<tifheader>` bestimmt die Bildungsvorschrift der TIF-Header
- `<dmsImport/>`
- `<validate>` bestimmt Validierungs- und Umformungsregeln für einzelne Metadatenfelder
  - `docstruct` (Regel trifft nur auf bestimmte Dokumenttypen zu)
  - `metadata` (Regel trifft nur auf bestimmtes Metadatenfeld zu)
  - `startswith` (Metadatenfeld beginnt mit dieser Zeichenfolge)
  - `endswith` (Metadatenfeld endet mit dieser Zeichenfolge)
  - `createelementfrom` (Namen der zusammenzuführenden Metadatenfelder)

##10. Schritt:
- Datei `goobi_metadataDisplayRules.xml` im `KonfigurationVerzeichnis` anpassen

##11. Schritt:
- Datei `goobi_processProperties.xml` im `KonfigurationVerzeichnis` anpassen

##12. Schritt:
- Datei `goobi_digitalCollections.xml` im `KonfigurationVerzeichnis` anpassen

# Plugins installieren

##1. OPAC-Import-Plugin
- Datei `PicaPlugin.jar` aus dem `plugin/opac` Unterverzeichnis der deployten Kitodo Anwendung im Tomcat in das Unterverzeichnis `opac` des in `goobi_config.properties` angegebenen `pluginFolder` kopieren
- `goobi_opac.xml` im KonfigurationVerzeichnis anpassen
 - Überprüfen, ob eigener Verbundkatalog in `<catalogue>` definiert ist
 - `<doctypes>` nach Bedarf um eigene Dokumenttypen aus PICA 0500/002@ ergänzen
 - `<beautify>` nach Bedarf um eigene Konditionen ergänzen

##2. Pica-Massimport-Plugin
- Datei `PicaMassImport.jar` aus dem `plugin/import` Unterverzeichnis der deployten Kitodo Anwendung im Tomcat in das Unterverzeichnis `import` des in `goobi_config.properties` angegebenen `pluginFolder` kopieren

