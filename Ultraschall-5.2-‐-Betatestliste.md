## Zum Ablauf:
Die aktuell benötigte Version ist **Reaper 7.86**.

Testet Ultraschall 5.2 mal im Produktivbetrieb, ob noch alles sich so verhält, wie Ihr es gewohnt seid. Bei sämtlichen Abweichungen, meldet uns:
1. Was wolltet Ihr tun(welchen Shortcut/Button habt ihr z.B: geklickt)?
2. Was hattet Ihr erwartet an Verhalten?
3. Was ist stattdessen passiert?

Schickt uns auch das Projekt, an dem Ihr arbeitet(nur die rpp-Datei) und speichert es einmal ab, NACH dem fehlerhaften Verhalten(als "Fehler-Nachher.rpp"), dann macht Undo, dann speichert es nochmal unter "Fehler-Vorher.rpp").
Gebt auch unbedingt an, welches Betriebssystem Ihr benutzt habt und macht gern Screenshots.
Bonuspunkte, wenn Ihr ein Screenvideo vom fehlerhaften Verhalten macht, das könnt Ihr am Besten mit LiceCap: https://www.cockos.com/licecap/
Faustregel ist: gebt uns lieber zuviel Infos als zu wenige. Je mehr wir wissen, umso eher können wir das Problem nachstellen und fixen.

Ansonsten gibt es noch viele Bugfixes und neue Features, die Ihr mal testen solltet. Seid dabei mutig und benutzt die Sachen so wie es gedacht ist und auch so wie es nicht gedacht ist und gebt uns Feedback.
Gebt uns auch bitte Feedback, wenn Ihr nicht versteht, wie ein Feature funktioniert, auch das hilft uns da nochmal nachzuschrauben.

Und gebt uns gern Feedback, wenn etwas genauso funktioniert, wie es gedacht ist. dann können wir das als "funktioniert" abhaken.

## Download URLs REAPER 7.86
* Windows: https://www.reaper.fm/files/7.x/reaper786_x64-install.exe
* macOS: https://www.reaper.fm/files/7.x/reaper786_universal.dmg
* linux x86: https://www.reaper.fm/files/7.x/reaper786_linux_x86_64.tar.xz
* linux aarch64: https://www.reaper.fm/files/7.x/reaper786_linux_aarch64.tar.xz

## Download Ultraschall Beta 5.2 (build 311) (schon veraltet!)
* Windows: https://github.com/Ultraschall/ultraschall-installer/releases/download/R5.2.0_311_202612041848/ULTRASCHALL_R5.2.0-preview.msi
* macOS: https://github.com/Ultraschall/ultraschall-installer/releases/download/R5.2.0_311_202612041848/ULTRASCHALL_R5.2.0-preview.dmg
* linux x86: https://github.com/Ultraschall/ultraschall-installer/releases/download/R5.2.0_311_202612041848/ULTRASCHALL_R5.2.0-x86_64-preview.tar.gz
* linux aarch64: https://github.com/Ultraschall/ultraschall-installer/releases/download/R5.2.0_311_202612041848/ULTRASCHALL_R5.2.0-aarch64-preview.tar.gz

## Download Ultraschall Beta 5.2 (build 312) (auch veraltet!)
* Windows: https://github.com/Ultraschall/ultraschall-installer/releases/download/R5.2.0_312_202612121615/ULTRASCHALL_R5.2.0-preview.msi
* macOS: https://github.com/Ultraschall/ultraschall-installer/releases/download/R5.2.0_312_202612121615/ULTRASCHALL_R5.2.0-preview.dmg
* linux x86: https://github.com/Ultraschall/ultraschall-installer/releases/download/R5.2.0_312_202612121615/ULTRASCHALL_R5.2.0-x86_64-preview.tar.gz
* linux aarch64: https://github.com/Ultraschall/ultraschall-installer/releases/download/R5.2.0_312_202612121615/ULTRASCHALL_R5.2.0-aarch64-preview.tar.gz

## Download Ultraschall Beta 5.2 (build 313) (auch veraltet!)
* Windows: https://github.com/Ultraschall/ultraschall-installer/releases/download/R5.2.0_313_202612181812/ULTRASCHALL_R5.2.0-preview.msi
* macOS: https://github.com/Ultraschall/ultraschall-installer/releases/download/R5.2.0_313_202612181812/ULTRASCHALL_R5.2.0-preview.dmg
* linux x86: https://github.com/Ultraschall/ultraschall-installer/releases/download/R5.2.0_313_202612181812/ULTRASCHALL_R5.2.0-x86_64-preview.tar.gz
* linux aarch64: https://github.com/Ultraschall/ultraschall-installer/releases/download/R5.2.0_313_202612181812/ULTRASCHALL_R5.2.0-aarch64-preview.tar.gz

## Download Ultraschall Beta 5.2 (build 314) (auch veraltet!)
* Windows: https://github.com/Ultraschall/ultraschall-installer/releases/download/R5.2.0_314_202612221225/ULTRASCHALL_R5.2.0-preview.msi
* macOS: https://github.com/Ultraschall/ultraschall-installer/releases/download/R5.2.0_314_202612221225/ULTRASCHALL_R5.2.0-preview.dmg
* linux x86: https://github.com/Ultraschall/ultraschall-installer/releases/download/R5.2.0_314_202612221225/ULTRASCHALL_R5.2.0-x86_64-preview.tar.gz
* linux aarch64: https://github.com/Ultraschall/ultraschall-installer/releases/download/R5.2.0_314_202612221225/ULTRASCHALL_R5.2.0-aarch64-preview.tar.gz

## vor der Installation:
* Bitte deinstalliert vorhanden Versionen von Reaper und Ultraschall.
* Macht Backups!

## Installation
wichtig: wir haben den windows und macOS installer nicht signiert. Das OS wird also rumjammern. Unter macOS müsst ihr in den Systemeinstellungen unter Sicherheit einmal erlauben, dass der installer ausgeführt werden darf. Bei Windows kann es schon beim download zu einer Meldung kommen, dass die Datei umsigniert ist. Das ist in okay.
### installiert reaper
* startet reaper einmal und beendet es direkt wieder.
### installiert Ultraschall
#### Windows und macOS: einfach den Installer starten und durchlaufen lassen
#### Linux
* download reaper to your download folder
* open a terminal and execute these commands:
``` shell
cd ~/Downloads
tar -xf reaper786_linux_aarch64.tar.xz 
cd reaper_linux_aarch64/
./install-reaper.sh 
```
now start reaper once and exit it right away.
* download ultraschall for linux-x86 or linux-arch64
* open a terminal and execute these commands:

``` shell
cd ~/Downloads
tar -xf ULTRASCHALL_R5.2.0-aarch64-preview.tar.gz 
cd ULTRASCHALL_R5.2.0-aarch64-preview/
./install.sh 
```

Hier nun noch eine Liste an Dingen, die neu/geändert sind in ULtraschall 5.2 und getestet werden müssen.

## System
_Update auf 1.3.10.0_  
- 5.2: Update Reaper-Version auf 7.78

## GUI
(Läuft!)- bitte mal testen, ob das Fenster des Startscreens und der Ultraschall Settings in der richtigen Größe erscheinen, also weder zu klein noch zu groß.
Gebt beim Feedback dazu an, ob welches Betriebssystem Ihr benutzt habt und ob Euer Rechner HiDPI/Retina unterstützt.
Wichtig: auf Retina-Macs werden angeschlossene externe Bildschirme als nicht-Retina behandelt. Wenn Ihr also mit nem externen Monitor am Mac testet und da Auffälligkeiten Euch auffallen, sagt bitte dazu, ob Ihr nen externen Monitor benutzt habt.

## Installer
- 5.2: Rosetta(Mac)  
_Der Installer verlangt auf MacOS nicht mehr eine Rosetta-Installation. Bitte testen, ob das auch auf neueren MacOS-Versionen ohne Rosetta ordentlich alles funktioniert. Wenn nicht, sollte schon beim Start von Ultraschall ne Fehlermeldung erscheinen.
Prüft auch, ob in der Actionliste die Action "ULTRASCHALL: Export chapter markers..." vorhanden ist. Wenn nicht, meldet uns das auf jeden Fall!_

## User Interface und Dialoge
- Soundcheck  
_5.2: Die Größe des Soundcheck-Fensters wird nicht mehr forciert, da das Verhalten auf Linux zu Problemen geführt hat. Das Soundcheck-Fenster sollte sich also jetzt kleiner/größer machen lassen._  
- Toolbar Buttons  
_5.2: Follow-Mode und Mouse-Over-Mode-Buttons wurden nicht korrekt umgestellt auf richtigen Modus, wenn man zwischen Tabs hin und her wechselte, das ist nun behoben. Legt dafür mehrere Projekt-Tabs an und stellt in dem einen mal Follow und Mouse-Over-Modus verschieden ein. Wenn Ihr hin und herschaltet, sollten die Buttons sich korrekt wieder umstellen._  
_5.2: Das Reaper-Fenster war nicht maximiert beim Erststart, das ist nun behoben_

- TCP-Toolbar  
Das Feature ist neu.
_5.2: Im TCP(der Bereich, wo die Track Controls wie Mute und Solo angezeigt werden) gibt es jetzt Buttons, mit denen man schnell einen Track, einen Studiolink Track und einen Soundboard Track erstellen kann. Das dürfte das Einrichten von Projekten sehr viel einfacher gestalten._

- Ultraschall Settings Dialog  
_5.2: Wir haben den Settings Dialog komplett neu geschrieben und gestaltet. Er sollte nun übersichtlicher sein und ist mit Screenreader bedienbar. Testet hier mal, ob Features korrekt ein und ausgeschaltet werden, inklusive der einzelnen Soundchecks und der Device-Seite. Auf der Device Seite sollten neue von Euch angeschlossene Interfaces erscheinen, wenn der Soundcheck es erkennt. Testet mal, ob das setzen/nicht setzen von Direct Monitoring auch das Magic-Routing in der Routin-Matrix korrekt setzt_

## Ultraclock  
- Accessibility  
_5.2: Die Uhr ist nun accessible. Einfach die Action "View: Set Keyboardfocus to ULTRASCHALL Clock (helpful for Osara users) (Ultraschall)" ausführen, dann ist die Ultraclock auch per Tastatur steuerbar, bis woanders hingeklickt oder ESC gedrückt wird. Die fokussierten Elemente werden auch an Screen Reader gemeldet. Auch das Hovern über Elemente der Uhr wird an Screen Reader gemeldet. Benötigt die Osara-Extension dafür: [Osara](https://osara.reaperaccessibility.com/)  
  
Testet hier mal, ob die Action "View: Set Keyboardfocus to ULTRASCHALL Clock (helpful for Osara users) (Ultraschall)" den Fokus auf die Ultraclock setzt und Ihr mit Tab/Shift+Tab die einzelnen anklickbaren Elemente in der Uhr ansteuern könnt. Mit Enter/Leertaste solltet Ihr die Elemente "anklicken" können.

_ 
- Highlighting  
_5.2: Die anklickbaren Elemente werden nun gehighlighted durch heller werden und durch eine Veränderung des Mauscursors. Mal durchtesten, ob das ordentlich funktioniert oder es da Probleme gibt, dass Elemente nicht korrekt gehighlightet werden._

## Ultraschall Dynamics
- grafischer Bereich  
_5.2: Die Punkte im GFX-Bereich haben nun die Kürzel als Text, damit man weiß, ob es Target (T), Noise Floor (NF) oder Noise Gate (NG) ist. So kann man schnell sehen, welcher Punkt durch welchen Regler beeinflusst wird. Gebt mal Feedback, ob das intuitiv für Euch ist oder Euch verwirrt._  
_5.2: Die Punkte sind jetzt nicht mehr orange sondern in Ultraschall gelb._

## Export
- AudioGram  
_5.2: Kapitelmarkenbilder werden nicht mehr "geisterhaft" in Audiogrammen reingerechnet, konnte bei im Projekt eingefügten Kapitelmarkenbildern passieren. Daher, Kapitelmarkenbilder ins Projekt reinfallen lassen und dann Audiogramme erstellen. Erstellt dafür nen eigenen Track und lasst die Bilder in den Track fallen. Verschiebt den Track an erster Stelle, erstellt Audiogramm an der Stelle, wo die Bilder sind. Dann den Bildertrack an letzter Stelle und erstellt nen Audiogram, wo die Bilder sind. Dann verschiebt den Track irgendwo zwischen die Tracks und erstellt ein Audiogram, wo die Bilder sind.
Wenn im Audiogram Kapitelmarken-Bilder geisterhaft reinscheinen, bitte melden._  
_5.2: Wenn man alle Regions als Audiogramme exportierte und auswählte dass der Exportordner geöffnet werden sollte, erschien eine Fehlermeldung. Dies ist nun behoben. Testet das mal mit der Action "Export: Render regions as audiogram(Ultraschall)"_  
_5.2: Es gibt nun Portrait(9:16), Landscape(16:9) und Quadratisch(1:1) als Exportmodi. Testet mal, ob das so ok aussieht._  
_5.2: Unter Umständen konnte eine kryptische Fehlermeldung angezeigt werden wenn es Probleme beim Laden der Covergrafik gab. Es wird jetzt eine sinnvolle Fehlermeldung angezeigt._

- Playrate  
_5.2: vorm Rendern wird nun die Playrate immer auf 1.0-fach zurück gestellt, so dass das gerenderte Audio nicht mehr kaputt ist. Das ging zwar vorher auch schon, war jedoch nicht so stabil und sollte nun immer laufen. Auch beim Rendern von Audiogrammen wird die Playrate zurück gestellt. Also Playrate(oben rechts) verstellen und etwas rausrendern. Die Playrate sollte nun sowohl beim Rendern des MP3 als auch bei Audiogrammen auf 1.0 eingestellt werden vor dem Rendern._
- Export von MP3-Metadaten ins Clipboard  
_5.2: es gibt nun eine Action "Export: Get metadata from file and store it into the clipboard(Ultraschall)", die es einem ermöglicht die Metadaten einer MP3-Datei ins Clipboard zu packen. Optional kann man auch die Covergrafik exportieren. Auch verfügbar im Podcast-Menü. Einfach mal mit verschiedenen Podcasts testen._

## Aufnahme  
- Tape Mode  
_5.2: Wenn man eine Aufnahme an einer Stelle gestartet hat, wo bereits Aufnahmen existierten, wurden sogenannte Takes erzeugt, sprich, die Aufnahmen wurden aufgeteilt in die alte und die neue Aufnahme untereinander, so dass man die beste Aufnahme auswählen konnte. Das hat über die Jahre zu vielen Verwirrungen geführt. Wir haben daher nun Tape Mode aktiviert, bei dem die Aufnahme einfach in die bestehende Aufnahme eingefügt wird, als hätte man die vorherige Aufnahme zerschnitten, verschoben und eine neue Aufnahme dazwischen gepackt. Das sollte weitaus intuitiver für die Meisten sein.
Wer das alte Verhalten haben möchte, startet in der Actionliste einfach die Action "Options: New recording splits existing items and adds takes (default)" oder geht in die Settings unter "Recording" und stellt dort Tape-Mode ab.

Testet mal, ob das intuitiver ist, als das alte Verhalten, wenn Ihr mittendrin nochmal was aufnehmt ins Projekt._

## Navigation
- Ctrl+rechts  
_5.1.1: Während der Wiedergabe sprang nur der Editcursor, nicht der Playcursor weiter, im Gegensatz zu Ctrl+links. Das ist nun gefixt. _    
_5.2: Während Wiedergabe sprang der Playcursor nur zum nächsten Marker rechts vom Edit-Cursor. Jetzt springt es zum nächsten Marker rechts vom Playcursor. Wenn Wiedergabe gestopped ist, springt es weiterhin zum nächsten Cursor rechts vom Edit-Cursor._  

- Shuttle-Skripte(JKL)  
_5.2: Shift+J und Shift+L springen einen kurzen Schritt zurück oder vorwärts und spielen das dort vorhandene Audio mit ab. Die Schrittweite ist in den Ultraschall Settings einstellbar. Testet mal, ob das funktioniert. Ihr könnt auch in den Settings->Playback->Shuttle Stepper Speed einstellen, wie weit die Actions springen sollen. Testet mal da rum, ob das auch soweit springt, wie Ihr es eingestellt habt._

## Recording
- Muting  
_5.2: Das muten mit Alt+Y konnte manchmal kaputte Mutespuren erzeugen. Das ist nun gefixt. Also mal mit Alt+Y Sachen muten und schauen, ob das gemutete korrekt ist._

- Replace Recording  
_5.2: Replace Recording erlaubt es den Bereich in einer Zeitselektion neu aufzunehmen. Dazu macht man eine Zeitselektion, schaltet die Tracks, auf denen aufgenommen werden soll auf scharf, setzt den Editcursor vor die Zeitselektion und wählt das Shortcut Ctrl+Alt+Shift+R. Dabei gibt es zwei Modi, die in den Settings auf der Recording-Seite eingestellt werden können: einmal mit Preview(dann wird die aufzunehmende Stelle einmal abgespielt, dann 3 Sekunden Pause, dann startet die Aufnahme) und einmal ohne Preview, so dass die Aufnahme sofort startet.
Das Preview kann in den Settings->Recording->"Preview in replace recording" eingestellt werden. Testet mal aus, ob Ihr das Verhalten logisch findet und ob es sauber nur das aufnimmt, was in der Time-Selection drin ist._

## Ripple Cut und Outtakes
- RippleCut  
_5.2: Ripple Cut konnte Items ohne aktiven Take(z.B. Text-Items) nicht schneiden. Das ist nun behoben. Also mal Text-Items einfügen und schauen, ob Ripple Cut wieder funktioniert._  
_5.2: Ripple Cut hat die Item-Auswahl nicht entfernt, was schnelles bearbeiten von Items umständlich gemacht hat. Das ist nun behoben. Itemauswahl sollte nach Ripple Cut entfernt sein._  
_5.2: Wenn eine Zeitselektion bis zu einem Marker gesetzt wurde, so wurde der Marker direkt am Ende der Zeitselektion nicht mitverschoben. Das ist nun behoben. Also mal ne Timeselection so setzen, dass ihr Ende exakt an nem Marker ist. Macht dann Ripple Cut und schaut, ob der Marker am Ende der Timeselection korrekt verschoben wird oder still stehen bleibt._  


## Marker Management  
- Chaptermarker Import  
_5.2: Kapitelmarkenimport setzte die Marker an die Position des nächsten Markers, nicht des aktuellen Markers. Das ist nun behoben. _  
_5.2: es gibt einen neuen Menüpunkt "Import chapter markers from chapter marker file" im Podcast-Menü -> 3. Post Production -> Chapter markers (in Post-Production), mit der es möglich ist, exportierte Kapitelmarkendateien wieder zu importieren. Importiert mal die Kapitelmarken aus nem exportieren Kapitelmarkenfile_   
_5.2 : es gibt einen neuen Menüpunkt "Import chapter markers from chapter marker file at editcursor-position(Ultraschall)" im Untermenu "Chapter markers (in Post-Production)", der es einem ermöglicht exportierte Kapitelmarken ab der Position des Editcursors einzufügen. Prüft mal, ob die importierten Kapitelmarken nun relativ zum Editcursor korrekt eingefügt werden.

- Marker Dashboard   
_Wenn man als Kapitelmarkenbild ein anderes Format genutzt hat als die unterstützten .png oder .jpg, dann erschien eine kryptische Fehlermeldung. Das ist nun behoben. Testet also mal Kapitelmarkenbilder mit anderen Formaten wie webp oder Ähnliches. Es sollte ne Fehlermeldung kommen._  
_5.2: Bei Takes ohne Source-Datei konnte es zu einem Crash kommen. Das ist nun behoben. Fügt also nen Text-Item ein und geht mal ins Marker Dashboard. Es sollte nun keine Fehlermeldung mehr kommen._

## Playsound Actions
_5.2: Es ist nun möglich sich eine Action in der Actionliste zu erstellen, die einen bestimmten Sound in der Soundboardspur abspielt oder in der Soundboardspur ablegt.
Dazu in der Actionliste die Action "Sounds: Create new audio-play-action for soundboard track" raussuchen und starten. Im sich öffnenden Dialog kann man nun die Sounddatei auswählen, testanhören(Soundboardspur ist dafür notwendig!), auswählen ob eine Kapitelmarke eingefügt werden soll immer wenn der Sound abgespielt wird, ob der Sound abgespielt werden soll oder als Audiodatei in die Soundboardspur eingefügt werden soll sowie das Volume.
Hat man alles eingestellt, klickt man auf "Create audioplay-action" und wird gefragt, ob man das Audio auch auf einen Shortcut legen will(Tastatur oder einen Midi-Controller).
Danach kann der Sound immer per Tastendruck abgespielt werden, wenn eine Soundboardspur vorliegt.
Die Action kann man in der Actionliste finden, wenn man nach dem Dateinamen der verwendeten Sounddatei sucht.

Einfach mal testen, ob das so funzt, wie beschrieben und ob Ihr das hinbekommt. Wenn Ihr hängen bleibt und nicht wisst, was zu tun ist, bitte nachfragen. Weil das nen Hinweis darauf ist, dass das Feature eventuell zu kompliziert ist.

Wichtig: abgespielte Sounds könnt Ihr nur hören mit nem Soundboard-Track im Projekt, erstellt also vorher einen. 

Testet auch, ob ne gestartete Aufnahme im Soundboard-Track den abgespielten Sound ordentlich mitschneidet, oder ob der Sound nur zu hören ist aber in der Aufnahme fehlt._
