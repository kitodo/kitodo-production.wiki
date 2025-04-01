# Allgemein

* Arbeit in GIT nach dem [Forking Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/forking-workflow)
* Einhaltung der [Coding Guidelines](https://www.kitodo.org/fileadmin/groups/kitodo/Dokumente/Kitodo-EntwicklerLeitfaden_2017-06.pdf)
* zu entwickelnde Features sollten als Issue vor dem Pull-Request bekannt gemacht werden
* Fork Branch Hinweise:
 * Jeder Branch sollte in sich geschlossen sein und nur genau die Änderungen beinhalten, die nötig sind
 * können zum Bearbeiten eines Features entweder in privaten, persönlichen Forks oder in einem Fork einer GitHub-Organisation  durch mehrere Personen durchgeführt werden

# Commits

* in englischer Sprache, Orientierung an bspw. http://chris.beams.io/posts/git-commit/
* Commits sollten nur die Änderungen enthalten, die auch in der Commit Nachricht beschrieben sind
* eher viele kleine Commits mit jeweils wenigen Änderungen als wenige, große / umfangreiche Commits

# Pull-Requests

* sollten idealerweise von einer anderen Person als dem Ersteller auf GitHub begutachtet (review changes) werden.
* müssen zum Zeitpunkt des Merges fehlerfrei integrierbar sein. Konflikte müssen vom Ersteller gelöst werden.

# Branch Unterscheidung

* Unterscheidung bezieht sich auf die GitHub Projekte [Kitodo.ContentServer](https://github.com/kitodo/kitodo-contentserver), [Kitodo.Production](https://github.com/kitodo/kitodo-production) und [Kitodo.UGH](https://github.com/kitodo/kitodo-ugh)
* **Branch 2.x**: ist die Weiterentwicklung der alten Goobi.Production Community Edition (Version 1.11.x) unter dem neuen Namen Kitodo.Production und wird als Version 2.x weiter geführt
* **Branch main**: die von der DFG geförderte Weiterentwicklung von Kitodo.Production findet hier statt und enthält auch die darauf basierenden Entwicklungen.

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

[System Requirements](https://github.com/kitodo/kitodo-production/wiki/System-requirements-(work-in-progress))
