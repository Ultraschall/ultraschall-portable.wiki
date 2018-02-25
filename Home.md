# Spielregeln

Wir folgen den Regeln von GitHub flow (nicht: gitflow). Die sind hier gut erklärt:
* https://guides.github.com/introduction/flow/
* http://scottchacon.com/2011/08/31/github-flow.html

Daraus ergibt sich:

1. Der `master` branch ist heilig. In ihm darf nur produktiver, getesteter und reviewed Code befinden. Ohne zu zögern geben wir ihn raus, um damit Sendungen zu produzieren.
2. Sämtliche Erweiterungen, Bugfixes und sonstige Umbauten finden niemals im `master` statt, sondern immer in einem sinnvoll benannten `feature-branch`. In `master` wird also - bis auf in wenigen Ausnahmefällen - nicht commited.
3. Bevor ein `feature-branch` angelegt wird, muss im Projektbereich https://github.com/Ultraschall/ultraschall-portable/projects/1 ein Issue dafür angelegt werden, dass das grundsätzliche Ziel menschenlesbar beschreibt.
4. Hat man einen `feature-branch` angelegt, so verschiebt man die Issue-Karte auf den Status "In Arbeit". Es gibt also keinen Branch ohne entsprechende Karte im Projektboard auf dem Status "In Arbeit", und keine Karte in dieser Spalte ohne Branch.
5. In der Beschreibung des `feature-branch` setzen wir einen Verweis auf #issue
6. Wir commiten unsere Änderungen in unserem `feature-branch` so oft wie sinnvoll, mindestens aber nach jeder Arbeitssession. Ein `feature-branch` kann jederzeit kaputten oder unproduktiven Code enthalten.
7. Wir nutzen das `Pull Request` Feature von GitHub um die Funkionen in einem `feature-branch` von anderen testen zu lassen. Die dann hier entstehende Kommunikation ersetzt die bisherige im Slack.
8. Der finale `merge request` in den `master` wird nie vom Entwickler selbst, sondern immer von einem anderen Mitglied nach finalem Test/Codereview vorgenommen. Hier wird auch auf ausreichende Dokumentation etc. geachtet. Nach erfolgreichem `merge` wird der `feature-branch` gelöscht - die ganze Historie bleibt ja im Git erhalten.
9. Issues, die sich durch Änderungen in den Settings von REAPER lösen lassen (Änderungen in den .ini Dateien) werden immer mit einem Screenshot illustriert, der das entsprechende Settings-Fenster zeigt.

# Git GUI für das lokale Arbeiten

Es bietet sich hier die eigene App von GitHub an, zumindest was das Clonen, commiten und Auschecken von Branches angeht:
- https://desktop.github.com

Die reicht jetzt eigentlich für unsere Zwecke.