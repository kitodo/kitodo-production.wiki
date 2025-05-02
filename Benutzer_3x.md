# Einleitung

Benutzer können von Administratoren angelegt werden. Dies ist möglich unter dem Dashboard Eintrag Benutzer. Die Einstiegsseite bietet eine Übersichtstabelle über bereits vorhandene Benutzer (die Benutzernamen wurden im Beispiel entfernt). Die inaktiv geschalteten Nutzer sind ausgegraut.

![benutzer_liste](https://github.com/user-attachments/assets/56e2b06a-bb12-4887-9333-7531bcf0ae24)

Über den Link *Neu+* rechts oben öffnet sich ein Dropdown-Feld, in dem es einen Eintrag zum Anlegen eines neuen Benutzers gibt (Näheres dazu weiter unten):

![neuer_benutzer](https://github.com/user-attachments/assets/67a56849-7f63-4e3a-9723-0ebda0ebd1d9)

Die letzte Spalte der Übersichtstabelle bietet eine Auswahl folgender Aktionen:


| Symbol | Aktion | Beschreibung | 
| ------------- | ------------- | ----- |
|![benutzer_buttons_bearbeiten](https://github.com/user-attachments/assets/7ae96381-d89e-4d90-a8c5-fe7b189b08b0)| Benutzer bearbeiten | Es öffnet sich ein Formular, in dem die Angaben der Benutzer bearbeitet werden können. Das Formular ist identisch mit dem zum Anlegen eines neuen Benutzers. |
|![benutzer_buttons_aufgaben](https://github.com/user-attachments/assets/a5131881-cec2-4fd1-a78b-c4ca8fcaa21e)| Aufgaben zurücksetzen | Wenn der ausgewählte Nutzer Aufgaben in Bearbeitung hat, kann hier der Status der jeweiligen Aufgabe zurückgesetzt werden, ansonsten ist der Button ausgegraut. |
|![benutzer_buttons_löschen](https://github.com/user-attachments/assets/cc37156b-e5cd-40b4-aa2b-d939a16a3350)| Benutzerprofil löschen | Das aktuelle Benutzerprofil wird gelöscht.|

# Benutzer bearbeiten

Benutzereinstellungen können jederzeit bearbeitet werden. Dazu gehören unter anderem die Zuweisung neuer Projekte und die Zuweisung neuer Benutzergruppen. Der Ablauf ähnelt dem des Anlegen neuer Benutzer, weshalb auf den folgenden Abschnitt verwiesen wird.

# Neuen Benutzer anlegen

Wird ein neuer Benutzer über den Link *Neuen Benutzer* angelegt, müssen einige Felder ausgefüllt werden. Pflichtfelder sind mit einem Sternchen markiert. Es folgt eine Beschreibung der auszufüllenden Felder.

![neuer_benutzer_uebersicht](https://github.com/user-attachments/assets/515dc2f5-71d4-43dd-bf74-b4cbd207b9ef)


| Details       | Beschreibung  |
| ------------- | ------------- |
| Nachname | Realer Nachname des Benutzers | 
| Vorname | Realer Vorname des Benutzers | 
| Standort | Ort, an dem die Tätigkeit ausgeführt wird | 
| LDAP login | Sofern Kitodo an ein LDAP angebunden ist, wird hier das Login für diesen Nutzer hinterlegt |
| Benutzerkonto aktiv | Über diesen Schieber wird gesteuert, ob ein Benutzerkonto aktiv ist (andernfalls wird es ausgegraut in der Benutzerliste angezeigt und der Nutzer kann das Konto nicht aktiv nutzen | 
| LDAP-Konfiguration schreiben | Button wird erst aktiv, wenn eine LDAP-Gruppe im entsprechenden Feld eingetragen wird | 
| Login | Kürzel bzw. Name für die Benutzeranmeldung | 
| Passwort | Passwort für die Benutzeranmeldung, sollte vom Benutzer nach der Erstanmeldung selbst geändert werden (im Nutzerkonto gibt es einen Button Passwort zurücksetzen) |
| Neues Passwort bestätigen | Das initiale Passwort wird noch einmal abgefragt, um Tippfehler zu vermeiden |
| Tabellengröße | Bestimmt, wieviel Einträge in einer Liste pro Seite angezeigt werden (z.B. Aufgaben, Vorgänge etc.)  | 
| LDAP-Gruppe | Auswahl der entsprechenden LDAP-Gruppe(n) - Voraussetzung: Anlegen der LDAP-Gruppen. Wenn in der Konfigurationsdatei Konfiguration.properties die LDAP-Option ausgeschaltet wurde, muss hier keine Auswahl erfolgen. |
| Sprache für Metadaten | Die maßgebliche Sprache für die Metadaten - Voraussetzung: Die Sprache muss in der Metadatenkonfiguration definiert sein. Von der Konfiguration leitet sich ebenfalls ab, was an dieser Stelle eingetragen werden kann (meist ist ‚de’ eine gute Lösung). Diese Einstellung bestimmt die Sprache in der die Felder im Metadateneditor angezeigt werden. |
| Benutzerkonto aktiv | Gibt an, ob der Benutzer aktiv ist, d.h aktuell im System arbeiten darf, oder nicht. Das Deaktivieren von Benutzern eignet sich für Personen, die nicht (mehr) im System arbeiten (z.B. Mitarbeiter abgeschlossener Projekte), deren Daten aber noch vorgehalten werden sollen. |
| Massendownload | Mit dieser Berechtigung ist ein Benutzer in der Lage, mehrere Vorgänge gleichzeitig zu übernehmen und zu bearbeiten, was bspw. bei der Imagenachbearbeitung (Stapelverarbeitung von Titeln etc.) von Vorteil sein kann. |
| Benutzergruppen | Per Mausklick auf den Link öffnet sich ein Fenster mit den aktuell verfügbaren Benutzergruppen - Voraussetzung: [Anlegen der gewünschten Benutzergruppen](https://github.com/kitodo/kitodo-production/wiki/Bearbeitung-Benutzergruppen). Durch Klick auf den Button *Übernehmen* ![](images/Icon_Benutzergruppe_hinzufuegen.jpg) wird die betreffende Benutzergruppe dem Benutzer zugewiesen; es können mehrere Benutzergruppen in einem Zuge gewählt werden. Übernommen werden diese Benutzergruppen erst nach dem Schließen des externen Fensters über den Link 'schließen’. |
| Projekte | Per Mausklick auf den Link öffnet sich ein Fenster mit den aktuell verfügbaren Projekten - Voraussetzung: [Anlegen der gewünschten Projekte](https://github.com/kitodo/kitodo-production/wiki/Bearbeitung-Projekte). Durch Klick auf den Button *Übernehmen* ![](images/Icon_Benutzergruppe_hinzufuegen.jpg) wird das betreffende Projekt dem Benutzer zugewiesen; es können mehrere Projekte in einem Zuge ausgewählt werden. Übernommen werden diese Projekte erst nach dem Schließen des externen Fensters über den Link 'schließen’. |