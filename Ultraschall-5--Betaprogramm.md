# Ultraschall 5 Beta 4
22.2.2021

## Bekannte Einschränkungen
- Bug: bei vielen Spuren und/oder kleinen Monitoren kann es passieren, dass die automagische Berechnung der Trackhöhen in einer Endlosschleife landet. Daher bis zur Beta 4 besser dieses Feature abschalten in den Ultraschall-Settings
- Bug: StudioLink-Spuren werden auf dem PC nicht verschieden eingefärbt
- Noch kein Installer sondern manuelle Installation, siehe unten
- Die Tutuorial Screens sind überarbeitet, aber noch nicht angepasst
- Nach erfolgreichem Taggen von MP3s erscheint eine leere Meldung, das Tagging sollte aber funktionieren
- Texte im Soundcheck sind noch nicht final
- Ansonsten würde ich es als produktionsreif bezeichnen
- Grundsätzlich läuft Ultraschall 5 auf Multimonitor-Setups, es kann aber zu sonderbaren Effekten beim Verschieben von Fenstern zwischen Monitoren kommen (wie bei allen bisherigen Versionen auch).

# Installation 

## Installation MacOS 
Die Installation erfolgt noch nicht über den Installer, sondern über das Entpacken einer .zip Datei. Das hat aber den Vorteil, dass man die Beta gut neben einer bestehenden 4er Version betreiben kann.

Folgende Schritte sind unbedingt achtsam umzusetzen:

### 1. Ultraschall 5 Beta 4 laden
https://files.rstockm.de/index.php/s/W65EPrAoN4EWZMb
laden und irgendwo mit ausreichend Rechten entpacken. Falls der Download nicht funktionieren sollte, verschiedene Browser probieren.

### 2. REAPER laden - Für M1 oder Intel
- Das aktuelle REAPER 6.23 laden: https://www.reaper.fm/download.php
- Jeweils die passende Version: macOS ARM64 Beta für M1 Macs, die 10.15+ für alle Intel Macs.
- das .dmg öffnen und die REAPER.app in das entpackte Verzeichnis aus 1. legen, ebenso die eigene Lizenzdatei (`reaper-license.rk` so vorhanden).

### 3. StudioLink aktualisieren
- von der Seite https://doku.studio-link.de/plugin/installation-plugin-neu.html die passende Version (normal oder ARM für M1) und entsprechend der Anleitung auf der Seite nach ~/Library/Audio/Plug-Ins/Components kopieren - die dort befindliche Datei überschreiben.
- Ebenso verfahren für StudioLink OnAir: https://doku.studio-link.de/plugin/installation-plugin-onair.html

### 4. Ultraschall starten
- ab MacOS Catalina sind sehr restriktive Sicherheitseinstellungen aktiv. Das führt dazu, dass unserer (noch) nicht signierten Beta erst mal nicht vertraut wird. Das lässt sich aber beheben, indem ihr
  - Beim ersten Mal die reaper.app mit der _rechten_ Maustaste anwählt und "öffnen/open" auswählt
  - Dann bei Warnungen Fehlermeldungen die weiteren komponenten Plugin, SWS, JS jeweils in den Sicherheitseinstellungen der MacOS Settings (Bereich `Sicherheit`, Reiter `Allgemein`, dann erscheinen die Komponenten jeweils unten) erlaubt/freigebt.
  - REAPER dafür so oft neu starten und die jeweiligen Rechte in den Settings erteilen, bis es ohne Warnung/Fehler startet (vermutlich 3x).

## Installation Windows 10 - noch Beta 3
- die Standalone-Release hier laden und in einem Ordner mit ausreichenden Rechnen entpacken:
  - https://files.rstockm.de/index.php/s/iFQAM7iq9nqfKLP
- Fertig - einfach aus dem entpackten Ordner die REAPER.EXE starten.


# Was ist neu/zu testen
Das Changelog durchgehen und vor allem die neuen Funktionen testen:
https://github.com/Ultraschall/ultraschall-portable/wiki/Release-Notes
Wer es noch nicht gesehen hat: auch die Keynote sollte man vorher einmal gesehen haben:

https://media.ccc.de/v/rc3-700718-ultraschall_5_eine_einfuehrung

### 5. Feedback geben
Beobachtungen, Fehlermeldungen und gern auch Lob im RockjetChat abwerfen im Kanal #closedbeta

### 6. Spaß haben!

