Zum Ablauf:
Die aktuell benötigte Version ist Reaper 7.86.

Testet Ultraschall 5.2 mal im Produktivbetrieb, ob noch alles sich so verhält, wie Ihr es gewohnt seid. Bei sämtlichen Abweichungen, meldet uns:
a) was wolltet Ihr tun(welchen Shortcut/Button habt ihr z.B: geklickt)?
b) was hattet Ihr erwartet an Verhalten?
c) was ist stattdessen passiert?
Schickt uns auch das Projekt, an dem Ihr arbeitet(nur die rpp-Datei) und speichert es einmal ab, NACH dem fehlerhaften Verhalten(als "Fehler-Nachher.rpp"), dann macht Undo, dann speichert es nochmal unter "Fehler-Vorher.rpp").
Gebt auch unbedingt an, welches Betriebssystem Ihr benutzt habt und macht gern Screenshots.
Bonuspunkte, wenn Ihr ein Screenvideo vom fehlerhaften Verhalten macht, das könnt Ihr am Besten mit LiceCap: https://www.cockos.com/licecap/
Faustregel ist: gebt uns lieber zuviel Infos als zu wenige. Je mehr wir wissen, umso eher können wir das Problem nachstellen und fixen.

Ansonsten gibt es noch viele Bugfixes und neue Features, die Ihr mal testen solltet. Seid dabei mutig und benutzt die Sachen so wie es gedacht ist und auch so wie es nicht gedacht ist und gebt uns Feedback.
Gebt uns auch bitte Feedback, wenn Ihr nicht versteht, wie ein Feature funktioniert, auch das hilft uns da nochmal nachzuschrauben.

Und gebt uns gern Feedback, wenn etwas genauso funktioniert, wie es gedacht ist. dann können wir das als "funktioniert" abhaken.


Hier nun noch eine Liste an Dingen, die neu/geändert sind in ULtraschall 5.2 und getestet werden müssen.

## System
_Update auf 1.3.10.0_  
- 5.2: Update Reaper-Version auf 7.78

##GUI
- bitte mal testen, ob das Fenster des Startscreens und der Ultraschall Settings in der richtigen Größe erscheinen, also weder zu klein noch zu groß.
Gebt beim Feedback dazu an, ob welches Betriebssystem Ihr benutzt habt und ob Euer Rechner HiDPI/Retina unterstützt.
Wichtig: auf Retina-Macs werden angeschlossene externe Bildschirme als nicht-Retina behandelt. Wenn Ihr also mit nem externen Monitor am Mac testet und da Auffälligkeiten Euch auffallen, sagt bitte dazu, ob Ihr nen externen Monitor benutzt habt.

## Installer
- 5.2: Rosetta(Mac)  
_Der Installer verlangt auf MacOS nicht mehr eine Rosetta-Installation. Bitte testen, ob das auch auf neueren MacOS-Versionen ohne Rosetta ordentlich alles funktioniert. Wenn nicht, sollte schon beim Start von Ultraschall ne Fehlermeldung erscheinen.
Prüft auch, ob in der Actionliste die Action "ULTRASCHALL: Export chapter markers..." vorhanden ist. Wenn nicht, meldet uns das auf jeden Fall!_

## User Interface und Dialoge
- Soundcheck  
_5.2: Die Größe des Soundcheck-Fensters wird nicht mehr forciert, da das Verhalten auf Linux zu Problemen geführt hat._  
- Toolbar Buttons  
_5.2: Follow-Mode und Mouse-Over-Mode-Buttons wurden nicht korrekt umgestellt auf richtigen Modus, wenn man zwischen Tabs hin und her wechselte, das ist nun behoben (gemeldet von nitramred)_  
_5.2: Das Reaper-Fenster war nicht maximiert beim Erststart, das ist nun behoben(Regression aus 5.1)_
- TCP-Toolbar  
_5.2: Im TCP(der Bereich, wo die Track Controls wie Mute und Solo angezeigt werden) gibt es jetzt Buttons, mit denen man schnell einen Track, einen Studiolink Track und einen Soundboard Track erstellen kann. Das dürfte das Einrichten von Projekten sehr viel einfacher gestalten. Danke an Malik für die Designs der Buttons._
- Ultraschall Settings Dialog  
_5.2: Wir haben den Settings Dialog komplett neu geschrieben und gestaltet. Er sollte nun übersichtlicher sein und ist mit Screenreader bedienbar(benötigt Osara-Extension)_

## Ultraclock  
- Accessibility  
_5.2: Die Uhr ist nun accessible. Einfach die Action "View: Set Keyboardfocus to ULTRASCHALL Clock (helpful for Osara users) (Ultraschall)" ausführen, dann ist die Ultraclock auch per Tastatur steuerbar, bis woanders hingeklickt oder ESC gedrückt wird. Die fokussierten Elemente werden auch an Screen Reader gemeldet. Auch das Hovern über Elemente der Uhr wird an Screen Reader gemeldet. Benötigt die Osara-Extension dafür: [Osara](https://osara.reaperaccessibility.com/)_ 
- Highlighting  
_5.2: Die anklickbaren Elemente werden nun gehighlighted durch heller werden und durch eine Veränderung des Mauscursors._

## Ultraschall Dynamics
- grafischer Bereich  
_5.2: Die Punkte im GFX-Bereich haben nun die Kürzel als Text, damit man weiß, ob es Target (T), Noise Floor (NF) oder Noise Gate (NG) ist. So kann man schnell sehen, welcher Punkt durch welchen Regler beeinflusst wird._  
_5.2: Die Punkte sind jetzt nicht mehr orange sondern in Ultraschall gelb._

## Export
- AudioGram  
_5.2: Kapitelmarkenbilder werden nicht mehr "geisterhaft" in Audiogrammen reingerechnet, konnte bei im Projekt eingefügten Kapitelmarkenbildern passieren_  
_5.2: Wenn man alle Regions als Audiogramme exportierte und auswählte dass der Exportordner geöffnet werden sollte, erschien eine Fehlermeldung. Dies ist nun behoben._  
_5.2: Es gibt nun Portrait(9:16), Landscape(16:9) und Quadratisch(1:1) als Exportmodi._  
_5.2: Unter Umständen konnte eine kryptische Fehlermeldung angezeigt werden wenn es Probleme beim Laden der Covergrafik gab. Es wird jetzt eine sinnvolle Fehlermeldung angezeigt. gemeldet von Karl Urban_

- Playrate  
_5.2: vorm Rendern wird nun die Playrate immer auf 1.0-fach zurück gestellt, so dass das gerenderte Audio nicht mehr kaputt ist. Das ging zwar vorher auch schon, war jedoch nicht so stabil und sollte nun immer laufen. Auch beim Rendern von Audiogrammen wird die Playrate zurück gestellt. - gewünscht von Malik Aziz_
- Export von MP3-Metadaten ins Clipboard  
_5.2: es gibt nun eine Action "Export: Get metadata from file and store it into the clipboard(Ultraschall)", die es einem ermöglicht die Metadaten einer MP3-Datei ins Clipboard zu packen. Optional kann man auch die Covergrafik exportieren. Auch verfügbar im Podcast-Menü._

## Aufnahme  
- Tape Mode  
_5.2: Wenn man eine Aufnahme an einer Stelle gestartet hat, wo bereits Aufnahmen existierten, wurden sogenannte Takes erzeugt, sprich, die Aufnahmen wurden aufgeteilt in die alte und die neue Aufnahme untereinander, so dass man die beste Aufnahme auswählen konnte. Das hat über die Jahre zu vielen Verwirrungen geführt. Wir haben daher nun Tape Mode aktiviert, bei dem die Aufnahme einfach in die bestehende Aufnahme eingefügt wird, als hätte man die vorherige Aufnahme zerschnitten, verschoben und eine neue Aufnahme dazwischen gepackt. Das sollte weitaus intuitiver für die Meisten sein.
Wer das alte Verhalten haben möchte, startet in der Actionliste einfach die Action "Options: New recording splits existing items and adds takes (default)"_

## Navigation
- Ctrl+rechts  
_5.1.1: Während der Wiedergabe sprang nur der Editcursor, nicht der Playcursor weiter, im Gegensatz zu Ctrl+links. Das ist nun gefixt. - danke an Malik Aziz_    
_5.2: Während Wiedergabe sprang der Playcursor nur zum nächsten Marker rechts vom Edit-Cursor. Jetzt springt es zum nächsten Marker rechts vom Playcursor. Wenn Wiedergabe gestopped ist, springt es weiterhin zum nächsten Cursor rechts vom Edit-Cursor. - danke an Malik Aziz_  
- Shuttle-Skripte(JKL)  
_5.2: Shift+J und Shift+L springen einen kurzen Schritt zurück oder vorwärts und spielen das dort vorhandene Audio mit ab. Die Schrittweite ist in den Ultraschall Settings einstellbar_

## Recording
- Muting  
_5.2: Das muten mit Alt+Y konnte manchmal kaputte Mutespuren erzeugen. Das ist nun gefixt._
- Replace Recording  
_5.2: Replace Recording erlaubt es den Bereich in einer Zeitselektion neu aufzunehmen. Dazu macht man eine Zeitselektion, schaltet die Tracks, auf denen aufgenommen werden soll auf scharf, setzt den Editcursor vor die Zeitselektion und wählt das Shortcut Ctrl+Alt+Shift+R. Dabei gibt es zwei Modi, die in den Settings auf der Recording-Seite eingestellt werden können: einmal mit Preview(dann wird die aufzunehmende Stelle einmal abgespielt, dann 3 Sekunden Pause, dann startet die Aufnahme) und einmal ohne Preview, so dass die Aufnahme sofort startet._

## Ripple Cut und Outtakes
- RippleCut  
_5.2: Ripple Cut konnte Items ohne aktiven Take(z.B. Text-Items) nicht schneiden. Das ist nun behoben. (Regression aus 5.1)_  
_5.2: Ripple Cut hat die Item-Auswahl nicht entfernt, was schnelles bearbeiten von Items umständlich gemacht hat. Das ist nun behoben. (Regression aus 5.1)_  
_5.2: Wenn eine Zeitselektion bis zu einem Marker gesetzt wurde, so wurde der Marker direkt am Ende der Zeitselektion nicht mitverschoben. Das ist nun behoben._  


## Marker Management  
- Chaptermarker Import  
_5.2: Kapitelmarkenimport setzte die Marker an die Position des nächsten Markers, nicht des aktuellen Markers. Das ist nun behoben. Danke an Joram_  
_5.2: es gibt einen neuen Menüpunkt "Import chapter markers from chapter marker file" im Podcast-Menü -> 3. Post Production -> Chapter markers (in Post-Production), mit der es möglich ist, exportierte Kapitelmarkendateien wieder zu importieren. Gewünscht von ruppbe._  
- Go to Next Marker  
_5.2 : es gibt einen neuen Menüpunkt "Import chapter markers from chapter marker file at editcursor-position(Ultraschall)" im Untermenu "Chapter markers (in Post-Production)", der es einem ermöglicht exportierte Kapitelmarken ab der Position des Editcursors einzufügen. gewünscht von Max Jacob Ost_
- Marker Dashboard   
_Wenn man als Kapitelmarkenbild ein anderes Format genutzt hat als die unterstützten .png oder .jpg, dann erschien eine kryptische Fehlermeldung. Das ist nun behoben. gemeldet von Malik Aziz_  
_5.2: Bei Takes ohne Source-Datei konnte es zu einem Crash kommen. Das ist nun behoben. gemeldet von Thomas Kahle_

## Playsound Actions
_5.2: Es ist nun möglich sich eine Action in der Actionliste zu erstellen, die einen bestimmten Sound in der Soundboardspur abspielt oder in der Soundboardspur ablegt.
Dazu in der Actionliste die Action "Sounds: Create new audio-play-action for soundboard track" raussuchen und starten. Im sich öffnenden Dialog kann man nun die Sounddatei auswählen, testanhören(Soundboardspur ist dafür notwendig!), auswählen ob eine Kapitelmarke eingefügt werden soll immer wenn der Sound abgespielt wird, ob der Sound abgespielt werden soll oder als Audiodatei in die Soundboardspur eingefügt werden soll sowie das Volume.
Hat man alles eingestellt, klickt man auf "Create audioplay-action" und wird gefragt, ob man das Audio auch auf einen Shortcut legen will(Tastatur oder einen Midi-Controller).
Danach kann der Sound immer per Tastendruck abgespielt werden, wenn eine Soundboardspur vorliegt.
Die Action kann man in der Actionliste finden, wenn man nach dem Dateinamen der verwendeten Sounddatei sucht._
