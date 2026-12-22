Ultraschall 5.1 Releasevideo(Youtube): https://www.youtube.com/watch?v=ypGYygd9R90

## System

- REAPER: Update auf die Version 6.83
- API: Update der Ultraschall-API auf Version 5.3   
_mit 1.663 LUA-Funktionen um Podcasting-Features in REAPER komfortabler programmieren zu können._  
- SWS  
_Update auf Version v2.14.0.7_
- JS-Extension  
_Update auf 1.3.10.0_  
- 5.2: Update Reaper-Version auf 7.78

## Linux Version  
- Es gibt nun eine Version für Linux.  
_Unterstützt werden die Distribution Ubuntu 22.04. Andere Distributionen funktionieren vielleicht auch, sind aber von uns mangels Testkapazitäten nicht überprüfbar und daher nicht offiziell unterstützt._
- Support und Linux-Community: [Sendegate Forum](https://sendegate.de/c/ultraschall/ultraschall-auf-linux/86)
- 5.1.1: StudioLink OnAir  
_Funktionierte nicht. Ist nun behoben._
- 5.1.1: Visuelle Anpassungen  
_Unter Linux war die Anzeige von Ultraschall noch nicht so ganz rund. Jetzt sind viele UI-Elemente im gleichen Farbton und Texte passen nun sauber in Buttons rein._

## Installer

- 5.1.1: Track- und Projecttemplates  
_Die Templates wurden vom Installer bisher in ein Backup verschoben. Ab der 5.1.1 bleiben diese nun erhalten. - danke an Heiko Panjas_
- 5.1.1: Versionscheck  
_Beim Start von Ultraschall nach der Installation warnen wir nun einmalig, wenn die falsche Reaper-Version installiert wurde, inklusive einem Link, wo die richtige Version von Reaper zu finden ist._
- 5.2: Rosetta  
_Der Installer verlangt auf MacOS nicht mehr eine Rosetta-Installation._  

## User Interface und Dialoge

- Hilfe und Anleitung  
_Alle Dialoge von uns haben nun einen Hilfe-Button, der direkt zur passenden Seite im [Ultraschall Handbuch](https://ultraschall.github.io/ultraschall-manual/) führt. Das Handbuch ist jetzt auch verlinkt im Podcast-Menü > Help and Documentation > Open Ultraschall User Guide._
- LUFS-Monitoring  
_Kosmetische Veränderungen für Non-Retina Auflösungen._
- Warnung vor gemuteten Tracks  
_Die Warnung vorm Rendern, dass es gemutete Tracks gibt, zeigt nun auch an, wenn der Master-Track gemutet ist._
- Sanfter ZoomOut  
_Wenn man bisher herausgezoomt hat, so sprangen die Zoomstufen in großen Schritten von einer Stunde zu zwei Stunden zu vier Stunden, etc.
Zoomen ist jetzt sanfter, wenn man weiter herauszoomt, so dass die Sprünge nicht mehr so groß sind. Die Feinheit des Zoom-Out kann in den Settings eingestellt werden. gewünscht von Simon_
- Gui Refresh  
_Wenn man die Fenstergröße von unseren Dialogen geändert hat, so wurde der Inhalt nicht neu gezeichnet. Das ist nun behoben, so dass die Fenster verkleinern/vergrößern kein Problem mehr darstellt._
- Anpassung der Skalierung  
_Beim Einstellen eines Skalierungsfaktors>2, wurden die Guis wieder in 1-facher Größe angezeigt. Jetzt wird die Größe auf 2-fach angepasst._
- Typo in Prepare all tracks for editing-dialog  
_Im Dialog von Prepare all tracks for editing wurde gefragt, dass man "make shure" soll, obwohl es "make sure" heißen sollte. gefixt von phako_
- Soundcheck  
_5.2: Die Größe des Soundcheck-Fensters wird nicht mehr forciert, da das Verhalten auf Linux zu Problemen geführt hat._  
- Toolbar Buttons  
_5.2: Follow-Mode und Mouse-Over-Mode-Buttons wurden nicht korrekt umgestellt auf richtigen Modus, wenn man zwischen Tabs hin und her wechselte, das ist nun behoben (gemeldet von nitramred)_  
_5.2: Das Reaper-Fenster war nicht maximiert beim Erststart, das ist nun behoben(Regression aus 5.1)_
- TCP-Toolbar  
_5.2: Im TCP(der Bereich, wo die Track Controls wie Mute und Solo angezeigt werden) gibt es jetzt Buttons, mit denen man schnell einen Track, einen Studiolink Track und einen Soundboard Track erstellen kann. Das dürfte das Einrichten von Projekten sehr viel einfacher gestalten. Diese Buttons weisen die Tracks auch dem nächsten, unbenutzten Audiointerface-Input zu, so dass man das nicht mehr per Hand einstellen muss. Danke an Malik für die Designs der Buttons._
- Ultraschall Settings Dialog  
_5.2: Wir haben den Settings Dialog komplett neu geschrieben und gestaltet. Er sollte nun übersichtlicher sein und ist mit Screenreader bedienbar(benötigt Osara-Extension)_

## Ultraclock  
- LUFS-Lautheits-Messung  
_Für die LUFS-Messung wird man nun aufgefordert in die Clock reinzuklicken um die Messung zu aktivieren. Das erspart zusätzliche, manuelle Schritte, die bislang notwendig waren._
- Projektzeit-Toggle  
_Wenn man auf die Projektzeit klickt, kann man nun toggeln zwischen aktueller und noch restlicher Projektzeit._
- Accessibility  
_5.2: Die Uhr ist nun accessible. Einfach die Action "View: Set Keyboardfocus to ULTRASCHALL Clock (helpful for Osara users) (Ultraschall)" ausführen, dann ist die Ultraclock auch per Tastatur steuerbar, bis woanders hingeklickt oder ESC gedrückt wird. Die fokussierten Elemente werden auch an Screen Reader gemeldet. Auch das Hovern über Elemente der Uhr wird an Screen Reader gemeldet. Benötigt die Osara-Extension dafür: [Osara](https://osara.reaperaccessibility.com/)_ 
- Highlighting  
_5.2: Die anklickbaren Elemente werden nun gehighlighted durch heller werden und durch eine Veränderung des Mauscursors._
- Bugfixes  
_Die Uhr konnte bei manchen Soundcheck-Anzeigen Reaper verlangsamen. Das wurde neu implementiert und beschleunigt. Das klicken auf die LUFS-Messung 
 öffnet jetzt das LUFS-Metering-Plugin im Master-Track, was vorher nicht immer der Fall war und zu Fehlern führte. Es gab desweiteren kosmetische Veränderungen für Non-Retina Auflösungen._   
_5.1.1: Einstellungen wurden nicht gespeichert(Regression aus 5.1) - das ist nun behoben_

## Ultraschall Dynamics
- grafischer Bereich  
_5.2: Die Punkte im GFX-Bereich haben nun die Kürzel als Text, damit man weiß, ob es Target (T), Noise Floor (NF) oder Noise Gate (NG) ist. So kann man schnell sehen, welcher Punkt durch welchen Regler beeinflusst wird._  
_5.2: Die Punkte sind jetzt nicht mehr orange sondern in Ultraschall gelb._

## Export
- AudioGram  
_Man kann neu eine Stelle des Podcasts als kleines Video exportieren für Social Media, etc. Dazu eine Zeitselektion machen und im Export-Assistant ein Cover hinzufügen, dort den "Export MP4 Audiogram"-Button klicken und den Anweisungen folgen._  
_5.1.1: Audiogramme rendern nun bedeutend schneller_  
_5.1.1: Der eingegebene Titel hat nun einen Dropshadow, so dass der Text besser auf verschiedenen Untergründen zu sehen sein sollte._  
_5.1.1: Es gibt nun die Action "Export: Render regions as audiogram(Ultraschall)", die alle Regions als Audiogramme auf einem Schlag exportiert._  
_5.2: Kapitelmarkenbilder werden nicht mehr "geisterhaft" in Audiogrammen reingerechnet(Regression aus 5.1.1)_  
_5.2: Wenn man alle Regions als Audiogramme exportierte und auswählte dass der Exportordner geöffnet werden sollte, erschien eine Fehlermeldung. Dies ist nun behoben._  
_5.2: Es gibt nun Portrait(9:16), Landscape(16:9) und Quadratisch(1:1) als Exportmodi._  
_5.2: Unter Umständen konnte eine kryptische Fehlermeldung angezeigt werden wenn es Probleme beim Laden der Covergrafik gab. Es wird jetzt eine sinnvolle Fehlermeldung angezeigt. gemeldet von Karl Urban_
- Render Preset Auswahl    
_Wenn man den Render as-Button in der Export-Toolbar klickt, erscheint ein Menü, in welchem man auswählen kann, mit welchem Render-Preset der Render to File-Dialog geöffnet werden soll. Man kann auch das zuletzt verwendete auswählen._
_5.1.1: die Presets erscheinen jetzt direkt im Menü und nicht mehr im Untermenü. - gewünscht von Malik Aziz_
- M4A-Export  
_Unter Windows kann man jetzt auch m4a als Audioformat exportieren._
- Render Presets  
_Benannte man das Preset MP3 um in mp3, so wurde es nicht mehr erkannt und eine Fehlermeldung erschien. Presets können nun groß und klein geschrieben benannt sein. gemeldet von Malik Aziz_
- Quick Snippet Render  
_Es gibt eine neue Action, die es schnell einem erlaubt die Time-Selection als Flac rauszurendern. Man wählt eine Time-Selection, startet die Action "Quick render of the snippet in time selection as Flac", gibt einen Namen ein und dann wird die Projektstelle rausgerendert. Das Ergebnis wird im Projektordner/RenderedSnippets gespeichert.
Die Dateinamen beinhalten die Projektposition, an der man die Stelle herausgerendert hat.

Die Option ist auch im Podcast-Menü -> Export zu finden_
_5.2: fragt nun nach, ob nach dem Export die Datei im Explorer/Finder gezeigt werden soll._
- Youtube-Chapters  
_Im Menü Podcast > Chapter markers gibt es jetzt einen Menüpunkt namens "Export Youtube Chapters to Clipboard", der die Kapitelmarken im Youtube-Kapitelmarkenstil in die Zwischenablage packt. Diese kann man in der Description des zu erstellenden Youtube-Videos nutzen, um Kapitelmarken zu setzen._  
_5.2: Edit und andere Marker wurden mit exportiert. Jetzt sind es nur noch die Chaptermarker._
- Kapitelmarken URLs    
_Das Exportieren von Kapitelmarken als chapters.txt-Datei unterstützt neu eingegebene Kapitelmarken-URLs. Somit ist der Import von Kapitelmarken mit Urls etwas leichter für PodLove. gewünscht von d33pjs_
- Render Fertig-Ping  
_Es gibt jetzt die Möglichkeit einen Sound abspielen zu lassen, wenn das Rendering fertig ist/abgebrochen wird. Dazu in den Settings den Punkt "Ping sound when render is finished/aborted" anwählen. gewünscht von Einigen über die Jahre_
- Playrate  
_5.2: vorm Rendern wird nun die Playrate immer auf 1.0-fach zurück gestellt, so dass das gerenderte Audio nicht mehr kaputt ist. Das ging zwar vorher auch schon, war jedoch nicht so stabil und sollte nun immer laufen. Auch beim Rendern von Audiogrammen wird die Playrate zurück gestellt. - gewünscht von Malik Aziz_
- Export von MP3-Metadaten ins Clipboard  
_5.2: es gibt nun eine Action "Export: Get metadata from file and store it into the clipboard(Ultraschall)", die es einem ermöglicht die Metadaten einer MP3-Datei ins Clipboard zu packen. Optional kann man auch die Covergrafik exportieren. Auch verfügbar im Podcast-Menü._

## Aufnahme  
- Tape Mode  
_5.2: Wenn man eine Aufnahme an einer Stelle gestartet hat, wo bereits Aufnahmen existierten, wurden sogenannte Takes erzeugt, sprich, die Aufnahmen wurden aufgeteilt in die alte und die neue Aufnahme untereinander, so dass man die beste Aufnahme auswählen konnte. Das hat über die Jahre zu vielen Verwirrungen geführt. Wir haben daher nun Tape Mode aktiviert, bei dem die Aufnahme einfach in die bestehende Aufnahme eingefügt wird, als hätte man die vorherige Aufnahme zerschnitten, verschoben und eine neue Aufnahme dazwischen gepackt. Das sollte weitaus intuitiver für die Meisten sein.
Wer das alte Verhalten haben möchte, startet in der Actionliste einfach die Action "Options: New recording splits existing items and adds takes (default)"_

## Navigation

- Skip Loop Playback, retain view when Follow Mode is off  
_Skip Loop Playback verschiebt den View zum Anfang der Time-Selection wenn ausgeführt. Das kann unerwünscht sein wenn man das Ende der Time-Selection passend zurecht schieben möchte, nicht den Anfang. Daher gibt es nun weitere Versionen der Action, die den eingestellten View erhalten, wenn der Follow-Mode ausgeschaltet ist. Diese haben "retain view" im Namen. gewünscht von Tim Pritlove_
- Ctrl+rechts  
_5.1.1: Während der Wiedergabe sprang nur der Editcursor, nicht der Playcursor weiter, im Gegensatz zu Ctrl+links. Das ist nun gefixt. - danke an Malik Aziz_    
_5.2: Während Wiedergabe sprang der Playcursor nur zum nächsten Marker rechts vom Edit-Cursor. Jetzt springt es zum nächsten Marker rechts vom Playcursor. Wenn Wiedergabe gestopped ist, springt es weiterhin zum nächsten Cursor rechts vom Edit-Cursor. - danke an Malik Aziz_  
- Shuttle-Skripte(JKL)  
_5.2: Shift+J und Shift+L springen einen kurzen Schritt zurück oder vorwärts und spielen das dort vorhandene Audio mit ab. Die Schrittweite ist in den Ultraschall Settings einstellbar_

## Recording
- Muting von Tracks während der Aufnahme  
_Es ist jetzt möglich Huster oder Ähnliches schon während der Aufnahme zu muten. Dazu eine Zeitselektion machen, die Maus über den Track bewegen wo gemutet werden soll und dann Alt+Y, was die Action "Time Selection: Mute track under mouse within time-selection(Ultraschall)" auslöst. So kann man Arbeit aus der Post-Produktion schon während der Aufnahme erledigen.   
Es gibt auch als Alternative eine Action namens "Time Selection: Mute selected tracks within time-selection(Ultraschall)", die das Muten der Time-Selektion auf ausgewählten Tracks macht und man sich auch auf einen Shortcut setzen kann. gewünscht von Malik Aziz_
- Ripple Insert Recording  
_Edit Marker wurden verändert, wenn man Ripple Insert Recording benutzt hat. Dies wurde behoben. gemeldet von Max Jacob Ost_  
_5.1.1: Es wurden keine sauberen Undo-Punkte erzeugt, so dass Undo und Redo Marker und Items im Projekt unvorhergesehen verschieben konnte. Das ist nun behoben, so dass mit ein paar Mal Undo die Aufnahme rückgängig und ein paar Mal Redo die Aufnahme wieder hergestellt werden kann._  
_5.2: Das muten mit Alt+Y konnte manchmal kaputte Mutespuren erzeugen. Das ist nun gefixt._
- Replace Recording  
_5.2: Replace Recording erlaubt es den Bereich in einer Zeitselektion neu aufzunehmen. Dazu macht man eine Zeitselektion, schaltet die Tracks, auf denen aufgenommen werden soll auf scharf, setzt den Editcursor vor die Zeitselektion und wählt das Shortcut Ctrl+Alt+Shift+R. Dabei gibt es zwei Modi, die in den Settings auf der Recording-Seite eingestellt werden können: einmal mit Preview(dann wird die aufzunehmende Stelle einmal abgespielt, dann 3 Sekunden Pause, dann startet die Aufnahme) und einmal ohne Preview, so dass die Aufnahme sofort startet._

## Post Produktion
- Manuelles Ducking von Tracks  
_Es gibt eine neue Action, die manuelles Ducking von Tracks in der Post-Produktion erlaubt. Hierzu wählt man die Tracks aus, die geduckt werden sollen, wählt eine Time-Selection und dann führt man die Action "Manual ducking of selected tracks within time-selection(Volume pre fx-envelope)" aus.
In die Volume-Automationsspuren der gewähtlten Tracks werden nun Lautstärkepunkte eingezeichnet und der ausgewählte Zeitbereich herabgesenkt um 8dB. gewünscht von tomtjes_
- Mute Actions  
_Manchmal wurden in der Nachbearbeitung Mute-Punkte nicht ordentlich in die Mute-Spuren gesetzt, was zu kaputten Mute-Spuren führen konnte. Das ist nun behoben._
- 5.1.1: Ctrl+T stellt Tracks nicht mehr scharf  
_Wenn man Ctrl/Cmd+T auswählt, so werden neue Tracks nur noch scharf gestellt, wenn man noch nicht Prepare all Tracks for Editing gemacht hat. - gewünscht von Max Jacob Ost_  

## Ripple Cut und Outtakes
- Outtakes  
_Stellen, die per Ripple Cut herausgeschnitten werden, sammelt Ultraschall im Hintergrund. Diese können dann mit der Action "Outtakes: Insert Outtakes into new project (Ultraschall)" in ein neues Projekt eingefügt werden um so die gesammelten Outtakes eines Projekts zu haben._
- Ignorieren von Locked Tracks  
_Es gibt jetzt die Möglichkeit zu verhindern, dass Tracks, die auf "Lock track controls" gestellt sind, mit geschnitten werden. Damit kann man verhindern, dass z.B. Musikbetten geschnitten werden. Dieser Modus kann in den Settings ein/ausgeschaltet werden. gewünscht von nitramred_
- Reviewing Edit  
_Wenn man bislang RippleCut angewendet hat während Play lief, so blieb wurde die Abspielposition im Audio beibehalten um ein unterbrechungsfreies, weiteres Abhören zu ermöglichen. Hinzugekommen ist ein neuer Modus, der immer nochmal ein paar Sekunden vor dem grad gemachten Schnitt zurück springt, so dass man ihn nochmal anhören kann. Dieser Modus kann in den Settings ein/aus geschaltet werden. Es wird die "Preroll time preview" aus den Ultraschall-Settings verwendet für die Anzahl Sekunden, die vor den Schnitt gesprungen wird. gewünscht von nitramred_
- View bleibt erhalten, wenn Follow Mode aus ist  
_Wenn man einen Schnitt gemacht hat, während Play lief, so sprang der View zum Playcursor, weg vom Schnitt. Das passiert nur noch, wenn der Follow Mode an ist. Ansonsten bleibt der View beim gerade gemachten Schnitt stehen._
- RippleCut  
_5.2: Ripple Cut konnte Items ohne aktiven Take(z.B. Text-Items) nicht schneiden. Das ist nun behoben. (Regression aus 5.1)_  
_5.2: Ripple Cut hat die Item-Auswahl nicht entfernt, was schnelles bearbeiten von Items umständlich gemacht hat. Das ist nun behoben. (Regression aus 5.1)_  
_5.2: Wenn eine Zeitselektion bis zu einem Marker gesetzt wurde, so wurde der Marker direkt am Ende der Zeitselektion nicht mitverschoben. Das ist nun behoben._  


## Marker Management  
- Chaptermarker Import  
_Es können jetzt mit der Action "Markers: Import chapters from file as markers(Ultraschall)" Kapitelmarken aus Audioformaten als Marker importiert werden. Bislang wurde nur WAV unterstützt, was wir auf eine Vielzahl weiterer Formate wie WAV, OGG, OPUS, MP3, etc erweitert haben.
Mit der Action "Markers: Import edit-markers from mediafile as markers(Ultraschall)" erzeugt der Import Edit-Marker.
Beide Actions sind auch im Podcast-Menü verfügbar._  
_5.2: Kapitelmarkenimport setzte die Marker an die Position des nächsten Markers, nicht des aktuellen Markers. Das ist nun behoben. Danke an Joram_  
_5.2: es gibt einen neuen Menüpunkt "Import chapter markers from chapter marker file" im Podcast-Menü -> 3. Post Production -> Chapter markers (in Post-Production), mit der es möglich ist, exportierte Kapitelmarkendateien wieder zu importieren. Gewünscht von ruppbe._  
- Go to Next Marker  
_5.2 : es gibt einen neuen Menüpunkt "Import chapter markers from chapter marker file at editcursor-position(Ultraschall)" im Untermenu "Chapter markers (in Post-Production)", der es einem ermöglicht exportierte Kapitelmarken ab der Position des Editcursors einzufügen. gewünscht von Max Jacob Ost_
_Wenn man mit der Action "Go to Next Marker" ans Ende des Projekts gekommen ist, sprang der Editcursor immer zwischen dem letzten Marker und dem Ende des Projektes hin und her. Das ist nun behoben und der Editcursor bleibt am Ende des Projektes auch dort stehen._
- Edit Marker  
_Mit Shift+E kann man jetzt einen Edit-Marker anlegen, dem man eine Kurzbeschreibung hinzufügen kann. Dadurch weiß man sofort, weshalb man den Marker angelegt hat._
- Markersounds  
_Wenn man zwischen Projekt-Tabs hin und her gewechselt hat, so konnte es sein, dass der Marker-Sound abgespielt wurde, wenn diese Option aktiviert war.
Der Markersound sollte aber nur abgespielt werden, wenn der Playcursor über einen Marker wandert. Dies ist behoben. gemeldet von Philipp Weißmann_
- Marker Dashboard   
_Wenn man als Kapitelmarkenbild ein anderes Format genutzt hat als die unterstützten .png oder .jpg, dann erschien eine kryptische Fehlermeldung. Das ist nun behoben. gemeldet von Malik Aziz_  
_5.2: Bei Takes ohne Source-Datei konnte es zu einem Crash kommen. Das ist nun behoben. gemeldet von Thomas Kahle_

## MagicRouting
_Beim Start wurde MagicRouting automatisch eingeschaltet. Das konnte dazu führen, dass beim Start Routings im zuletzt (wieder)-geöffneten Projekt überschrieben wurden. Es gibt nun eine Einstellung in den Settings, "Always start MagicRouting at startup", mit der man das automatische Einschalten von MagicRouting ausschalten kann.
Das bewirkt, dass der zuletzt eingestellte State des MagicRoutings wieder hergestellt wird beim Start von Ultraschall. War es aus, bleibt es beim Neustart aus. War es an, bleibt es beim Neustart an. gemeldet von Einigen_

## Soundboard
- Playlist-Feature  
_Manchmal spielte die Action für den nächsten Sound in der Soundboard-Playlist den falschen Sound. Dies ist jetzt behoben, dank tomtjes._
- Template Armed  
_5.2: Das Soundboard-Template war nicht gearmed beim Hinzufügen eines Soundboard-Tracks, was dazu führen kann, dass man aus Versehen die Soundboardspur nicht mit aufnimmt._
## Playsound Actions
_5.2: Es ist nun möglich sich eine Action in der Actionliste zu erstellen, die einen bestimmten Sound in der Soundboardspur abspielt oder in der Soundboardspur ablegt.
Dazu in der Actionliste die Action "Sounds: Create new audio-play-action for soundboard track" raussuchen und starten. Im sich öffnenden Dialog kann man nun die Sounddatei auswählen, testanhören(Soundboardspur ist dafür notwendig!), auswählen ob eine Kapitelmarke eingefügt werden soll immer wenn der Sound abgespielt wird, ob der Sound abgespielt werden soll oder als Audiodatei in die Soundboardspur eingefügt werden soll sowie das Volume.
Hat man alles eingestellt, klickt man auf "Create audioplay-action" und wird gefragt, ob man das Audio auch auf einen Shortcut legen will(Tastatur oder einen Midi-Controller).
Danach kann der Sound immer per Tastendruck abgespielt werden, wenn eine Soundboardspur vorliegt.
Die Action kann man in der Actionliste finden, wenn man nach dem Dateinamen der verwendeten Sounddatei sucht._

## Stream Deck  
- Fehlermeldung  
_Wenn die Stream Deck-Software nicht installiert war und man die Stream Deck-Action aufrief, so erschien eine für Normalsterbliche nicht nachvollziehbare System-Fehlermeldung. Die wurde durch eine richtige Fehlermeldung ersetzt._

## Moonlander
- Highscores  
_Eure Highscores vom Podstock sind nun Teil dieser Release. Schafft Ihr diese zu schlagen?_