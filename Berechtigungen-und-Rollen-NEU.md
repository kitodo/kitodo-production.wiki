
In Kitodo.Production werden **Berechtigungen** für die Nutzung der Software in **Rollen** zusammengefasst. Bei der Konzeption von Rollen durch das Zuordnen von konkreten Berechtigungen für einzelne Arbeitsschritte sollte der Leitgedanke weniger eine konkrete Person mit allen Aufgabenfacetten in der eigenen Einrichtung sein, sondern das Zerlegen des gesamten Digitalisierungsprozesses in die wesentlichen sich klar unterscheidenden Aufgabenbereiche. In der Beispielkonfiguration, die man bei Erstinstallation in Kitodo.Production vorfindet, finden sich neben einer Rolle **Administration** mit uneingeschränkten Berechtigungen die 3 Rollen **Scannen**, **Metadatenbearbeitung** und **Vorgangsverwaltung** mit jeweils einer Auswahl der dafür notwendigen Berechtigungen. Beim sich anschließenden Anlegen von konkreten Benutzer:innen für die Arbeit mit Kitodo.Production werden sich oft Kombinationen von Rollen ergeben - wie z.B. eine Kombination von Vorgangsverwaltung und Metadatenbearbeitung für eine Projektleitung, während z.B. eine studentische Hilfskraft nur mit der Metadatenbearbeitung beauftragt wird. 

In der **Konfigurationsmaske für die Rollen** findet sich eine Unterscheidung von **Globalen Berechtigungen** und **Mandantberechtigungen**, da Kitodo.Production als mandantenfähige Software konzipiert wurde. Man kann also z.B. als Dienstleister für mehrere Einrichtungen in einer Installation mehr als eine Einrichtung (= **Mandant**) konfigurieren mit komplett unterschiedlichen Rollen, Workflows und Importkonfigurationen. Es muss für diese Zielvorstellung also mindestens einen Benutzer mit der Rolle Administration geben, der über globale Rechte rund um die Anlage von Mandanten verfügt. _Vergleichbares gilt für die Berechtigungen rund um einen zentralen LDAP-Server, den sog. Taskmanager, Aufgaben rund um den Index. Für weitere administrative Aufgaben sind Berechtigungen vorgesehen, die einen Überblick über die gesamte Installation erlauben (wie z.B. "Alle Benutzer anzeigen"), aber für die konkrete Arbeit mit einem einzelnen Mandanten keine Auswirkungen haben._ So konzentriert sich dieser Teil der Dokumentation auf die Konfiguration für einen einzelnen Mandanten. 

In der folgenden Tabelle werden alle in Kitodo.Production 3 aktuell verfügbaren Berechtigungen aufgelistet und erläutert. In der letzten Spalte wird gekennzeichnet, ob sie in drei Rollen der Beispielkonfiguration - Scannen, Metadatenbearbeitung und Vorgangsverwaltung - zugeordnet wurden. 

Siehe auch -rausnehmen?
* [SLUB Dresden Rollen](https://github.com/kitodo/kitodo-production/wiki/SLUB-Dresden-Rollen)
* [Rechte (Berechtigungen) und Rollen](https://github.com/kitodo/kitodo-production/wiki/Rechte-(Berechtigungen)-und-Rollen)


Berechtigung | Beschreibung
-------- | --------
Abbildungsdatei anzeigen | Es werden die Abbildungsdateien (Import) angezeigt. 
Abbildungsdatei bearbeiten | Die Abbildungsdateien (Import) können bearbeitet werden. 
Abbildungsdatei hinzufügen | Die Abbildungsdateien (Import) können hinzufügen werden. 
Abbildungsdatei löschen | Die Abbildungsdateien (Import) können gelöscht werden. 
Alle Abbildungsdateien anzeigen | Es werden alle Abbildungsdateien (Import) angezeigt.  
Alle Aufgaben anzeigen | Es wird die Aufgabenliste "Alle Aufgaben" angezeigt.
Alle Batches anzeigen | - 
Alle Benutzer anzeigen | - 
Alle Berechtigungen anzeigen | - 
Alle Importkonfigurationen anzeigen | - 
Alle Laufzetteln anzeigen | - 
Alle LDAP-Gruppen anzeigen | - 
Alle LDAP-Server anzeigen | - 
Alle Mandanten anzeigen | - 
Alle Produktionsvorlagen anzeigen | Es werden alle Produktionsvorlagen angezeigt. Diese Berechtigung ist notwendig, um Produktionsvorlagen konfigurieren zu können.
Alle Projekte anzeigen | Der Reiter "Projekt" wird angezeigt. 
Alle Regelsätze anzeigen | Es werden alle Regelsätze angezeigt. Diese Berechtigung ist notwendig, um Regelsätze konfigurieren zu können.
Alle Rollen anzeigen | - 
Alle Vorgänge anzeigen | Es wird die Vorgangsliste "Alle Vorgänge" angezeigt. Dies wird benötigt, um Zeitungen und Zeitschriftenbände anzulegen. 
Alle Workflows anzeigen | - 
Aufgabe anzeigen | - 
Aufgabe bearbeiten | - 
Aufgabe durchführen | - 
Aufgabe hinzufügen | - 
Aufgabe löschen | - 
Aufgaben zurücksetzen | - 
Aufgaben zuweisen | - 
Aufgaben überschreiben | - 
Aufgaben überwachen | - 
Batch anzeigen | - 
Batch bearbeiten | - 
Batch hinzufügen | - 
Batch löschen | - 
Benutzer anzeigen | - 
Benutzer bearbeiten | - 
Benutzer hinzufügen | - 
Benutzer löschen | - 
Berechtigung anzeigen | - 
Berechtigung bearbeiten | - 
Berechtigung hinzufügen | - 
Berechtigung löschen | - 
Datenbankstatistik anzeigen | Es wird die Datenbankstatistik auf dem Desktop angezeigt. 
editIndex | - 
Images des Vorgangs anzeigen | - 
Images des Vorgangs bearbeiten | Es wird der Action-Button "ins Homeverzeichnis verlinken" angezeigt. 
Importkonfiguration anzeigen | - 
Importkonfiguration bearbeiten | - 
Importkonfiguration hinzufügen | - 
Importkonfiguration löschen | - 
Index einsehen | Es wird die Systemseite "Indexierung" auf dem Desktop angezeigt. 
KitodoScript ausführen | Die KitodoScripte können angewendet werden. 
Laufzettel anzeigen | - 
Laufzettel bearbeiten | - 
Laufzettel hinzufügen | - 
Laufzettel löschen | - 
LDAP-Gruppe anzeigen | - 
LDAP-Gruppe bearbeiten | - 
LDAP-Gruppe hinzufügen | - 
LDAP-Gruppe löschen | - 
LDAP-Server anzeigen | - 
LDAP-Server bearbeiten | - 
LDAP-Server hinzufügen | - 
LDAP-Server löschen | - 
Mandant anzeigen | - 
Mandant bearbeiten | - 
Mandanten hinzufügen | - 
Mandanten löschen | - 
Medien hochladen | bewirkt bei Auswahl einer Datei und rechter Maustaste Menuoption "Medien hochladen" in Galerie/Strukturbaum: Schritt 1 - Position festlegen (vor/hinter gewählter Datei) und Auswahl von Datei(en) im Explorer; Schritt 2 - "Hochladen" bewirkt das tatsächliche Uploaden samt der automatischen Generierung aller konfigurierten Arbeitsdateien (Metadateneditor) und ggf. sonstiger Derivate
Medien löschen | bewirkt bei Auswahl einer Datei und rechter Maustaste Menuoption "Element entfernen" in Galerie/Strukturbaum: Datei(en) wird/werden im Filesystem unwiederbringlich gelöscht nach dem Auslösen des Speicherns - es finden keine Anpassungen in der Benennung der Folgedateien statt; die ausgewählte(n) Datei(en) wird/werden in allen im Projekt konfigurierten Unterordnern für die Bilder gelöscht 
Metadaten des Vorgangs anzeigen | Editiermodus im Metadateneditor 
Metadaten des Vorgangs bearbeiten | "viewMode" im Metadateneditor 
Migrationsseite anzeigen | - 
Paginierung des Vorgangs anzeigen | Editiermodus im Metadateneditor, Paginierung anzeigen im Metadateneditor 
Paginierung des Vorgangs bearbeiten | Editiermodus im Metadateneditor, Paginierung hinzufügen im Metadateneditor
Produktionsvorlage anzeigen | - 
Produktionsvorlage bearbeiten | - 
Produktionsvorlage hinzufügen | - 
Produktionsvorlage löschen | - 
Projekt anzeigen | - 
Projekt bearbeiten | - 
Projekt hinzufügen | - 
Projekt löschen | - 
Rechtliches anzeigen | - 
Regelsatz anzeigen | - 
Regelsatz bearbeiten | - 
Regelsatz hinzufügen | - 
Regelsatz löschen | - 
Rolle anzeigen | - 
Rolle bearbeiten | - 
Rolle hinzufügen | - 
Rolle löschen | - 
Spalten konfigurieren | Konfiguration der angezeigten Spalten in den Listen "Alle Vorgänge" und "Alle Aufgaben". 
Strukturdaten des Vorgangs anzeigen | "viewMode" im Metadateneditor 
Strukturdaten des Vorgangs bearbeiten | Editiermodus im Metadateneditor, Strukturelemente hinzufügen im Metadateneditor 
Taskmanager anzeigen | - 
Vorgang anzeigen | "viewMode" beim Vorgang bearbeiten
Vorgang bearbeiten | Die Vorgangseigenschaften können bearbeitet werden. Es wird zum Anlegen von Vorgängen benötigt, da ansonsten die Katalogsuche nicht angezeigt wird, nachdem auf + geklickt wurde. 
Vorgang exportieren | Das Icon zum Exportieren von Vorgängen wird in der Vorgangsliste angezeigt.
Vorgang hinzufügen | Das Icon zum Anlegen von Vorgängen wird in der Vorgangsliste angezeigt. 
Vorgang löschen | Das Icon zum Löschen von Vorgängen wird in der Vorgangsliste angezeigt. 
Workflow anzeigen | - 
Workflow bearbeiten | - 
Workflow hinzufügen | - 
Workflow löschen | - 
