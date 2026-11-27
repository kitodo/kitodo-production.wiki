In Kitodo.Production werden **Berechtigungen** für die Nutzung der Software in **Rollen** zusammengefasst. Bei der Konzeption von Rollen sollte der Leitgedanke weniger eine konkrete Person mit allen ihren Aufgabenfacetten in der eigenen Einrichtung sein, sondern das Zerlegen des gesamten Digitalisierungsablaufes in die wesentlichen, sich klar unterscheidenden Aufgabenbereiche.

Eine Rolle erlaubt

1. bestimmte Workflowschritte zu übernehmen (zuzuordnen im Workfloweditor in der Registrierkarte „Berechtigungen“)
2. bestimmte Programmfunktionen zu bedienen (zuzuordnen in den Rollen-Einstellungen)

Beide Wirkbereiche einer Rolle müssen zusammen gedacht werden. Eine Person in einer Rolle, die bestimmte Aufgaben übernehmen soll, muss auch die dazu passenden Berechtigungen haben, etwa die Aufgabenliste anzeigen und Aufgabe übernehmen dürfen, und aufgabenspezifisch weitere Berechtigungen. Darüber hinaus wird es in den meisten Installationen Rollen geben, die nur dazu angelegt wurden, zu reglementierende Funktionalität freizugeben, ohne dass diese Rollen im Workflow verwendet werden. 

Die _Beispielkonfiguration_, die man bei Erstinstallation in Kitodo.Production vorfindet, ist exemplarisch zu verstehen. Die Rollenkonfiguration kann auch völlig anders aussehen. In der Beispielkonfiguration finden sich neben einer Rolle **Administration** mit uneingeschränkten Berechtigungen die 4 Rollen **Benutzerverwaltung** (B), **Scannen** (S), **Metadatenbearbeitung** (M) und **Vorgangsverwaltung** (V) mit jeweils einer Auswahl der dafür notwendigen Berechtigungen. Beim sich anschließenden Anlegen von konkreten Benutzer:innen für die Arbeit mit Kitodo.Production werden sich oft Kombinationen von Rollen ergeben - wie z.B. eine Kombination von Benutzerverwaltung, Vorgangsverwaltung und Metadatenbearbeitung für eine Projektleitung, während z.B. eine studentische Hilfskraft nur mit der Metadatenbearbeitung beauftragt wird. 

In der **Konfigurationsmaske für die Rollen** findet sich eine Unterscheidung von **Globalen Berechtigungen** und **Mandantberechtigungen**, da Kitodo.Production als mandantenfähige Software konzipiert wurde. Man kann also z.B. als Dienstleister für mehrere Einrichtungen in einer Installation mehrere **Mandanten**) konfigurieren mit komplett unterschiedlichen Rollen, Workflows und Importkonfigurationen. Es muss für diese Zielvorstellung also mindestens einen Benutzer mit der Rolle Administration geben, der über globale Rechte rund um die Anlage von Mandanten verfügt. Vergleichbares gilt für die Berechtigungen rund um einen zentralen LDAP-Server, LDAP-Gruppen, den sog. Taskmanager, das Anstoßen einer Neuindexierung oder der Migration von Vorgängen aus Kitodo.Production 2. Für weitere administrative Aufgaben sind Berechtigungen vorgesehen, die einen Überblick über die gesamte Installation erlauben (wie z.B. "Alle Benutzer anzeigen"). Dieser Teil der Dokumentation konzentriert sich aber auf die Konfiguration eines Rollenkonzeptes für einen einzelnen Mandanten. 
In der folgenden Tabelle werden alle in Kitodo.Production 3 aktuell verfügbaren Berechtigungen aufgelistet und erläutert. In der letzten Spalte wird gekennzeichnet, ob sie in den 4 Rollen der Beispielkonfiguration - **Benutzerverwaltung (B), Scannen (S), Metadatenbearbeitung (M) und Vorgangsverwaltung (V)** - zugeordnet wurden. 

Für ein differenzierteres Rollenkonzept siehe auch [SLUB Dresden Rollen](https://github.com/kitodo/kitodo-production/wiki/SLUB-Dresden-Rollen).
<!-- * [Rechte (Berechtigungen) und Rollen](https://github.com/kitodo/kitodo-production/wiki/Rechte-(Berechtigungen)-und-Rollen) -->


Berechtigungen nach Themen | Beschreibung | Verwendung in den Bespielrollen
-------- | -------- | -------
**Abbildungsdatei** anzeigen, Abbildungsdatei bearbeiten, Abbildungsdatei hinzufügen, Abbildungsdatei löschen, Alle Abbildungsdateien anzeigen | Berechtigungen für eine oder mehrere Abbildungsdatei(e)n innerhalb der systembibliothekarischen **Projektkonfiguration**. Im Tab **Abbildungsdateien** wird die für den Import aus dem jeweiligen Quellsysem zuständige xsl-Datei mit ihrem Dateinamen auf eine sprechende Bezeichnung gemappt und in einem nächsten Schritt mit dieser Bezeichnung im Tab **Importkonfiguration** mit weiteren Parametern verknüpft. | -
Alle **Aufgaben** anzeigen  | Es wird die Aufgabenliste "Alle Aufgaben" angezeigt und es können die Aufgaben über diese Liste angenommen werden. | V, S, M
**Aufgabe bearbeiten** | Editiermodus bei der einzelnen Aufgabe in der **Aufgabenliste**- Änderung des Status (offen/gesperrt/in Bearbeitung usw.) und/oder Änderung in der Rollenzuordnung; in der **Vorgangsliste** lässt sich der Status über Pfeile verändern -  kann beispielsweise nützlich sein, wenn Vorgang gesperrt durch andere/n Mitarbeiter:in o.ä. | V
**Aufgabe anzeigen** | aktuell keine funktionale Bedeutung | - 
**Aufgabe durchführen** | aktuell keine funktionale Bedeutung | - 
**Aufgabe hinzufügen** | aktuell keine funktionale Bedeutung | - 
**Aufgabe löschen** | Mit dieser Berechtigung kann in einem einzelnen Vorgang eine Aufgabe in der Aufgabenliste, die über den Editiermodus von der Vorgangsliste zu erreichen ist, gelöscht werden. | - 
**Aufgaben zurücksetzen** | Mit dieser Berechtigung können in der Liste der BenutzerInnen alle offenen Aufgaben der ausgewählten Person wieder auf offen gesetzt werden oder eine einzelne Aufgabe in der Aufgabenliste (z.B. bei Krankheit/Urlaub) kann im Status verändert werden| - 
**Aufgaben zuweisen** |aktuell keine funktionale Bedeutung| - 
**Aufgaben überschreiben** | aktuell keine funktionale Bedeutung | - 
**Aufgaben überwachen** | aktuell keine funktionale Bedeutung | -
Alle **Batches** anzeigen, Batch anzeigen, Batch bearbeiten, Batch hinzufügen, Batch löschen | Mit der Konfiguration dieser Berechtigungen taucht neben der Vorgangsliste ein Tab **Batches** auf mit Selektionsmöglichkeit für Vorgänge und auszuwählenden Aktionen für die jeweilige Selektion (Gesamten Batch ins DMS exportieren, Vorgänge des/der ausgewählten Batches laden, Alle Vorgänge laden, Laufzettel drucken, Eigenschaft bearbeiten, Batch löschen - ggf. keine herausgehobene Alltagsbedeutung mehr im Alltag von Kitodo.Production 3)  
Alle **Benutzer** anzeigen, Benutzer bearbeiten, Benutzer anzeigen, Benutzer hinzufügen, Benutzer löschen | Zum Anlegen von Benutzer:innen in der allgemeinen Benutzerverwaltung | B
Alle **Berechtigungen anzeigen, Berechtigung anzeigen, Berechtigung bearbeiten, Berechtigung hinzufügen, Berechtigung löschen**  | Ausschließlich Globale Berechtigungen für sehr spezifische Bedingungen in der Systemverwaltung - keine Relevanz für Arbeit in einem Mandanten |- 
**Datenbankstatistik** anzeigen | Globale Berechtigung, die das Aufscheinen der Datenbankstatistik auf dem Startbildschirm auslöst
**Images des Vorgangs anzeigen** |  Bei Fehlen dieses und weiterer Rechte kann ggf. die Galerie im Metadateneditor eingeklappt sein.  | S, M
**Images des Vorgangs bearbeiten** | Es wird der Action-Button "ins Homeverzeichnis verlinken" in Aufgaben- und Vorgangsliste angezeigt. | S, M
Alle **Importkonfigurationen** anzeigen, Importkonfiguration anzeigen, Importkonfiguration bearbeiten, Importkonfiguration hinzufügen, Importkonfiguration löschen  | systembibliothekarische Konfiguration des Importes von Metadaten zu Vorgängen aus ggf. unterschiedlichen Quellsystemen (Verbundkatalog, Kalliope usw.) ... siehe Link
**Importkonfiguration setzen** | Spezielle Berechtigung, um für den Reimport von Katalogdaten bei älteren Vorgängen die benötigte Katalogquelle in der Datenbank festzuhalten | M
**Index** einsehen | Es werden im Tab **Indexierung** im Menu "System" Informationen zum Stand der verschiedenen Indizes gezeigt 
**editIndex** | Anstoßen einer Neuindexierung ermöglichen im Tab Indexierung im Menu System (Adminaufgabe!)
**KitodoScript** ausführen | Die KitodoScripte können auf eine Selektion in der Vorgangsliste angewendet werden - siehe Link ...
Alle **Laufzettel** anzeigen, Laufzettel anzeigen, Laufzettel bearbeiten, Laufzettel hinzufügen, Laufzettel löschen  | Berechtigungen für die systembibliothekarische Konfiguration eines allgemeinen oder unterschiedlicher Laufzettel(s) mit ausgewählten Meta- und Vorgangsdaten für Vorgänge in **Projekten** -
Alle **LDAP-Server** anzeigen, LDAP-Server anzeigen, LDAP-Server bearbeiten, LDAP-Server hinzufügen, LDAP-Server löschen  | Berechtigungen für die Systemadministration für den "LDAP-Server" zur Benutzeranmeldung im Konfigurationstab im Menu "Benutzer" 
Alle **Mandanten** anzeigen, Mandant anzeigen, Mandant bearbeiten, Mandanten hinzufügen, Mandanten löschen | (überwiegend) Globale Berechtigungen zum Anlegen und Konfigurieren von Mandanten für selbständige Organisationseinheiten 
**Medien hochladen** | bewirkt bei Auswahl einer Datei und rechter Maustaste Menuoption "Medien hochladen" in Galerie/Strukturbaum: Schritt 1 - Position festlegen (vor/hinter gewählter Datei) und Auswahl von Datei(en) im Explorer; Schritt 2 - "Hochladen" bewirkt das tatsächliche Uploaden samt der automatischen Generierung aller konfigurierten Arbeitsdateien (Metadateneditor) und ggf. sonstiger Derivate | ggf. M
**Medien löschen** | bewirkt bei Auswahl einer Datei und rechter Maustaste Menuoption "Element entfernen" in Galerie/Strukturbaum: Datei(en) wird/werden im Filesystem unwiederbringlich gelöscht nach dem Auslösen des Speicherns - es finden keine Anpassungen in der Benennung der Folgedateien statt; die ausgewählte(n) Datei(en) wird/werden in allen im Projekt konfigurierten Unterordnern für die Bilder gelöscht | ggf. M
**Medien umbenennen** | Button für das Umbenennen von Dateien nach Löschen oder Hochladen von Medien über den Metadateneditor in der für die Installation  vorgegebenen Syntax für die Dateinamen (steckt in kitodo_config.properties), um eine fortlaufende Benennung zu erreichen, die der logischen Seitenordnung entspricht. | ggf. M
**Metadaten des Vorgangs aktualisieren** | Reimport der Katalogdaten auslösen | M
**Metadaten des Vorgangs anzeigen** | "viewMode" im Metadateneditor | M
**Metadaten des Vorgangs bearbeiten** | Editiermodus im Metadateneditor | M
**Migrationsseite anzeigen** | Globale Berechtigung - zur Auswahl von auszulösenden Teilschritten für eine Migration von Vorgängen aus Kitodo.Production 2 im Menu System
**OCR-D-Workflow** zuweisen | Diese Berechtigung erlaubt es einem User, in der Oberfläche einer Produktionsvorlage oder einem Vorgang einen "OCR-D-Workflow" zuzuweisen. Bei diesen Workflows handelt es sich, die auf dem Kitodo-Server liegen müssen und die bestimmte für OCR-D benötigte Parameter bündeln. 
**Paginierung** des Vorgangs anzeigen, Paginierung des Vorgangs bearbeiten | Paginierung anzeigen & hinzufügen/bearbeiten im Editiermodus  des Metadateneditors | M
Alle **Produktionsvorlagen** anzeigen, Produktionsvorlage anzeigen, Produktionsvorlage bearbeiten, Produktionsvorlage hinzufügen, Produktionsvorlage löschen | Innerhalb der systembibliothekarischen Konfiguration eines Projektes wird in der **Produktionsvorlage** ein Workflow, ein Regelsatz, ein Laufzettel mit einem oder mehreren Projekten verknüpft
Alle **Projekte** anzeigen, Projekt anzeigen, Projekt bearbeiten, Projekt hinzufügen, Projekt löschen | Berechtigungen für die systembibliothekarische Konfiguration unterschiedlicher Projekte mit Exportverzeichnis, METS-Parametern für fileGrps, Verknüpfung zu Produktionsvorlagen und Importkonfiguration(en)
**Alle Projekte anzeigen** | Voraussetzung für das Anlegen von Vorgängen über das Pluszeichen beim Projekt | V
**Rechtliches** anzeigen | Globale Berechtigung, um im Tab "Rechtliches" im Systemmenu Texte in html-Syntax für die Buttons Datenschutz, Impressum und Nutzungsbedingungen (s. unten rechts im Basislayout) zu hinterlegen
Alle **Regelsätze anzeigen**, Regelsatz anzeigen, Regelsatz bearbeiten, Regelsatz hinzufügen, Regelsatz löschen   |  Systembibliothekarische Konfiguration der Regelsätze 
Alle **Rollen** anzeigen, Rolle anzeigen | Zum Auswählen von Rollen in der allgemeinen Benutzerverwaltung - | B
**Rolle** bearbeiten, Rolle hinzufügen, Rolle löschen | Systembibliothekarische Konfiguration der Rollen | - 
**Spalten konfigurieren** | Konfigurationsmöglichkeit der angezeigten Spalten in den Listen "Alle Vorgänge" und "Alle Aufgaben" für die Benutzer:innen. | S, V, M
**Strukturdaten** des Vorgangs anzeigen, Strukturdaten des Vorgangs bearbeiten | Berechtigungen zum Anzeigen und Anlegen von Strukturelementen im Metadateneditor | M
**Taskmanager** anzeigen | Globale Berechtigung - zur Anzeige von Informationen nach dem Export (Metadaten nicht valide, keine Bilder vorhanden usw.)
**Verknüpfungen mit Vorgängen nicht zugewiesener Projekte erstellen** | Berechtigung um Bände mehrteiliger Werke / Zeitschriften über Projektgrenzen hinweg zur Überordnung zu verknüpfen | V
Alle **Vorgänge** anzeigen | Es wird die Vorgangsliste "Alle Vorgänge" angezeigt. Diese Liste wird benötigt, um Zeitungen und Zeitschriftenbände anzulegen.  | ggf. M, V
**Vorgang anzeigen** | "viewMode" als Basis für das Bearbeiten eines Vorgangs | M
**Vorgang bearbeiten** | Die Vorgangseigenschaften können bearbeitet werden. Es wird zum Anlegen von Vorgängen benötigt, da ansonsten die Katalogsuche nicht angezeigt wird, nachdem auf + geklickt wurde. | V
**Vorgang exportieren** | Das Icon zum Exportieren von Vorgängen wird in der Vorgangsliste angezeigt. | V, ggf. M
**Vorgang hinzufügen** | Das Icon zum Anlegen von Vorgängen wird in der Vorgangsliste angezeigt. | V
**Vorgang löschen** | Das Icon zum Löschen von Vorgängen wird in der Vorgangsliste angezeigt. | V
Alle **Workflows** anzeigen, Workflow anzeigen, Workflow bearbeiten,  Workflow hinzufügen, Workflow löschen  | Berechtigungen für die systembibliothekarische Konfiguration individueller Workflows - siehe .... - 




