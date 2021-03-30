# Release Notes

Die nachfolgenden Features werden zur Veröffentlichung ausführlich in unseren Ultraschall-Tutorial-Videos erklärt: [http://ultraschall.fm/tutorials/](http://ultraschall.fm/tutorials/)

## 5.0.3 - 2021-03-xx
- REAPER Version 6.26 wird unterstützt, dadurch wird hoffentlich auf MacOS Big Sur ARM-Rechnern der verwirrende Mikrofon-Rechtebug behoben
- Editing: Funktion der <kbd>Del</kbd> Taste optimiert und mit <kbd>Backspace</kbd> abgeglichen. Die Funktionsweise beider Tasten sowie ihrer Modifier-Tasten im Überblick:
  - <kbd>Backspace</kbd>
    - Ist eine Zeitauswahl gesetzt (Time Selection ist auch im Dashboard sichtbar), wird diese über alle Spuren gelöscht und die entstehende Lücke über alle Spuren durch anrücken der rechts liegenden Inhalte geschlossen (`Ripple Cut`). Auch Marker, Envelopes etc.  werden mit verschoben. Entspricht <kbd>cmd</kbd>+<kbd>x<(kbd>
    - Ist eine Zeitauswahl gesetzt und gleichzeitig ein oder mehrere Items ausgewählt, setzt sich immer die Zeitauswahl durch
    - Sind ein oder mehrere Items ausgewählt, werden diese gelöscht und es entsteht an der ehemaligen Position der Items eine Lücke
    - Sind weder Items ausgewählt noch eine Zeitauswahl gesetzt, aber einer oder mehrere Tracks ausgewählt, werden diese gelöscht (nach Sicherheitsfrage)
  - <kbd>cmd</kbd>+<kbd>Backspace</kbd>
    - Eine eventuell gesetzte Zeitauswahl wird immer ignoriert, ebenso eine Trackauswahl
    - Sind ein oder mehrere Items ausgewählt, werden diese über ihre Länge hinweg über alle Spuren gelöscht und nachfolgende Elemente herangerückt (Ripple Cut)
  - <kbd>opt</kbd>+<kbd>Backspace</kbd> sowie <kbd>Del</kbd> (diese Kombinationen sind mit den gleichen Funktionen belegt)
    - Ist eine Zeitauswahl gesetzt, werden ausgewählte Items unter der Zeitauswahl entlang der Zeitauswahl zerschnitten und der Inhalt gelöscht. Die entstehende Lücke wird nicht aufgefüllt. Mit `Left-Drag`-Ziehen von Maus oder Trackpad kann eine Zeitauswahl über mehrere Spuren gezogen werden um über Spuren hinweg in einer einzigen Bewegung auch gleich die gewünschten Items mit zu selektieren
    - Ist eine Zeitauswahl gesetzt und gleichzeitig ein oder mehrere Items ausgewählt, setzt sich immer die Zeitauswahl durch
    - Sind ein oder mehrere Items ausgewählt, werden diese gelöscht und es entsteht an der ehemaligen Position der Items eine Lücke (entspricht hier dem Verhalten von <kbd>Backspace</kbd>)
    - Sind weder Items ausgewählt noch eine Zeitauswahl gesetzt, aber einer oder mehrere Tracks ausgewählt, werden diese gelöscht (nach Sicherheitsfrage, entspricht hier dem Verhalten von <kbd>Backspace</kbd>)
- Edge case im Playlist Feature des Soundbards korrigiert, danke an @tomtjes
- Soundboard: Das Ducking des Soundboards kann nun auch in der Phase des Editings aktiviert werden. Dies ermöglich es, Fehler die Live passiert sind auszugleichen oder das Ducking auch in gebauten Beiträgen einzusetzen. Die Funktion muss über die `Ultraschall-Settings` aktiviert werden und funktioniert nur zusammen mit dem `MagicRouting` im Preset <kbd>Schnitt</kbd>.

## 5.0.2 - 2021-03-26
- Installer robuster in diversen Edge-Cases
- Typos im AMP-Workflow korrigiert
- Shortcut `Insert empty item` auf `cmd`+`alt`+`shift`+`t` verschoben und nicht mehr global gesetzt um unerwünschte Effekte in der Timeline zu unterbinden beim Danebengreifen
- Bugfix: Verhindert Ultraschall Dashboard Klick-Fehler wenn keine LUFS-Anzeige ausgewählt ist (Danke an @shiller79)
- Bugfix: In seltenen Fällen konnte der Auto-Trackheight Mechanismus in einer Endlosschleife landen (Danke an @C_Bruegmann)
- Bugfix: Die Ausgabe bei Align Items gibt nun auch dann den richtigen Wert aus, wenn sich unter den beiden Spuren noch weitere befinden (Danke an @derphilipp)


## 5 RC2 - 2021-03-17
- Pattern für Speichernamen des MP3 Presets korrigiert
- Etwas robustere Anzeige der Soundboard GUI wenn dieses mit `tab` frisch angelegt wurde. Es besteht aber immer noch die Möglichkeit, dass das Laden der Soundboard-GUI mal länger dauert, obwohl der FX schon eingetragen ist - gegen diese Race Condition gibt es kein wirkliches Mittel. Müssen die Leute dann nochmal `tab` drücken oder den FX-Slot selber anwählen.
- OS-spezifische Dateien für Installer angelegt (Projekt tempaltes, track Templates, reaper-kb.ini

## 5 RC1 - 2021-03-1x
- Für die Neuberechnung von temporären Audiofiles durch Glue, Freeze etc. wird nun WavPack 32Bit Float eingesetzt, um verzerrungsfreien Headroom für die AMP-Effektkette auch nach Editing zu haben. 
- Nach all den Jahren: endlich konsistente magnetische Snap-Settings für alle Itemkanten, Marker, Regionen.
- Vereinfachte Schnittfunktionen mit Mausklick:
  - `shift`+`cmd`+Linksklick auf Item: Kürze Item unter Mousecursor am Ende
  - `shift`+`alt`+Linksklick auf Item: Kürze Item unter Mousecursor am Anfang
  - `cmd`+ Doppelklick: Normalisiere selektierte Items auf -23 LUFS
  - `cmd`+`alt`+ Doppelklick: setze alle Normalisierungen wieder zurück

## 5 Beta 6 - 2021-03-11
- Der Shortcut `shift`+`z` zoomt den Arrangeview auf eine Zeitauswahl oder auf selektierte Items. Die Auswahl wird dann aufgehoben. Bei nochmaligem Drücken wird auf die ursprüngliche Zoomstufe zurück gesprungen.
- Der Shortcut `alt`+`z` löst die automatische Spurhöhenanpassung manuell aus, sofern diese in den Settings aktiviert ist.
- MacOS: deutlich flüssigeres Scroll- und Zoomverhalten der Timeline
- Ultraschall AMP: der Limiter-Effekt für den Masterkanal wurde durch einen deutlich leistungsstärkeren ersetzt, der sich auch von extremen Korrekturen nicht aus der Ruhe bringen lässt. Keine Verzerrung oder Knacksen irgendwo, pures Audio-Gold (von 9 Kandidaten auserwählt)
- Weitere Optimierung von Ultraschall AMP durch weniger aggressiven Limiter auf den Ultraschall Dynamics 2 Effekten der Einzelspuren
- LU-Meter auf 30Hz verdoppelt für flüssigere Animationen
- Bei der Projektvorlage `StudioLink` wird die Reihenfolge von lokaler Spur und StudioLink Spur umgedreht (letztere jetzt unten)
- Neue Projektvorlage `StudioLink und Soundboard`
- Prepare all tracks for editing: Wenn noch Tracks im Projekt sind mit aktivem StudioLink Plugin wird darauf hingewiesen, unbedingt als erstes im Webbrowser Interface die Verbindungen zu beenden um Abstürzen vorzubeugen


## 5 Beta 5 - 2021-03-04
- REAPER Version 6.25 wird unterstützt
- Die Automagische Spurhöhenberechnung ist robuster bei hohen Auflösungen, alle Tracks sollten jetzt (bis zu ihrer Minimalhöhe) immer zu sehen sein
- Tracks werden jetzt auch neu eingefärbt, wenn sie mit Cut&Paste angelegt werden von bestehenden
- Performance von Höhenanpassung und Einfärbung erhöht
- Workflows: Zu verschiedenen, nicht selbsterklärenden, schrittweisen Abläufen gibt es im Podcast-Menü einen neuen Abschnitt "Workflows" der als Erinnerungsstütze dienen kann. Derzeit eingestellt: die neue Ultraschall AMP - Automated Mixing Pipeline, sowie der Umgang mit Double-Endern.
- Neue Aktion, um die benötigten Effekte für Ultraschall AMP auf ausgewählten Spuren zu setzen und/oder zu aktivieren (im Menü-Zweig Workflows)
- Zur besseren Verständlichkeit wurde "local Monitoring" in "Direct Monitoring" umbenannt
- Effekte: in einem neuen Ordner "Best of Breed" werden einige herausragende, freie Effekte angeboten: ReEQ (Equalizer der an Fabfilter angelehnt ist), Smooth Limiter (Limiter der sehr anschaulich den Grad des Eingreifens visualisiert), Spectrum Matcher (EQ mit Lernfunktion, um den Klang von Mikros aneinander anzupassen), TriLeveler2 (Alternative zu unserem Dynamics 2 Effekt), ReaXcomp (Grafischer Multiband-Kompressor der Spitzenklasse)
- "Split Items at time selection" `shift`+`s` deselektiert nun die Zeitauswahl nach dem Schnitt, das führt zu mehr Klarheit was ausgewählt ist
- Der Edit-Cursor zeigt nun mit einer Klammer an, wohin ein Item eingefügt würde aus der Zwischenablage (zuletzt selektierter Track)


## 5 Beta 4 - 2021-02-22
- REAPER Version 6.23 wird unterstützt
- Update der Ultraschall API auf Version 4.2.003
- Editing: `Backspace` löst nun einen Ripple-Cut aus, wenn eine Zeitselektion vorliegt. `Del` löscht die Inhalte aus deiner Zeitselektion.
- Editing: `alt`+`cmd`+`x` macht einen Ripple-Cut mit nachgelagertem Preview des Schnittes.
- Transport: `alt`+`cmd`+`left` und `alt`+`cmd`+`right` springen zur nächsten Itemkante (bei ausgewählten Tracks nur auf ebendiesen), springen um den in den US-Settings angegebenen Wert des Previews zurück und spielen den Schnitt ab. Perfekt zum schnellen Kontrollieren aller Schnitte in einem Projekt.
- Marker: Wenn mit `shift`+`m` Kapitelmarken mit Namen eingefügt werden, hat man deutlich mehr Platz den Namen zu editieren.
- Bugfix: Auch die Anzeige von Envelope-Spuren führt nun wieder zu einer Neuberechnung der Track-Höhen.
- Bugfix: Die Berechnung von Spurhöhen landet nun bei vielen Spuren und/oder kleinen Monitoren nicht mehr in einer Endlosschleife
- Bugfix: Farben von StudioLink Spuren werden auch unter Windows korrekt gesetzt
- Settings: für den Rendering-Buffer wird der Wert 4096 gesetzt, was insbesondere auf Apple Silicon Macs die Rendergeschwindigkeit deutlich anhebt
- Export: neues Modul zur Messung und Tuning der Lautheit des Podcasts in LUFS als Effekt auf dem Master-Kanal
  - Anzeige der integrated LUFS im Dashboard (anstatt des Datums) mit Einfärbung entsprechend des eingestellten Targets im Mastereffekt. Ein Klick auf den Eintrag zeigt das LUFS-Meter an bzw. fügt den Effekt auf dem Master hinzu, wenn noch keiner drauf ist (erst mal inaktiv)
  - Prepare all tracks for editing... kümmert sich nicht mehr um Dynamics- oder Limiter-Effekte auf dem Master Kanal, sondern nur noch um den neuen LUFS-Effekt.
- Export Assistant: wenn noch Edit-Marker im Projekt sind, wird dies mit einer gelben Warnlampe bei den Markern quittiert. Um das klarer zu machen, wird nun die Anzahl an Edit-Markern mit angegeben.
- Render Dialog: Presets überarbeitet. 
  - Auphonic Multichannel erhält das Namensschema `$project-$tracknumber-$track`, MP3 und M4A `$project`. 
  - Mono-Tracks werden immer als Mono gerendert. 
  - Option `SilentlyIncrementFilename` ist nun standardmäßig ausgeschaltet.

## 5 Beta 3 - 2021-02-01
- REAPER Version 6.21 wird unterstützt
- Anzeigefehler unter Windows behoben beim Löschen von Interfaces
- Anzeigen des Dashboards unter Windows optimiert
- Die Meter in JS-Effekten sowie dem Render-Fenster wurden einheitlich zum Rest auf Blau gesetzt
- Settings: mit der Option "Large marker manager" wird der marker manager im View recording groß an der rechten Fensterseite angezeigt.
- Schnitt: neuer Menüpunkt "Double-ender", der einen Workflow enthält wie man automatisiert die Remote-Spur eines Double-enders granular auf die lokale Spur mappen kann - auch wenn sie unregelmäßig auseinander laufen und Stretch-Marker nicht helfen.
- Der Master-Mixer zeigt nun auch bei hohen Auflösungen und hoher Größe keine überflüssigen FX-Slots an
- Open Project Folder öffnet unter MacOS nicht mehr auch das Oberverzeichnis
- Prepare all tracks for editing... legt nun keine doppelten Einträge mehr für Limiter und Dynamics an
- Richtige Version des Ultraschall-Plugins für M1 Macs
- Blätteranzeige im Tutorial optimiert
- Aktuelle Versionen von StudioLink und StudioLink OnAir

## 5 Beta 2 - 2021-01-21
- Unterstützt REAPER 6.20
- Erste Version, die auf Apple Silicon M1 Rechnern nativ läuft
- Neue Shortcuts: `opt`+`shift`+`n` normalisiert selektierte Items auf -23 LUFS. Mit `cmd` + `shift` + `n` wird jegliche Normalisierung aufgehoben.
- Theme: ausgewählte Reiter im Dock haben nun auch die gelbe Signalfarbe, Logo prägnanter überarbeitet für kleine Darstellungen
- Export Assistant: es wird nun korrekt geprüft, ob eine $projekttitel.mp3 im Projektverzeichnis liegt.
- Die automagische Spureinfärbung funktioniert nun auch unter Windows
- Einige Edgecases bei der Spureinfärbung wurden behoben (nach einer grauen Soundboardspur wird korrekt weitergefärbt etc.)
- Flackerfehler des Soundcheck unter Windows behoben
- Texte in den Ultraschall Settings optimiert
- Slider in den Ultraschall Settings zeigen nun sinnvolle Werte an
- Tutorial: Umstellung auf neues Design in den Screenshots, etliche Texte aktualisiert
- Dashboard: Anzeige optimiert, Ampel für Soundboard markanter
- Bugs in der Ansteuerung der Export-Settings (MP3, M4A, Auphonic) behoben
- Effektkette optimiert durch einen zusätzlichen -20 LUFS Dynamics 2 Limiter auf dem Master (noch nicht final)
- Verwendung von (Global) für einige Shortcuts zurückgebaut die Probleme im REAPER Marker Manager produzierten (Löschen von Einträgen etc.)
- Auf Nummer Sicher: das Verschieben von .rpback Files passiert nur, wenn keine Aufnahme läuft
- Diverse Optimierungen für das non-retina Theme (ausgewählte Tracks nicht mehr zu hell etc.)


## 5 Beta 1 - 2020-12-31

- Ultraschall 5 setzt nun REAPER Version 6.19 voraus (https://www.reaper.fm/download.php)
- Theme: aus dem Mixer wurden Mute- und Solo-Buttons entfernt. Diese sind redundant zu denen in den Spuren und machen dort mehr Sinn nahe der Hüllkurve.
- Theme: Buttons erhalten nun ein Flat-Design
- Theme: Gelbe Buttons sind nun den äußeren Kontrollflächen vorbehalten. Die FX-Buttons leuchten nun Blau.
- Theme: nur echt mit der gelben Ecke!
- Theme: Der Dark Mode von MacOS wird nun unterstützt.
- Die Ultracklock wurde umbenannt in Dashboard und zeigt nun im unteren Bereich immer den aktuellen Status der Soundchecks an (Passed, Ignored, Warning). Ein klick darauf startet das Soundcheck-Fenster. Eine Time Selection wird im Dashboard standardmäßig angezeigt, aber nur wenn es auch eine gibt. 
- In den Settings sind zwei neue Komfort-Funktionen aktiv: automatische Spureinfärbung und automatische Trackhöhe
- Die automatische Spureinfärbung funktioniert ähnlich wie der bekannte Sonic Rainboom, aber automagisch im Hintergrund. Normale Spuren erhalten Farben aus dem blauen Spektrum, Remote-Spuren (StudioLink) startet bei Orange. Das Soundboard wird Grau.
- Die automatische Trackhöhenanpassung passt die Höhe aller Spuren so an, dass immer alle Spuren sichtbar sind.
- Der Soundcheck zu doppelt belegten Inputs schlägt nur an, wenn der entsprechende Track auf auch recArm geschaltet ist
- Consolidate Backups läuft nun immer im Hintergrund und räumt auf
- Bereinigung der Buttons in der Export-Leiste: der oberste startet nun das Marker Dashboard (hat auch das Icon)
- Der Listen-Button startet den Export-Assistent
- Die Funktion "Speichere Marker in Textdatei" ist in das Marker Dashboard gewandert


## 5 Alpha 3 - 2020-11-16

- GUI Engine komplett durchoptimiert: Grafikfenster benötigen keine zusätzliche Performance mehr, Lüfter sollten nicht mehr hochdrehen (drauf achten)
- Daher bitte intensiv das Verhalten testen von:
  - Startscreen
  - Quick Tour
  - Marker Dashboard
  - Export Assistant
  - Soundcheck
- Marker Dashboard: jetzt mit Vorschaubildern bei Kapitelmarken. Funktioniert nur, wenn das Projekt schon gespeichert wurde
- Followmode: jegliche intelligente Logik ist testweise deaktiviert - der Followmode sollte nun sehr robust immer an bleiben
- Mit dem Shortcut `cmd`+`shift`+`h` kann nun eine Sprektralansicht der Wellenform umgeschaltet werden. Diese ist ebenso im Podcastmenü (Untermenü "View") sowie im Kontextmenü von Items zu finden. Diese Ansicht hilft dabei, störende Laute wie Poppen, Atmen oder Zischen farblich zu erkennen.
- Auch StudioLink Spuren haben jetzt die ganze Effektkette
- Prepare all tracks... setzt nun den neuen Limiter-Effekt (deaktiviert) auf dem Master für das Tuning auf -16 LUFS und fordert ferner zum Speichern auf, sollte dies noch nicht erfolgt sein.
- Theme: in der Retina-Version ist der Playrate-Slider jetzt sauber gezeichnet und die Schrift besser lesbar
- Kapitelbilder werden in das Projektverzeichnis kopiert, Umbenennen/Verschieben der Quellen hat also keine Auswirkungen mehr
- Neuer Menüpunkt "Help and Documentation" im Podcast-Menü mit vielen Einträgen
- Dort unter anderem: automatisch generierte, durchsortierte Liste sämtlicher (!) aktiver Shortcuts und Maus-Modifier
- Export Check prüft nun korrekt ob alle MP3 Metadaten ausgefüllt sind und wirft nicht mehr eine Warnung obwohl alles stimmt
- Das Safemode Recording kann nun über die Ultraschall Settings eingestellt werden.
- Kein erneutes Setzen der Routing Matrix vor dem Rendern - erhält so custom Routings
- Der neue State Manager wurde nicht geladen, jetzt erhält er den Status der Buttons richtig
- Das Soundcheck-Fenster springt nun nicht mehr in der Position wenn Einträge hinzukommen oder verschwinden
- Falsche Blocksize und unbekannte Soundinterfaces werden nun in der Titelzeile des entsprechenden Soundchecks angezeigt
- Verhalten der Echo-Warnung optimiert - action button zu Settings-Seite der Devices eingeführt, Texte gekürzt und optimiert, aktives Device wird in den Settings farbig hervorgehoben


## 5 Beta 1 - 2020-XX-XX

- Wellenformen: **Spektralansicht der Wellenformen**  
_Mit dem Shortcut `cmd`+`shift`+`h` kann nun eine Sprektralansicht der Wellenform umgeschaltet werden. Diese ist ebenso im Podcastmenü (Untermenü "View") sowie im Kontextmenü von Items zu finden. Diese Ansicht hilft dabei, störende Laute wie Poppen, Atmen oder Zischen farblich zu erkennen._


- REAPER: **Unterstützung der Version 6.15**  
_Ultraschall 5.0 ist für die Version 6.15 von REAPER optimiert. Alle anderen Versionen sind nicht lauffähig. Von einem manuellen Update von REAPER ist daher in Zukunft unbedingt abzusehen, die Ultraschall-Erweiterungen werden dann deaktiviert._

- Effekte: **Neue Effektsammlung für Spuren**  
_Bei neu angelegten Spuren werden nun standardmäßig diese Effekte in der richtigen Reihenfolge geladen:_  
  - DeNoise (der ReaFir Rauschfilter)
  - DeEsser (ein Kompressor zum Reduzieren von Zischlauten)
  - ReaEQ (Multiband EQ mit verschiedenen Presets, etwa auch "Telefon-Sound"
  - Ambience (Ein Raumsimulator mit verschiedenen Presets, etwa Studio oder Kirche)
  - Ultraschall Dynamics 2 (Anpassung der Lautheit eines Tracks und Expander)  

  _Die Effekte sind zunächst deaktiviert. Sie sollten - mit Ausnahme des Dynamics 2 - nur maßvoll angewandt werden und nur dann, wenn auch wirklich PRobleme zu beheben sind. Aus sehr guten Ausgangsmaterial führen Filter ansonsten eher zu einer Verschlechterung der Klangqualität._

- Mastering: **Neue Prozesskette für -16 LUFS Mastering**  
_Bisher wurde der Dynamics 2 Effekt so voreingestellt, das jede einzelne Spur auf - 16 LUFS Lautheit optimiert wurde. Dies konnte jedoch bei sich überlagernden Spuren - etwa bei gemeinsamen lauten Lachen - dazu führen, dass die Summe der Spuren verzerrt und zu laut wird. Daher wird nun ein neues Dynamics 2 Preset voreingestellt, welches die Einzelspuren lediglich auf -20 LUFS hin optimiert. Die fehlenden 4 LUFS Lautheit erreicht man dadurch, dass man den MGA JS Limiter Effekt mit dem Preset `Master -16 LUFS` auf dem Masterkanal aktiviert. Das Ergebnis ist ein auch in lauten Passagen besser klingender Podcast._

- Navigation: **Optimierung der Trackpad-/Mausradfunktionen**
_Trackpads und Mausrad kommen sich leider in den Belegungen in die Quere. Das Mausrad hat nun folgende Belegungen, sie so auch in nahezu allen anderen Schnittprogrammen zu finden sind:  
`Scroll` - Verikales Scrollen des Arbeitsbereichs  
`Scroll` + `Shift` - Horizontales Scrollen des Arbeitsbereichs  
`Scroll` + `Alt` - Horizontaler Zoom  
`Scroll` + `cmd/strg` - Vertikaler Zoom  
`Klick`+ `Drag` - Freies Verschieben des Arbeitsbereichs  
`Klick` - Setzt den Edit-Cursor ohne Auswahl von Spuren/items_

- Settings: **Automatisches Speichern**  
_Auf vielfachen Wunsch wird nun alle 10 Minuten eine Sicherheitskopie der Projektdatei (nicht: der Audiofiles, die ohnehin nie verändert werden) im Projektordner abgelegt. Der Name enthält den Zeitstempel so dass man sich im Notfall schnell orientieren kann._

- Setup: **Automatische Zuweisung von Inputs**  
_Ein neuer Soundcheck prüft, ob:  
a) mehrere Spuren denselben Input-Kanal eines Soundinterface nutzen und  
b) bei einem angeschlossenen Zoom Interface (H4, H5, H6) die ersten beiden Stereo-Aufsatz-Kanäle verwendet werden.  
Der Soundcheck schlägt an, sobald irgendein Kanal auf Recarm gesetzt wird. Es wird eine Autoassign-Funktion angeboten, die sämtlichen normalen, lokalen Spuren (nicht: Soundboard und StudioLink) aufsteigende Input-Kanäle zuweist. Im Falle der Zoom-Interfaces starten diese mit Kanal 3. Die neue Autoassign-Funktion kann unabhängig vom Soundcheck auch im Bereich Setup des Podcast-Menüs aufgerufen werden._

- Recording: **Preroll-Recording**  
_zuweilen möchte man eine Passage, die nicht perfekt war, neu aufnehmen bzw. "überschreiben". Hierfür bieten wir nun ein Preroll-Recording an: man platziert den Edit Cursor an die Stelle, ab der man neu aufnehmen möchte. Mit `cmd/strg`+`shift`+`r` wird nun um einige Sekunden zurückgesprungen und das bisherige abgespielt. Wird die zu verändernde Stelle erreicht, wird dort alles Folgende gelöscht und direkt ein neues Recording gestartet. Der Wert um wieviel Sekunden zurückgesprungen wird kann in den Ultraschall-Settings angepasst werden. Mit `alt`+`shift`+`r` kann man den Cursor an eine beliebige Stelle setzen, von der aus das Vorhören beginnen soll. Letzteres Verhalten kann auch über einen Soundcheck gestartet werden: das Preroll-Recording wird angeboten, wenn man innerhalb einer bestehenden Aufnahme auf Record drückt. Das Feature wird genauer hier beschrieben: XX_

- Editing: **Neue Schnitt-Funktionen**  
_Über die Actions-Liste (`alt`+`,`) stehen neue Schnittfunktionen zur Verfügung, die man sich bei Bedarf auf Shortcuts legen kann:_  
  - Cut all items within time-selection in selected tracks
  - Ripple cut in selected tracks, markers stay at their position
  - Ripple cut in selected tracks, moving markers

- Export: **Episodenbilder per Drag-and-Drop**  
_Episodenbilder können nun im Export-Assistent direkt per Drag-and-Drop eingefügt werden. Es gibt ferner vier Speicherslots, in denen man die Cover für unterschiedliche Podcasts hinterlegen kann - um diese dann mit einem Klick für den jeweilig aktuellen Podcast zu aktivieren._

- Export: **Erweiterter Export-Assistent**  
_Der Export-Assistent wurde um ein Ampel-System erweitert das noch fehlende oder unvollständige Metadaten anzeigt._

- Recording: **Es gibt nun togglemute, mute und unmute pro Track**  
_Die ersten 10 Tracks haben nun dedizierte Mute-Actions, die immer muten/unmuten, egal auf welchen Automationmode die Mutespur ist und egal, ob sie gerecarmed sind. Die entsprechenden Actions können über die Actions-Liste (`alt`+`,`) beispielsweise Midi-Noten zugewiesen werden._

- Interface: **Erweitertes Podcast-Menü**
_Das Podcast-Menü wurde um etliche neue Einträge erweitert, etwa solche, die sich auf selektierte Items oder Hilfe und Dokumentation beziehen._

- Editing: **Einfache Lautstärkeanpassungen bei Items**  
_Mit dem neuen Shortcut `v` aktiviert man für selektierte Items einen Volume-Envelope, der direkt im Item angezeigt wird. Erstellt man nun innerhalb des Items mit dem Mauszeiger eine Zeitauswahl, kann man danach den Envelope-Abschnitt in der Mitte greifen und leicht anpassen. Das Ergebnis ist eine sehr schnelle Möglichkeit komplexe Lautstärkeverläufe einstellen zu können, die auch garantiert stabil am Item verbleiben - vergleichbar zu Hindenburg. Das Feature wird hier genauer beschrieben: XX_

- Welcome Screen: **Direktverlinkungen**  
_Die auf dem Startscreen vorgestellten Features verlinken nun direkt auf die jeweilige Stelle im Kurz-Tutorial._

- Rendern: **Umstellen des Routing**  
_Vor jedem Export wir geprüft, ob das Routing auf `Schnitt` steht damit alle Spuren in den Export einfließen können._

- Recording: **+18dB Check**  
_Der häufiger zu Problemen führende +18dB Check von REAPER (führte zum Auto-muten von Kanälen) ist nun standardmäßig deaktiviert._

- Bugfix: **Setzen der Playrate**  
_Die Playrate wird erst bei einer realen Aufnahme automatisch auf 1x gesetzt, nicht wie bisher schon beim Scharfschalten ("arm") eines Tracks._

- Bugfix: **Prepare all tracks for editing**  
_Die Funktion `Prepare all tracks for editing` löscht nun auch auf dem Mac zuverlässig den StudioLink OnAir Effekt aus dem Master-Kanal, und nicht mehr nur den ersten sichtbaren Effekt._

- Bugfix: **Ducking**  
_Im Routing-Preset `Preshow` ist nun das automatische Ducking des Soundboards durch alle anderen Spuren deaktiviert._

- Stream Deck: **Support für das Elgato Stream Deck**  
_Ultraschall bietet nun umfassende Unterstützung für das Elgato Stream Deck zur Steuerung beliebiger Funktionen. Eine detailierte Dokumentation ist hier zu finden: XX_

- Recording: **Ripple Insert Recording**  
_Wenn man merkt, dass irgendwo in der bestehenden Aufnahme noch ein Satz fehlt, kann man diesen nun schnell hinzu fügen: den Edit-Cursor an die entsprechende Stelle setzen, die benötigten Spuren auf `arm` setzen und dann `cmd/strg`+`alt`+`i` drücken. Es wird sofort "Platz" in der Aufnahme gemacht für den neuen Take, so lange bis man die Aufnahme wieder stoppt. alle Lücken werden danach automatisch geschlossen. An die Start-Endpositionen werden Edit-Marker gesetzt damit man die Stelle für ein Finetuning besser wiederfindet._

- Editing: **Zoom auf Edit-Cursor**  
_Mit `cmd/strg`+`Pinch` auf dem Trackpad wird nicht an die Position des Mauszeigers gezoomt, sondern an die des Edit-Cursors._

- Marker: **Lautstärke der Kapitelglocke**  
_Die Lautstärke der Kapitelglocke wird nun nicht mehr linear, sondern logarithmisch eingestellt - dies erleichtert die EInstellung von niedrigen Lautstärken._

- Shortcuts: **Dynamic Split Items**  
_Die Funktion Dynamic Split Items ist nun wieder direkt über den Shortcut `cmd/strg`+`shift`+`d` zu erreichen._

- User-Interface: **Persistenz der Button-Zustände**  
_Die Buttons in den Bereichen Views, Routing, Mouse-Selection und Followmode zeigen nun immer korrekt den aktuellen Status auch - auch nach neu laden eines Projektes oder dem Wechsel zwischen verschiedenen parallel geöffneten Projekten._

- Marker: **Nächsten Marker auf "planned" setzen**  
_Im Podcast-Menü gibt es unter `Recording/Markers` den neuen Eintrag `Set next marker to planning stage`. Dieser setzt den nächsten normalen Kapitel-Marker rechts vom Cursor auf den Status "planned"._

- Magic Routing: **Automagisches Umschalten**  
_Ist Magic Routing aktiviert, so springen die Routings-Presets nun automatisch um: Wird eine Aufnahme gestartet, wird das Preset `Recording` ausgewählt. Wird eine bereits erfolgt Aufnahme abgehört (Play), so wird das Preset `Schnitt` ausgewählt. Wurde das Preset `Preshow` ausgewählt, bleibt dieses erhalten bis man manuell auf `Recording` umschaltet._

- Design: **Ultra Gray**  
_Die Ultraschall-Fenster Settings, Soundcheck, Marker-Dashboard und Export-Assistent folgen nun einer einheitlichen Bedienungs- und Formensprache. Noch grauer als Space Gray: ULTRA GRAY! (danke an @twittlik). Gleichzeitig wurde der Ressourcenverbrauch aller Fenster auf 10% des bisherigen Wertes reduziert - die Lüfter bleiben nun aus._

- Settings: **neues Layout**  
_Die Ultraschall-Settings werden nun in drei Tabs organisiert: `General`, `Soundcheck` und `Interfaces`_

- Soundcheck: **Runderneuerung**  
_Der Ultraschall-Soundchek wurde im Vergleich zur 4er Version an viele Stellen optimiert: Es werden nur noch die akuten oder pausierten Problembereiche angezeigt, nicht mehr die unproblematischen; eine Erläuterung des jeweiligen Problems ist nun immer sichtbar; der `Ignore` Button wurde von den Buttons zur Problemlösung getrennt; die Fensterposition wird gespeichert; über die Ultraschall-Settings kann der Modus "Graceful Soundcheck" aktiviert werden: schließt man das Soundcheck-Fenster trotz offener Probleme, werden diese auf den Status `Ignored` gesetzt; wenn das letzte offene Problem auf `Ignored` gesetzt wurde, schließt sich das Soundcheck-Fenster nach drei Sekunden von selbst; die Logik hinter einigen Soundchecks wurde optimiert (hier im Detail dokumentiert: XX)_

- Marker Dashboard: **Erweiterte Funktionen**  
_Das Marker Dashboard (`alt`+`shift`+`m`) kann nun in der Höhe verändert werden, so dass mehr Marker sichtbar sind. Ferner wurde eine Blätterlogik eingefügt, so dass beliebig viele Marker bearbeitet werden können. Ein selektierter Marker kann nun auch im Dashboard gelöscht werden. Kapitelbilder werden mit einer Vorschau angezeigt, ein Klick startet die Vollansicht. Ein Hilfebutton erläutert eventuell auftretende Probleme._

- Aufnahme: **SafeMode wieder eingeschaltet**  
_In der 4.0 ist die Sicherheitsabfrage beim Stoppen einer Aufnahme aus Versehen ausgeschaltet worden. Diese ist nun wieder aktiv und warnt, bevor eine Aufnahme beendet wird._

- Button: **Projektordner öffnen erlaubt nun Projektordner mit Umlaut im Namen**  
_Bei Projektordnern, die Umlaut im Pfad oder eigenen Namen hatten, konnte es sein, dass diese mit dem "Open project folder"-Button nicht geöffnet wurden._

- Ultraclock: **Die Gesamtprojektzeit während Aufnahme wird korrekt angezeigt**  
_Während einer Aufnahme hat sich die "Project Duration" nicht an die neue Projektlänge angepasst sondern konnte unter Umständen nur die Startposition der neuen Aufnahme als Projektende anzeigen. Dies ist nun angepasst._

- Shortcuts: **Alle Tastaturshortcuts sind nun auf global gesetzt**  
_Je nach Tastaturfokus konnte es sein, dass Tastaturshortcuts nicht reagiert haben oder anders reagiert haben, als man es gewohnt war. Jetzt sind die Shortcuts so eingestellt, dass die auch dann funktionieren, wenn man z.B. etwas im Soundboard angeklickt hat. Dies sollte typische Probleme lösen, wie das nicht reagieren von Shortcuts fürs Marker setzen._

- Render: **"Render project to MP3..." wurde wieder umbenannt in "Render project..."**  
_Die Benamung führte des Öfteren zu Verwirrung, weil manche Nutzende nicht als MP3 rendern wollten und so den Eindruck hatten, dass nur noch MP3 rendern von uns unterstützt wurde. Daher haben wir das wieder geändert._

- Render: **Mitgelieferte Ultraschall-Render-Presets nun im Menü auswählbar**  
_Man kann nun im File-Menu ein Untermenü aufrufen, in welchen man den Render to File-Dialog gleich mit richtigem Render-Preset öffnen kann. Unterstützt werden unsere Standard-Render-Presets wie Auphonic Multichannel, m4a und MP3._

- User-Interface: **Dialoge mit Shortcuts schließen**  
_Alle Ultraschall-Dialoge wie Color-Picker oder Marker-Dashboard sind nun mit `Cmd`+`w` / `Alt`+`F4` schließbar. Alternativ kann auch die `esc` Taste verwendet werden._

- Bugfix: **In leeren Projekten führte Alt+links zu Fehlermeldungen**

- Shortcuts: **Aktuelles Projekttab schließen ist auf dem Mac nun mit Cmd+W möglich**

- Installation: **Windows-Installer: Theme auf Desktop installieren**  
_Statt eines Links auf das Ultraschall Theme wird jetzt während der Installation das Theme selber auf den Desktop kopiert._

- Plugin: **Fehlende Konvertierung des Projektverzeichnisses von UTF-8 nach Windows-1252 beim exportieren von Kapitelmarken**  
_Der Name des Projektverzeichnisses auf Windows wird jetzt richtig konvertiert._

## 4.0 GM - 2020-03-06

- Soundboard: **Kontrolle per Nummernblock und Playlist-Feature**  
_Das Soundboard ist nun per Nummernblock auf der Tastatur steuerbar(auch mit externem Nummernblock):_   
_`1` bis `9` - toggelt Play/Pause der entsprechenden Soundboard-Slots_  
_`,` stoppt alle derzeitig spielenden Sounds (eine Art Not-Aus)_  
_`+` erhöht die Lautstärke des Soundboards_  
_`-` verringert die Lautstärke des Soundboards_  
_`0` fährt die Lautstärke des Soundboards auf einen niedrigen Wert bzw. wieder auf den Ursprungswert (manuelles Ducking)_  
  
- Soundboard: **Playlist-Feature**   
_Es gibt nun auch ein einfaches Playlist-Feature. Es erlaubt die einzelnen Sounds durchzugehen und abzuspielen. Man kann sich so mehrere O-Töne ins Soundboard in der richtigen Reihenfolge packen und diese dann der Reihe nach abspielen._  
_`*` spielt den nächsten Sound im Soundboard ab(zuerst 1, dann 2, dann 3, etc)_  
_`/` spielt den vorherigen Sound im Soundboard ab_  
_`Enter` pausiert/spielt den aktuellen Soundboard-Slot(nochmal) ab_  
_`alt`+`Enter` stoppt derzeitigen Soundboard-Slot_   
_`cmd/strg`+`Enter` zeigt den aktuellen Soundboard-Slot an, der mit Enter abgespielt würde_ 

    _Achtung: nicht alle Shortcuts funktionieren auf allen Tastaturen, insbesondere unter Windows. Die entsprechenden Aktionen können jedoch leicht manuell auf passende Tasten gemappt werden._
  
- Soundboard: **Anzeige des Soundboards**  
_Mit der `TAB`-Taste wird das Soundboard angezeigt. Ist noch keine Soundboard-Spur im Projekt geladen, bekommt man die Möglichkeit direkt eine einzufügen._

- StudioLink: **Version v20.03.3-stable**  
_Ultraschall liefert nun die aktuellste StudioLink Version mit. Ebenso für das OnAir Live-Streamingmodul._

- Navigation: **Beschleunigung der Cursorbewegung mit Pfeiltasten**  
_Wenn man mit den Pfeiltasten `links`/`rechts` den Edit-Cursor bewegt und die Taste gedrückt hält, so beschleunigt sich die Bewegung des Cursors mit der Zeit. Somit ist das Navigieren durch größere Teile des Projekts mit Hilfe der Pfeiltasten einfacher und effizienter._

- Zeitselektion: **Beschleunigung der Zeitselektion mit Shift+Pfeiltasten**  
_Wenn man mit `Shift`+`links`/`rechts` eine Zeitselektion erstellt und diese Tastenkombination gedrückt hält, so beschleunigt das Größer-werden der Zeitselektion. So kann man größere Zeitselektionen schneller per Tastatur auswählen._

- SoundCheck: **Mic-Check optimiert**  
_Soundboard- und StudioLink-Spuren lösen nun keinen Mic-Check mehr aus._

- Theme: **Entfernen von Tracks**  
_mit der `delete`-Taste können wieder selektierte Tracks gelöscht werden. Eine Sicherheitsabfrage verhindert Fehlbedienungen._ 

## 4.0 RC1 - 2020-03-02

- Editing: **Chapter Images**
  _Chapter Images, die man in die Timeline zieht, haben jetzt eine Länge von 15 Sekunden und lassen sich damit besser greifen (vorher: 1 Sekunde)._

- Editing: **Ripple Cut**  
_`cmd/strg`+`x` macht nur noch einen Ripple-Cut auf Zeitselektionen. Item Selektionen werden ignoriert._  
_`cmd/strg`+`delete` macht nun einen Ripple-Cut auf eines oder mehrere Items. das ganze unter Berücksichtigung von Envelopes, Undo etc._  
_`alt`+`delete` löscht selektierte Items, ohne dass nachfolgende Items verschoben werden, selbst wenn Ripple global aktiv ist._  
_`alt`+`x` löscht entsprechend selektierte Items aus einer Zeitauswahl, wobei Ripple global ignoriert wird. Ist kein Item selektiert, werden alle in der Auswahl gelöscht._

- Editing: **Remove Silence**  
_Im Kontextmenü von Items, im Podcast-Menü sowie über den Shortcut Shift+d findet sich eine neue Funktion: Remove Silence. Zuerst werden selektierte Items auf -23LUFS normalisiert und danach entlang sehr stiller Passagen zerschnitten. Die Stillen Passagen werden entfernt, jedoch nicht zusammengeschoben. Die übrig bleibenden Blöcke werden mit 500ms sanft ein- und ausgeblendet._

- Export: **Export Assistent**  
_Die Positionierung der Texte ist nun robust gegenüber unterschiedlichen Schriften. Das Episodenbild des Podcats wird alle 2 Sekunden abgefragt, so dass man das Fenster nicht mehr schließen muss um zu sehen, ob es richtig erkannt wurde._

- Shortcuts: **Tab schließen**
  _`cmd/strg`+`w` schießt den aktuellen Projekte-Tab._

- Theme: **Transport Icons**
  _Die Icons im Transportfeld wurden neu gezeichnet und retinarisiert._

- Theme: **Entfernen von Tracks**
  _Um Fehlbedienung zu minimieren, kann man Tracks nur noch über das Kontextmenü löschen._ 

- Bugfix: **MagicRouting**
  _Im Routing-Preset Preshow wird nun ein in der Lautstärke reduziertes Soundboard auch ebenso an eventuelle StudioLink Partner geschickt_

- Soundcheck: **Verbesserung Overdub Check**
  _Der Check, ob eine neue Aufnahme nur am Ende einer bestehenden beginnen kann, ist  nun auf Spuren eingeschränkt die auch wirklich armed sind._

- Soundcheck: **Easteregg**
  _Easteregg in den Soundcheck eingebaut._

## 4.0 Beta 4 - 2020-02-24 
- Startscreen: **Neuer Startscreen und Quick Tutorial**
  _Beim Start wird ein neuer Screen angezeigt, der die Neuerungen der 4.0 Release präsentiert. Hier lässt sich auch ein Quick Tutorial starten, dass verschiedene Aspekte von Ultraschall kompakt erklärt._

- Export: **Rich Chapters mit Bildern und URLs**
  _Der `Edit Chapters` Bereich des Export-Assistenten - auch zu erreichen über `alt`+`shift`+`m` wurde erheblich erweitert: man kann nun dort direkt Kapitelmarken editieren sowie Kapitelbilder und URLs verwalten. Um einem Kapitel ein Bild zuzuordnen, erstellt man eine leere Spur, in die man per Drag and Drop einfach beliebige Bilder positionieren kann._

- Theme: **Neues Iconset**
  _Sämtliche Icons der Buttonleisten wurden als Vektoren neu gezeichnet und liegen nun auch in Retina-Auflösung vor (dank an @twittlik)._

- Editing: **Abhören während man Items löscht**
  _Wenn man das Projekt abspielt, Ripple-All eingeschaltet hat und man Items mit Delete löscht, so springt die Abspielposition passend zurück, um nahtlos das Projekt weiter abhören zu können._

- Editing: **Löschen von Tracks**
  _Die Entf/Del/Backspace-Tasten löschen nun nicht mehr Tracks. Somit ist es ausgeschlossen, dass man aus Versehen Tracks entfernt, wenn man Items entfernen will. Das Löschen von Tracks geht weiterhin über Rechtsklick auf Track und "Remove Tracks"._

- Export: **Metadaten-Dialog**
  _Im Eingabedialog für die MP3-Metadaten sind nun auch Kommas erlaubt, so dass man Kommas nun auch z.B. im Titel eines MP3 haben kann._

- Ultraclock: **Immer sichtbar**
  _Die stark erweiterte Ultracklock ist nun in allen Views voreingestellt._

- Mastering: **Shortcut für Normalisierung**
  _Der Shortcut auf einem Item `shift`+`alt`+`Klick` startet nun eine Analyse der Lautheit des Items und normalisiert dann auf gemittelte -23 LUFS._

- Soundboard: **Neues Layout**
  _Das wichtige Ordner-Icon zum laden von Sounds ist ganz nach links gewandert, damit man es auch auf sehr kleinen Monitoren immer direkt erreichen kann._

- Bugfix: **Colorpicker**
  _Der Colorpicker funktioniert nun auch im Retina-Modus vernünftig._

- Bugfix: **Markerfarbe**
  _Unter manchen Bedingungen wurde Markern nicht die in Reaper eingestellte Standardfarbe gegeben._

- Marker: **Marker mit Zeitstempel**
  _Mit dem Shortcut `alt`+`cmd`+`m` setzt man eine Kapitelmarke, die als Namen den aktuellen Zeitstempel enthält im Format YYYY-MM-DD; HH:MM:SS_

- Bugfix: **Doppelklick bei der Aufnahme**
  _Ein Doppelklick bei der Aufnahme auf ein Item oder den Arrangeview führt nicht mehr zu einem Stop der laufenden Aufnahme._


## 4.0 Beta 3 - 2020-01-18

- Bugfix: **Setzen von Kapitelmarken**
  _Das Setzen/Verschieben von Kapitelmarken in die Zukunft führt nun nicht mehr zum Löschen von Aufzeichnungen._

- Theme: **Retina Unterstützung**
  _Alle relevanten Teile der Nutzeroberfläche werden nun auch in Retina-Auflösung angezeigt. Man sieht direkt, ob der Retina-modus aktiviert wurde: das Ultraschall-Logo oben links hat dann ein kleines R in der Mitte._

- Soundboard: **Midi Aktionen**
  _Alle relevanten Funktionen des Soundboards können nun direkt als Aktionen aufgerufen und auf eigene Midi-interfaces gemappt werden. Darüberhinaus gibt es eine einfache Playlist-Funktion, die es möglich macht per Knopfdruck die einzelnen Sounds im Soundboard nacheinander abzuspielen. Dadurch muss man nicht mehr im Soundboard klicken um den nächsten Sound zu starten._

- Schnitt: **Springen zu Kanten**
  _Mit `alt`+`links/rechts` springt man zu den Kanten der items. Wenn Spuren selektiert sind, werden nur die Items dieser Spur(en) angesprungen. Sind Items selektiert, kann man mit `shift`+`alt`+`links/rechts` den Start oder das Ende der Selektion anspringen.

- Bugfix: **Export**
  _Wenn der Render-Dialog aufgerufen wird, werden vorher wieder alle Spuren selektiert für einen möglichen Multitrack Export Richtung Auphonic._

- Bugfix: **Soundboard Ducking und StudioLink**
  _StudioLink Spuren können nun auch das Ducking des Soundboards aktivieren._

- Ultraclock: **Settings**
  _Über das Zahnrad können viele zusätzliche Informationen zur Uhr hinzugefügt werden._

- Vorlagen: **Effektwege**
  _In den Vorlagen von Tracks und Projekten (normale Spuren, StudioLink) werden jetzt immer EQ und Ultraschall Dynamics 2 mit eingerichtet - müssen aber händisch aktiviert werden._


## 4.0 Beta 2 - 2019-12-29

- Editing: **Belegung der Maus**
  _Mit gedrückter Mausrad-Taste kann man die Inhalte des Editierfensters frei verschieben. Das Mausrad scrollt zur Mauszeiger-Position hinein und heraus. Mit `shift` und dem Mausrad scrollt die Timeline horizontal, mit `alt` und Mausrad vertikal._

- Editing: **Schneller Schnitt**
  _Mit `alt`+`Klick` wird das unter dem Mauszeiger befindliche Item geteilt und die rechte Hälfte ausgewählt. Mit `alt`+`cmd`+`Klick` wird das unter dem Mauszeiger befindliche Item geteilt und die linke Hälfte gelöscht. Diese beiden Shortcuts sind ausgesprochen mächtig für einen schnellen Schnitt gebauter Beiträge._ 

- Editing: **Normalisierung**
  _Im Kontextmenü für Items gibt es zwei neue Einträge: mit `Toggle normalize items` werden die ausgewählten items normalisiert. Noch schneller geht es mit `shift`+`alt`+`Klick`. Ein bereits normalisiertes item wird wieder auf seine Urspungslautstärke zurückgestellt. Der zweite Eintrag `Normalize loudness to .. -23 LUFS` analysiert die Lautheit des Items und normalisiert dann auf das -23 LUFS Ziel._

- Editing: **Fileinfo**
  _Im Kontextmenü für Items gibt es einen neuen Eintrag `Open item path in explorer/finder' der die Quelldatei des Items im Dateisystem anzeigt._

## 4.0 Beta 1 - 2019-12-28

### Changelog
- REAPER: **Unterstützung der Version 6.x**
  _Ultraschall 4.0 ist für die Version 6.x von REAPER optimiert. Alle anderen Versionen sind nicht lauffähig._ **Von einem manuellen Update von REAPER ist daher in Zukunft unbedingt abzusehen**, _die Ultraschall-Erweiterungen werden dann deaktiviert._

- GUI: **Retina/HiDPI-Support**
  _Benutzendenoberfläche ist nun auf Retina(Mac)/HiDPI(Windows) aufgelöst. Für schärfer aussehende Podcasts, als es die Realität erlaubt._

- Editing: **Doppelklick für Play**
  _Ein Doppelklick in der Zeitleiste oder dem Editierfenster spielt wie bisher ab der angeklickten Position ab. Zusätzlich kann nun auch mit einem Doppelklick auf Leerstellen zwischen Items das Abspielen gestartet werden._

	[Video: Double-Click to Play](http://ultraschall.fm/wp-content/uploads/2018/01/Double_Click_to_Play.gif)

- Editing: **RippleCut kopiert Items ins Clipboard**
  _Items, die mit Cmd+X/Ctrl+X per RippleCut herausgeschnitten werden, werden ins Clipboard kopiert. Somit kann man diese wieder neu einfügen._

- Editing: **CMD/CTRL+Drag Item verschiebt das Item und aktiviert gleichzeitig den Ripple All Modus**
 _Wird eine Item mit gedrückter CMD/CTRL Taste bewegt, dann wird der Ripple All Modus aktiviert._

- Editing: **Editcursor springt nach RippleCut an Schnittstelle**
 _Wenn man Ripplecut anwendet, springt der Editcursor nun an die Stelle des Schnitts. So kann man dort schnell weiterarbeiten._

- Editing: **Bei RippleCut während Play, springt Playcursor zurück**
 _Wenn das Projekt abspielt und man per RippleCut editiert, so springt der Playcursor nun zurück. So kann man einfach weiter abhören, ohne erst zurückspringen zu müssen._

- Editing: **Umbenennen von Takes via Alt+N**
  _Takes können nun umbenannt werden per Shortcut. Das hilft auch dabei in der ProjectBay im Storyboard-View einen besseren Überblick zu bekommen, da Takes nicht mehr kryptisch _01_audio_002_ heißen, sondern z.B. _MeinBesterTake_

- Editing: **Kapitelglocke**
  _Aktiviert man die Kapitelglocke in den Ultraschall Settings ertönt ein Glockenklang, wenn der Playcursor an einer Kapitelmarke vorbeikommt. So kann man die Augen vom Bildschirm wenden (z.B. wenn man Shownotes schreibt) und bekommt trotzdem mit, wenn ein Kapitelwechsel ist._

- Editing: **MediaItem Enden snappen jetzt in unseren Projekttemplates**
  _wenn man unsere Projekttemplates benutzt, kann man Items nicht nur an den Anfang "snappen" lassen, wenn man sie aneinander schiebt, sondern auch ans Ende. Wenn das für Euch hilfreich ist, gebt uns Bescheid und wir bauen es generell für alle Projekte ein._

- Navigation: **JKL-Shuttle**
 _Die drei Tasten **J**,**K** und **L** funktionieren wie ein Shuttle-Rad. Man kann damit mit drei Fingern auf der Tastatur sehr schnell in der Timeline navigieren. Die Geschwindigkeitsstufen sind: 1, 2, 3, 5, 8, 20, 40 und 100 fach.  
 **L** spielt vorwärts. Die Wiedergabegeschwindigkeit lässt sich durch mehrfaches drücken erhöhen.  
 **K** beendet den Shuttlemodus und stoppt die Wiedergabe.  
 **J** verhält sich wie die L-Taste, aber rückwärts._

- Navigation: **Zoom-Tasten +/- funktionieren auch kombiniert mit CMD**
 _Wenn der Keyboardfokus den Zoom per +/- nicht nutzbar macht, kann man sie nun kombinieren mit CMD/Ctrl_

- Navigation: **Zoom auf aktuelle Region**
 _Man kann jetzt auf die aktuelle Region zoomen mit Alt+ä_

- Navigation: **Manueller Follow Mode**
 _In der vorherigen Version gab es einen Automatismus, der den Follow Mode in bestimmten, sinnvollen Situationen ausgeschaltet hat. Dieser Automatismus funktionierte für Einige nicht und kann nun ausgeschaltet werden.
Der Followmode bleibt dann solange eingeschaltet, bis man ihn dediziert ausschaltet._

- Settings: **eigene Ultraschall Settings**
_Es gibt jetzt eine zentrale Stelle für Ultraschall-Settings beheimatet im Podcastmenü. Dort können diverse Ultraschall spezifische Einstellungen gemacht werden._

- Export: **Plausibilitätscheck vor dem rendern**
 _Vor dem Export wird geprüft, ob Track stumm geschaltet sind und eine Warnung ausgegeben._

- Soundcheck: **Warnhinweise für diverse Probleme**
_Um diverse Probleme zu vermeiden, gibt es jetzt den Ultraschall-Soundcheck. Ist fälschlicherweise das interne Notebookmikrofon ausgewählt, wurde das Projekt noch nicht gespeichert? Diese und andere Dinge werden überprüft und die benutzende Person muss einschreiten, um die Probleme zu beseitigen._

- UltraClock: **Neue Anzeigen** 
  _enthält nun neue einschaltbare Anzeigen wie: Zeitselektion, Länge des Projekts, letzter/nächster Marker und die Möglichkeit sich die Länge des restlichen Projekts anzuzeigen(aktuelle Position bis Ende des Projekts)_
https://github.com/Ultraschall/ultraschall-portable/issues/125

- **Galaktisch: Moonlander**
  _Wenn Du Dich langweilst während des Schneidens, lande doch das ein oder andere Mal auf dem Mond. Je erfolgreicher, desto höher die Punktzahl. Mit Musik und Highscore._

- Update: Ultraschall enthält jetzt die Version 2.10.0 des SWS Plug-ins.
  [https://github.com/Ultraschall/ultraschall-portable/issues/112](https://github.com/Ultraschall/ultraschall-portable/issues/112)

- Update: **Ultraschall State-Inspector**
  _Das Developertool Ultraschall StateInspector erhielt einige Bugfixes und Layoutkorrekturen_ https://github.com/Ultraschall/ultraschall-portable/issues/91

- Backend: **Ultraschall-API** 
  _Ultraschall verfügt nun über ein eigenes programmierbares API mit 1000+ Endpunkten, auf welchem zukünftig viele Features basieren werden. Informationen, wie man mit dem API eigenes programmieren kann: ultraschall.fm/api_

- Cleanup: **Kontextmenüs aufgeräumt**
 _und Einträge entfernt, die für Podcastanwendungsfälle unnötig waren_

- Fix: Die Zeit, nach der ein erneuter Update-Check ausgeführt werden soll, wird falsch berechnet. (Danke, [@343max](https://twitter.com/343max))
  [https://github.com/Ultraschall/ultraschall-portable/issues/26](https://github.com/Ultraschall/ultraschall-portable/issues/26)

- Fix: Absturz beim Import von Kapitelmarken, wenn die ausgewählte Datei fehlerhafte Zeiteinträge enthält. (Danke, [@moritzklenk](https://twitter.com/moritzklenk))
  [https://github.com/Ultraschall/ultraschall-portable/issues/111](https://github.com/Ultraschall/ultraschall-portable/issues/111)

- Fix: Beim Export von Chaptermarks werden auch Regions exportiert.
  [https://github.com/Ultraschall/ultraschall-portable/issues/46](https://github.com/Ultraschall/ultraschall-portable/issues/46)

- Fix: Der Export von Kapitelmarken schlägt fehl, wenn eine Kapitelmarke eine oder mehrere Nicht-ANSI-Zeichen enthält. (Danke, Marcus von [@diezugfunker](https://twitter.com/diezugfunker))
  [https://github.com/Ultraschall/ultraschall-portable/issues/110](https://github.com/Ultraschall/ultraschall-portable/issues/110)

- Fix: Der Export von Kapitelmarken schlägt fehl, wenn die Länge eines Kapitelmarkentitels 62 Zeichen überschreitet.
  [https://github.com/Ultraschall/ultraschall-portable/issues/109](https://github.com/Ultraschall/ultraschall-portable/issues/109)

- Fix: Der Zoomlimiter schlug bei zu kurzen/neuen Projekten zu heftig zu, so dass man sich keinen Überblick verschaffen konnte. [https://github.com/Ultraschall/ultraschall-portable/issues/1](https://github.com/Ultraschall/ultraschall-portable/issues/1)

- Fix: Wenn mehere Items ausgewählt waren und man auf eines geklickt hat, wurde es nicht mehr exklusiv ausgewählt. [https://github.com/Ultraschall/ultraschall-portable/issues/20](https://github.com/Ultraschall/ultraschall-portable/issues/20)

- Fix: Der Followmode schaltete sich manchmal aus, wenn man etwas in die Mutespur setzte und mit der Maus über die Mute-Spur fuhr. [https://github.com/Ultraschall/ultraschall-portable/pull/93](https://github.com/Ultraschall/ultraschall-portable/pull/93)

- Fix: Wenn man Enter oder Space gedrückt hielt, sprangen Reaper-Dialoge auf, die nicht für Endnutzende notwendig waren.
 [https://github.com/Ultraschall/ultraschall-portable/issues/69](https://github.com/Ultraschall/ultraschall-portable/issues/69) - Danke an [@timpritlove](https://twitter.com/timpritlove)

- Fix: Wenn man Umlaute im Userpace-Namen hatte (Björn), konnte funktionierten einige Ultraschall-Features nicht mehr.
 [https://github.com/Ultraschall/ultraschall-portable/issues/71](https://github.com/Ultraschall/ultraschall-portable/issues/71) Danke an [@HobbyQA](https://twitter.com/HobbyQS) und [@fairsein](https://twitter.com/fair_sein)

- Fix: Wenn es Punkte in der Mute-Spur gab und man RippleCut angewendet hat, konnte es sein, dass zuviel stummgeschaltet wurde. [https://github.com/Ultraschall/ultraschall-portable/issues/58](https://github.com/Ultraschall/ultraschall-portable/issues/58)
 
- Fix: Unter Umständen wurden Marker an falsche Stellen gesetzt, nicht an die Playposition. [https://github.com/Ultraschall/ultraschall-portable/issues/64](https://github.com/Ultraschall/ultraschall-portable/issues/64)

### Known Issues

- Bug: MP4-Dateien, die exportierte Ultraschall-Daten enthalten, werden in der iTunes-Vorschau nicht wiedergegeben. (Danke [@schanzpaulifunk](https://twitter.com/schanzpaulifunk))
  [https://github.com/Ultraschall/ultraschall-portable/issues/114](https://github.com/Ultraschall/ultraschall-portable/issues/114)
