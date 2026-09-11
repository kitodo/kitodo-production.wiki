# Allgemein

* Arbeit in GIT nach dem [Forking Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/forking-workflow)
* Einhaltung der [Coding Guidelines](https://github.com/kitodo/coding-guidelines/blob/main/README.md)
* Zu entwickelnde Features sollten als Issue vor dem Pull-Request bekannt gemacht werden
* Fork Branch Hinweise:
 * Jeder Branch sollte in sich geschlossen sein und nur genau die Änderungen beinhalten, die nötig sind
 * können zum Bearbeiten eines Features entweder in privaten, persönlichen Forks oder in einem Fork einer GitHub-Organisation  durch mehrere Personen durchgeführt werden

# Commits

* In englischer Sprache, Orientierung an bspw. http://chris.beams.io/posts/git-commit/
* Commits sollten nur die Änderungen enthalten, die auch in der Commit Nachricht beschrieben sind
* Eher viele kleine Commits mit jeweils wenigen Änderungen als wenige, große / umfangreiche Commits

# Pull-Requests

* sollten idealerweise von einer anderen Person als dem Ersteller auf GitHub begutachtet (review changes) werden.
* müssen zum Zeitpunkt des Merges fehlerfrei integrierbar sein. Konflikte müssen vom Ersteller gelöst werden.

# Branch Unterscheidung

* **Branch main**: Hier findet die Haupt-Entwicklung inklusive neuer Features, Bugfixes, ... statt
* **Branch X.Y.x**: Hier findet die Wartung einer Major-Minor Release Version statt. Bspw. in `4.0.x` die Wartung und neue Releases der Version 4.0.x Versionen (bspw. 4.0.1, 4.0.2, ...)

# Spezifisch für DFG-basierende Weiterentwicklung

* Scrum / Jira Tickets mit Bezug auf Code-Entwicklung sollten nach dem Start des Sprints als Issue auf GitHub veröffentlicht werden. Die JIRA Tickets sollten eine Verlinkung auf das jeweilige Issue in GitHub enthalten.
* In die Scrum Planung sollten auch die Reaktionen auf Issues / Commits / Pull-Requests der Scrum-Issues der Community mit einfließen
* Issues aus der Community, die vor der Sprint Planung erstellt werden, sollten in der Scrum Planung bedacht werden

--WORK IN PROGRESS--

Hier finden sich Informationen für Entwickler, die an der (Weiter-)Entwicklung von Kitodo.Production 3.x interessiert sind

[API](https://github.com/kitodo/kitodo-production/wiki/Developer_3.x-API)

[Architecture](https://github.com/kitodo/kitodo-production/wiki/Developer_3.x-Architecture)

[Getting started](https://github.com/kitodo/kitodo-production/wiki/Developer_3.x-Getting-started)

[Guidelines](https://github.com/kitodo/kitodo-production/wiki/Developer_3.x-Guidelines)

[Javadoc](https://github.com/kitodo/kitodo-production/wiki/Developer_3.x-Javadoc)

[Tests](https://github.com/kitodo/kitodo-production/wiki/Developer_3.x-Tests)

[[Systemanforderungen]]
