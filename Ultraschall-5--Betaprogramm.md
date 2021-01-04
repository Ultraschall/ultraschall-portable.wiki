# Ultraschall 5 Beta 1
31.12.2020

## Bekannte Einschränkungen
- Noch kein Installer sondern manuelle Installation, siehe unten
- Die Windows Version ist bisher kaum getestet. Es kann hier vermehrt zu Problemen kommen, diese bitte alle melden.
- Die Tutuorial Screens sind noch nicht angepasst
- Neue Versionen von StudioLink (OnAir) sind noch nicht mit dabei
- Nach erfolgreichem Taggen von MP3s erscheint eine leere Meldung, das Tagging sollte aber funktionieren
- Texte im Soundcheck sind noch nicht final
- Ansonsten würde ich es als produktionsreif bezeichnen
- MacOS: Auf M1-Rechnern läuft Ultraschall 5 derzeit nur in der Rosetta-Emulation, das aber sehr gut. Ausnahme: der Export ist sehr langsam, wenn man Dynamics 2 oder andere JS-Effekte nutzt. Wir arbeiten daran.
- Grundsätzlich läuft Ultraschall 5 auf Multimonitor-Setups, es kann aber zu sonderbaren Effekten beim Verschieben von Fenstern zwischen Monitoren kommen (wie bei allen bisherigen Versionen auch).

# Installation 

## Installation MacOS 
Die Installation erfolgt noch nicht über den Installer, sondern über das Entpacken einer .zip Datei. Das hat aber den Vorteil, dass man die Beta gut neben einer bestehenden 4er Version betreiben kann.

Folgende Schritte sind unbedingt achtsam umzusetzen:

### 1. Ultraschall 5 Beta 1 laden
https://files.rstockm.de/index.php/s/jyFk9RPcaLoDcbY
laden und irgendwo mit ausreichend Rechten entpacken. Falls der Download nicht funktionieren sollte, verschiedene Browser probieren.

### 2. REAPER laden
- Das aktuelle REAPER 6.19 laden: https://www.reaper.fm/download.php
- NICHT die ARM Beta (siehe oben) sondern die notarized für Catalina/Big Sur
- das .dmg öffnen und die REAPER.app in das entpackte Verzeichnis aus 1. legen, ebenso die eigene Lizenzdatei (`reaper-license.rk` so vorhanden).

### 3. Ultraschall starten
- ab MacOS Catalina sind sehr restriktive Sicherheitseinstellungen aktiv. Das führt dazu, dass unserer (noch) nicht signierten Beta erst mal nicht vertraut wird. Das lässt sich aber beheben, indem ihr
  - Beim ersten Mal die reaper.app mit der _rechten_ Maustaste anwählt und "öffnen/open" auswählt
  - Dann bei Warnungen Fehlermeldungen die weiteren komponenten Plugin, SWS, JS jeweils in den Sicherheitseinstellungen der MacOS Settings erlaubt/freigebt.
  - REAPER dafür so oft neu starten und die jeweiligen Rechte in den Settings erteilen, bis es ohne Warnung/Fehler startet (vermutlich 3x)

## Installation Windows 10
- die Standalone-Release hier laden und in einem Ordner mit ausreichenden Rechnen entpacken:
  - https://files.rstockm.de/index.php/s/fYGHtwPRwswDPCJ
- Fertig - einfach aus dem entpackten Ordner die REAPER.EXE starten.


# Was ist neu/zu testen
Das Changelog durchgehen und vor allem die neuen Funktionen testen:
https://github.com/Ultraschall/ultraschall-portable/wiki/Release-Notes
Wer es noch nicht gesehen hat: auch die Keynote sollte man vorher einmal gesehen haben:

https://media.ccc.de/v/rc3-700718-ultraschall_5_eine_einfuehrung

### 5. Feedback geben
Beobachtungen, Fehlermeldungen und gern auch Lob im RockjetChat abwerfen im Kanal #closedbeta

### 6. Spaß haben!

