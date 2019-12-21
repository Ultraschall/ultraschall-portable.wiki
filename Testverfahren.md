# Einleitung
Dieses Dokument beschreibt, wie EdeltesterInnen neue Features und Release-Candidates einfach und verlässlich testen können.
Der Aufwand zur einmaligen Einrichtung ist etwas höher, damit erhält man aber eine Infrastruktur, die es mit 1Klick(tm) ermöglicht die neuesten Versionen zu testen oder auch zwischen verschiedenen Features zu wechseln.

# Einrichtung
## GitHub Account
Um als EdeltesterIn teilnehmen zu können, benötigt man einen GitHub-Account mit aktivierter 2-Faktor-Authentifizierung. Ist ein solcher Account schon vorhanden: prima. Ist er nicht vorhanden, noch nicht dem Projekt Ultraschall zugeordnet oder nicht mit 2-Faktor-Auth versehen: fragt im RocketChat nach.
## GitHub Desktop installieren
Man lädt diese schlanke Software herunter:
https://desktop.github.com
Im Prinzip geht es auch mit jeder anderen Git-Software (inklusive CLI), aber beschrieben wird hier das Vorgehen mit dem GitHub Desktop beschrieben.
## GitHub Desktop für den Test einrichten
Folgt einfach dieser bebilderten Anleitung:
### 1
![](https://user-images.githubusercontent.com/3195116/69893617-7ddb0200-1314-11ea-9f20-21efe2c350e1.png)

Nach Installation der Software geht ihr oben links auf "Current Repository"
### 2
![](https://user-images.githubusercontent.com/3195116/69893622-8c291e00-1314-11ea-8b48-d51d9d42fe8a.png)

Dann auf "Add"
### 3
![](https://user-images.githubusercontent.com/3195116/69893627-98ad7680-1314-11ea-873a-06062735ca9b.png)

Dann auf "Clone Repository"

### 4
![](https://user-images.githubusercontent.com/3195116/69893630-a5ca6580-1314-11ea-9fad-87352eed510a.png)

Bleibt auf dem Reiter GitHub.com und tragt Euch unter Sign In mit Eurem GitHub Account ein. Ihr bekommt dann für die 2-Faktor-Authentifizierung eine SMS aufs Handy.

### 5
![](https://user-images.githubusercontent.com/3195116/69893644-fd68d100-1314-11ea-9c80-6878d5f4d847.png)

Sucht in der Liste nach dem Repository Ultraschall/ultraschall-portable
**Wichtig:** wenn das dort nicht erscheinen sollte ist euer GitHub Account noch nicht unserem Projekt zugeordnet. Dann bitte im Rocket-Chat kanal #edeltesterinnen Bescheid geben.
Wenn ihr das Repository ausgewählt habt, müsst ihr unten noch den lokalen Pfad anpassen. Das ist der Ort, in dem hinterher eure Testversion liegt und gestartet werden kann. Dieser Ort muss unbedingt für euch mit uneingeschränkten Schreibrechten versehen sein - also etwa ein Unterordner in Dokumente. Eher nicht geeignet ist der Applications Ordner.

### 6
![](https://user-images.githubusercontent.com/3195116/69893650-11acce00-1315-11ea-959b-5dcf8333e8d7.png)

Hat das geklappt, ist oben links nun unter "Current Repository" ultraschall-portable ausgewählt. Jetzt könnt ihr im Reiter in der Mitte "Current Branch" auswählen, welche Version ihr genau testen wollt. Der "Master" ist stabil, getestet und auch für produktive Aufnahmen geeignet. Er ist unter Umständen aber noch nicht gut dokumentiert, manche Dinge funktionieren vielleicht anders als bisher, dann ist das vermutlich Absicht.
Darunter sind die eigentlichen Feature-Branches, in denen jeweils ein aktuell in Bearbeitung befindliches Feature getestet werden Kann. 
**Achtung:** Mit einiger Sicherheit sind in den Feature-Branches Bugs enthalten. Nutzt sie nicht zur produktiven Arbeit. Und testet nur das, wozu ihr im Rocket.Chat gebeten werdet - alles andere ist im Zweifel noch arg unfertig und im Bau.

### 7
![](https://user-images.githubusercontent.com/3195116/69893659-28532500-1315-11ea-9d0f-0a9b9540eaf5.png)

Nach Auswahl des zu testenden Branches könnt ihr oben ganz rechts den Reiter "Fetch Origin" auswählen. Nun wird der jeweilige Branch in euren angegebenen Ordner geladen und kann getestet werden.

### 8
Es fehlen dazu aber noch zwei Dateien:
1. Die Passende REAPER.app oder .exe Datei. Schaut hierzu im #edeltesterinnen Kanal im Rocket.Chat vorbei, dort sind die jeweils benötigten Versionen zu finden - und zwar als pinned Message.
2 (optional) Wenn ihr eine lizensierte Version von REAPER habt, könnt ihr eure Lizenzdatei ebenfalls in den Ordner Ultraschall-Ordner den ihr unter 5. angegeben habt kopieren. Die Datei heißt 'reaper-license.rk' und die findet ihr so: Startet euer normales REAPER und geht oben im Menü auf 'Options' und dann auf 'Show REAPER ressource path...' - dort liegt dann die Lizenzdatei.
***Wichtig:** kommt nicht auf die Idee, auch die REAPER.app / .exe aus dem VErzeichnis zu nehmen - unsere Versionen laufen immer schon mit neueren Versionen.
![](https://user-images.githubusercontent.com/3195116/69893963-e9bf6980-1318-11ea-9644-a2123168e9da.png)

# Anwendung im Testverfahren
Das Testen läuft immer in diesen Schritten ab:
### 1
Irgendwo im Rocket.Chat werdet ihr aufgefordert, eine Version zu testen. Angegeben ist hier immer der konkrete Branch.
### 2
Startet GitHub Desktop und wählt den Branch wie oben unter 6 beschrieben aus. Dann auf "Fetch Origin" gehen wie in oben 7 beschrieben.
### 3
Eventuelle andere Testversionen anderer Branches werden nun _überschrieben_. Ihr könnt aber nach demselben Verfahren wieder zurückwechseln.
### 4
Startet in Eurem Testordner REAPER und testet.
### 5
Gebt die Rückmeldungen - vor allem Lob und Glückwünsche - entweder im Rocket.Chat oder hier auf GitHub ab. Je nachdem, welchen Weg die EntwicklerInnen des jeweiligen Branches bevorzugen.
### Go to #1

Fertig.