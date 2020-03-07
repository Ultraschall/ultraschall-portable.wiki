## 4.0 - 2020-03-09

### Soundboard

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

- Soundboard: **Neues Layout**  
_Das wichtige Ordner-Icon zum laden von Sounds ist ganz nach links gewandert, damit man es auch auf sehr kleinen Monitoren immer direkt erreichen kann._

- Soundboard: **Midi Aktionen**  
_Alle relevanten Funktionen des Soundboards können nun direkt als Aktionen aufgerufen und auf eigene Midi-Interfaces gemappt werden._

### StudioLink

- StudioLink: **Version v20.03.3-stable**  
_Ultraschall liefert nun die aktuellste StudioLink Version mit. Ebenso für das OnAir Live-Streamingmodul._

### Editing

- Editing: **Ripple Cut an/aus mit Modifier**  
_`cmd/strg`+`x` macht nur noch einen Ripple-Cut auf Zeitselektionen. Item Selektionen werden ignoriert._  
_`cmd/strg`+`delete` macht nun einen Ripple-Cut auf eines oder mehrere Items. das ganze unter Berücksichtigung von Envelopes, Undo etc._  
_`alt`+`delete` löscht selektierte Items, ohne dass nachfolgende Items verschoben werden, selbst wenn Ripple global aktiv ist._  
_`alt`+`x` löscht entsprechend selektierte Items aus einer Zeitauswahl, wobei Ripple global ignoriert wird. Ist kein Item selektiert, werden alle in der Auswahl gelöscht._

- Editing: **Remove Silence**  
_Im Kontextmenü von Items, im Podcast-Menü sowie über den Shortcut `shift`+`d` findet sich eine neue Funktion: Remove Silence. Zuerst werden selektierte Items auf -23LUFS normalisiert und danach entlang sehr stiller Passagen zerschnitten. Die stillen Passagen werden entfernt, jedoch nicht zusammengeschoben. Die übrig bleibenden Blöcke werden mit 500ms Dauer sanft ein- und ausgeblendet._

- Navigation: **Beschleunigung der Cursorbewegung mit Pfeiltasten**  
_Wenn man mit den Pfeiltasten `links`/`rechts` den Edit-Cursor bewegt und die Taste gedrückt hält, so beschleunigt sich die Bewegung des Cursors mit der Zeit. Somit ist das Navigieren durch größere Teile des Projekts mit Hilfe der Pfeiltasten einfacher und effizienter._

- Navigation: **Springen zu Kanten**  
_Mit `alt`+`links`/`rechts` springt man zu den Kanten der Items. Wenn Spuren selektiert sind, werden nur die Items dieser Spur(en) angesprungen._

- Zeitselektion: **Beschleunigung der Zeitselektion mit Shift+Pfeiltasten**  
_Wenn man mit `shift`+`links`/`rechts` eine Zeitselektion erstellt und diese Tastenkombination gedrückt hält, so beschleunigt das Größer-werden der Zeitselektion. So kann man größere Zeitselektionen schneller per Tastatur auswählen._

- Mastering: **Shortcut für Normalisierung**  
_Der Shortcut auf einem Item `shift`+`alt`+`Klick` startet nun eine Analyse der Lautheit des Items und normalisiert dann auf gemittelte -23 LUFS. Bei langen Spuren kann dies eine Weile dauern. Diese Normalisierung ist eine gute Grundlage für den `Dynamics 2`-Effekt sowie Bestandteil der neuen `Remove Silence` Funktion._

- Shortcuts: **Tab schließen**  
_`cmd/strg`+`w` schießt den aktuellen Projekte-Tab._

- Editing: **Abhören während man Items löscht**  
_Wenn man das Projekt abspielt, `Ripple-All` eingeschaltet hat und man Items löscht, so springt die Abspielposition passend zurück, um nahtlos das Projekt weiter abhören zu können._

### SoundCheck

### Recording

- Marker: **Marker mit Zeitstempel**  
_Mit dem Shortcut `alt`+`cmd`+`m` setzt man eine Kapitelmarke, die als Namen den aktuellen Zeitstempel enthält im Format YYYY-MM-DD; HH:MM:SS_

### MagicRouting

### Theme

- Theme: **Retina Unterstützung**  
_Alle relevanten Teile der Nutzeroberfläche werden unter MacOS nun auch in Retina-Auflösung angezeigt. Unter Windows ist dies bei einer HiDPI-Einstellung prinzipiell auch der Fall, jedoch sind hier noch nicht alle Abhängigkeiten zu REAPER erforscht._

- Startscreen: **Neuer Startscreen und Quick-Tutorial**  
_Beim Start wird ein neuer Screen angezeigt, der die Neuerungen der 4.0 Release präsentiert. Hier lässt sich auch ein Quick-Tutorial starten, dass verschiedene Aspekte von Ultraschall kompakt erklärt._

- Theme: **Neues Iconset**  
_Sämtliche Icons der Buttonleisten wurden als Vektoren neu gezeichnet und liegen nun auch in Retina-Auflösung vor._

- Ultraclock: **Immer sichtbar**  
_Die stark erweiterte Ultracklock ist nun in allen Views voreingestellt._


### Export

- Export: **Rich Chapters mit Bildern und URLs**  
_Das neue `Ultraschall Marker Dashboard` des Export-Assistenten - auch zu erreichen über `alt`+`shift`+`m` - erweitert Kapitelmarken: man kann nun dort direkt Kapitelmarken editieren sowie Kapitelbilder und -URLs verwalten. Um einem Kapitel ein Bild zuzuordnen, erstellt man in der Timeline eine leere Spur, in die man per Drag and Drop einfach beliebige Bilder positionieren kann. Jedes Bild muss dabei an derselben Position liegen wie eine klassische Kapitelmarke. Jeder Kapitelmarke kann ferner eine URL zugewiesen werden, die mit `http://` oder `https://` beginnen muss. Eine Ampel informiert über mögliche Probleme beim Export der erweiterten Kapitelmarken._

- Export: **Metadaten-Dialog**  
_Im Eingabedialog für die MP3-Metadaten sind nun auch Kommas erlaubt, so dass man Kommas nun auch z.B. im Titel eines MP3 haben kann._

- Export: **Export Assistent**  
_Das Episodenbild des Podcats wird alle 2 Sekunden abgefragt, so dass man das Fenster nicht mehr schließen muss um zu sehen, ob es richtig erkannt wurde. Die Positionierung der Texte ist nun robust gegenüber unterschiedlichen Schriften._


