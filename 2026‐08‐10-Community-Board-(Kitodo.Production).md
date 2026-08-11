**Teilnehmende**: André Hohmann, Anja Piller , Armin Möller (M), Christoph Bartmann (P), Kerstin Wendt , Katharina Gart , Matthias Kissler, Nils Reichert

## Doku-Vorschlag Daniel Opitz
- TN Opitz und Arved Solth an Community Board vrsl. im September um Vorschlag für eine HTML-Version der Github-Doku zu diskutieren. (Technische Machbarkeit und Governance)
- Angestrebt wird, die Dokumentation und Möglichkeiten ihrer verbesserten Präsenation (und Bearbeitung) im Rahmen eines Community-Treffens mit der gesamten Kitodo-Community zu diskutieren.

## Rest-Api 
https://github.com/kitodo/kitodo-production/issues/6954
- In Zusammenarbeit mit dem Release-Management und auf Basis der Vorschläge des StaBi Berlin wurde eine Priorisierung erarbeitet. Das Release-Management erarbeitet eine Vorschlag für den Entwicklungsauftrag.

## Verschiedenes
- https://github.com/kitodo/kitodo-production/issues/7165 "Alle Treffer": Skripte werden nicht ausgeführt, sobald auch nur ein Treffer aus der Liste abgewählt wird
-> Dies ist ein Bug in der Implementierung, für den es einen ersten Pull Request gibt. (https://github.com/kitodo/kitodo-production/pull/7166)
- Stand Tiffwriter.conf-Datei
-> Bislang konnte keine nutzende Bibliothek für das tiffwriter.conf-Feature identifiziert werden. Das Community Board empfiehlt die Entfernung des Features.
- Anfragen an Community Board:
  - Rename blacklist to denylist: https://github.com/kitodo/kitodo-production/pull/7149#issuecomment-5180212318 
-> Das Community Board unterstützt die Umbenennung.
  - Deactivating the option to set the ruleset of a process: https://github.com/kitodo/kitodo-production/issues/4941#issuecomment-5191869224
(Warnung notwendig, wenn sich die Einstellungen widersprechen. Soll aber weiter zugelassen werden)

-> Das Community-Board identifiziert Szenarien, in denen eine Änderung des Rulesets eines Vorgangs weiterhin notwendig ist. (U.a. bei der Migration von Altdaten). Dabei können im Ergebnis Eltern- und Kindvorgang auch ein unterschiedliches Ruleset referenzieren. 
Das Board empfiehlt bei Änderung des Rulesets eines Kind- oder Elternvorgang die Vorgänge in der Hierarchie zu prüfen und bei abweichenden Ruleset-Einstellungen eine Warnung auszugeben. Eine Änderung des Rulesets sollte auch bei einer entsprechenden Warnung immer möglich sein. 

## Nächstes Treffen
- Moderation Christoph
- Protokoll Kerstin
