# 🚧 Seite in Bearbeitung 🚧

***


Die Suche nach Prozessen und Aufgaben in der Produktion wurde ab Version 3.9 grundlegend überarbeitet. So finden Sie Prozesse und Aufgaben in den aktuellen Versionen:

# Eine kurze Einführung zur Funktionsweise der Suche

Die Suche wird vom Filterdienst durchgeführt. Für die Vorgangssuche wird eine Suchmaschine verwendet. Diese muss mit den Metadaten der Prozesse gefüttert werden, um zu funktionieren. Dieser Vorgang wird als Indexierung bezeichnet. Die Aufgabe der Suchmaschine ist einfach: Sie verwaltet einen Index, vergleichbar mit dem Nachschlagewerk am Ende eines gut geschriebenen Buches, das für jedes Schlüsselwort die entsprechenden Seitenzahlen auflistet. Ähnlich funktioniert der Index einer Suchmaschine: Er listet für jeden möglichen Suchbegriff (Token) die relevanten Vorgänge auf. Wenn das Wort _jeweiligen_ in den Vorgängen 23 und 42 vorkommt, liefert der Index bei der Suche nach `jeweiligen` die Vorgänge 23 und 42 zurück. Der Index kennt weder Mandanten, Projekte noch abgeschlossene Vorgänge. Er übergibt seine Ergebnisse an eine Datenbankabfrage, die dazu dient, die Suchergebnisse zu verfeinern und weitere Bedingungen anzuwenden, beispielsweise die Ergebnisse auf Projekte zu beschränken, denen der aktuelle Benutzende zugeordnet ist.

## Suchbegriffe (Token)

**Standardstichworte** umfassen die ID (die auch ohne Präfix `id:` gesucht werden kann), Kommentare und Metadaten. Letztere müssen jeweils mindestens drei Zeichen lang sein.  
**Titelstichworte** sind etwas Besonderes, da der Vorgangstitel wichtig ist. Token sind Gruppen aufeinanderfolgender Buchstaben oder Zahlen ohne Längenbegrenzung, wobei jeder Anfang ein Token ist. Dies ermöglicht automatisch eine rechtsbündige Suche, ohne angehängtes `*`.  
**Projektstichworte** umfassen die Projektnamensworte, die mindestens drei Zeichen lang sind.  
**Batchstichworte** umfassen die Batchnummer und die Worte des Batchnamens (falls vorhanden), die mindestens drei Zeichen lang sind.  
**Aufgabenstichworte** umfassen die Aufgabentitelworte, die mindestens drei Zeichen lang sind.

## Schlussfolgerungen und Abhängigkeiten

Um Beliebigkeit zu vermeiden, d. h. Indexeinträge, die ohnehin alle oder fast alle Vorgänge auflisten, werden Indexbegriffe mit weniger als drei Zeichen wie _in_, _ja_, _du_, _WC_ oder _wo_ ausgeschlossen. Das bedeutet, dass die Suche nach „in“ immer 0 Treffer liefert (mit Ausnahme von Treffern aus Titeln, für die besondere gelten, mehr dazu unten). Dies ist eine individuelle Designentscheidung, die bei Bedarf umprogrammiert werden könnte.

Der Index in seiner Grundform kann weder nach ähnlichen Begriffen noch nach verkürzten Suchergebnissen suchen. Letzteres würde verlangen, für jeden möglichen Schnipsel einen Indexeintrag zu erstellen, was den Index unnötig aufbläht und die Indexerstellungszeit erheblich verlängert. Aus diesem Grund verzichten wir darauf. (Wie zuvor gelten für Titel besondere Bedingungen, siehe dort.) Sonderzeichen werden entfernt, sodass die Suche nach `jeweilige*` nur _jeweilige_ findet, nicht aber _jeweiligen_ oder _jeweiliger_.

Die Suche ist auf 10.000 Ergebnisse begrenzt, was ausreichend ist, wenn man die gesamte Liste durchklicken muss. In bestimmten Fällen kann dies jedoch dazu führen, dass nicht alle Ergebnisse gefunden werden, wenn zwar 10.000 Ergebnisse gefunden werden, die Datenbank diese Vorgänge aber aus verschiedenen Gründen als nicht anzuzeigend betrachtet. Versuchen Sie daher, spezifischere Suchbegriffe zu verwenden, falls Sie nicht fündig werden. Die Begrenzung auf 10.000 Ergebnisse kann zwar geändert werden, was jedoch die Performance beeinträchtigt und daher nicht empfehlenswert ist. Es ist ratsam, die Suchfunktion zu verstehen und gezielt zu suchen.

# Vorgänge suchen

Es gibt drei Möglichkeiten, Vorgänge zu suchen: über das Filterfeld, über das allgemeine Suchfeld oder über die URL.

## Filtersuche

Sie verwenden hauptsächlich das Filterfeld auf der Vorgangsseite, um die Vorgangsliste mit Suchbegriffen zu filtern. Geben Sie dazu Ihre Suchbegriffe in das Filterfeld ein und drücken Sie die Eingabetaste.

### Suche mit Suchkriterien

Mit den Suchkriterien können Sie Ihre Suchergebnisse nach bestimmten Kriterien filtern. Geben Sie dazu ein Schlüsselwort, gefolgt von einem Doppelpunkt und dem gewünschten Suchbegriff, Zahlenwert oder Bereich ein. Setzen Sie die Suchbegriffe in Anführungszeichen, um eine korrekte Darstellung zu gewährleisten. Enthält ein Suchbegriff das Zeichen senkrechter Strich (`|`) , setzen Sie ihn in runde Klammern (`()`).

#### Suche nach mehreren Suchbedingungen

Mehrere Suchbedingungen werden gemeinsam angewendet, das heißt, alle Bedingungen gelten für das Ergebnis (sogenannte UND-Suche). Werden dieselben Bedingungen mehrfach gefragt, werden sie als Alternativen behandelt (sogenannte ODER-Suche). Dies geschieht automatisch innerhalb des Suchfelds.

### Übersicht der Suchkriterien

| Schlüsselwort deutsch | englisch | Suche nach |
| --- | --- | --- |
| `id:` | `id:` | Vorgangs-ID |
| `elternprozessid:` | `parentprocessid:` | ID des übergeordneten Vorgangs |
| `prozess:` | `process:` | Vorgangstitel |
| `projekt:` | `project:` | Exakter Projektname |
| `projekt_trunkiert:` | `project_loose:` | Projektstichwort |
| `eigenschaft:` | `property:` | Metadaten |
| `gruppe:` | `batch:` | Batch-ID oder -Stichwort |
| `schritt:` | `step:` | Aufgabe |
| `schrittautomatisch:` | `stepautomatic:` | Automatische Aufgabe |
| `schrittinarbeit:` | `stepinwork:` | Aufgabe in Bearbeitung |
| `schrittgesperrt:` | `steplocked:` | gesperrte Aufgabe |
| `schrittoffen:` | `stepopen:` | offene Aufgabe |
| `schrittabgeschlossen:` | `stepdone:` | abgeschlossene Aufgabe |
| `abgeschlossenerschritttitel:` | `stepdonetitle:` | abgeschlossene Aufgabe |
| `abgeschlossenerschrittbenutzer:` | `stepdoneuser:` | Benutzer der die Aufgabe abschloss |

#### Vorgangs-ID suchen

Um die Vorgangs-ID zu suchen, verwenden Sie das Schlüsselwort `id:`. Dadurch wird nach der Vorgangs-ID gesucht. (Es werden keine anderen ID-Nummern durchsucht.) Die Zahl muss immer eine positive ganze Zahl sein; die Suche nach Text ist hier nicht zulässig. Sie können einen Zahlenbereich angeben, indem Sie Punkte zwischen die Zahlen setzen, z. B. `"id:1..99"`.

Normalerweise werden mehrere Einträge ODER-verknüpft. So funktioniert beispielsweise `"id:1" "id:2" "id:8"`. Für längere Listen können Sie jedoch auch `"id:1 2 8"` eingeben. Dieses spezielle Verhalten der Funktion ist nur für die Suche mit `id:` verfügbar, nicht für andere Suchoptionen.

#### Suche nach Vorgängen zur ID eines übergeordneten Vorgangs

Ebenso können Sie nach Vorgängen mit einer bestimmten übergeordneten Vorgangs-ID suchen. Auch hier gilt: Dies findet nur über die Datenbank-ID des übergeordneten Vorgangs, keine anderen IDs. Sie können gleichermaßen mit den Schlüsselwörtern `elternprozessid:` oder `parentprocessid:` suchen.

## Suche über das allgemeine Suchfeld

Das allgemeine Suchfeld ist ein blaues Eingabefeld oben links auf der Seite. Sie können es verwenden, um nach Vorgängen zu suchen. Die Navigation führt Sie zur Vorgangsliste und Ihre Suchbegriffe werden in das Filterfeld eingetragen. Beide Felder haben die gleiche Funktion.

## URL-Suche

Sie können die Suche über den URL-Parameter `&input=` direkt in der Adressleiste Ihres Browsers starten. Dies ist besonders für technisch versierte Benutzer hilfreich. Die Navigation führt Sie zur Vorgangsliste und Ihre Suchbegriffe werden in das Filterfeld eingetragen. (Sie müssen angemeldet sein.)

# Aufgaben suchen

# Weiterführende Informationen