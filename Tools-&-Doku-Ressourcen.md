## Tools:
### Gif-Erstellung für Beispiele
Wenn Ihr ein Problem mit nem kurzen Gif zeigen wollt, weil es leichter zu verstehen ist, dann könnt Ihr das Tool LiceCap verwenden, welches von den Reaper-Entwicklern stammt:  
[https://www.cockos.com/licecap/](https://www.cockos.com/licecap/)  
Damit ist es sehr einfach Teile des Bildschirms mitzuschneiden.
  
  
### Gif Optimierung
Wenn Eure Gifs zu groß von der Dateigröße sind, könnt Ihr die hiermit optimieren  
[http://www.lcdf.org/gifsicle/](http://www.lcdf.org/gifsicle/)  
Gifs in das gleiche Verzeichnis wie das gifsicle command-tool packen und dann  
`gifsicle -O3 --batch -i *.gif`  
im Terminal eingeben.  
  
## Dokuressourcen Reaper
### Programmierung
- [Einführung in das Programmieren von Reaper mit ReaScript(Lua/Python/EEL)](https://www.reaper.fm/sdk/reascript/reascript.php)
- [Funktionsreferenz für ReaScript - Also auch alle C, Lua und SWS-extension Funktionen](http://mespotine.de/Ultraschall/Reaper_Api_Documentation.html)
- [Einführung in Effekt-Plugin-Programmierung in Reaper für JSFX-Plugins](https://www.reaper.fm/sdk/js/js.php)
- [Reaper-Internals Doku von @mespotine, z.B. zu Konfigurationsdateien](http://mespotine.de/Ultraschall/Reaper_Introduction.html)
- [Die ReaScript/JSFX-Sektion im Reaper-Forum](https://forum.cockos.com/forumdisplay.php?s=a30ff2c9787fc4b3d4cb07bc640d86fa&f=3)
- [Allgemeine Development-Sektion im Reaper-Forum](https://forum.cockos.com/forumdisplay.php?s=a30ff2c9787fc4b3d4cb07bc640d86fa&f=35)
- [Reaper-kb.ini-Dokumentation von @mespotine](http://mespotine.de/Ultraschall/reaper-kb.ini.html)
- [Posting im REAPER-Forum mit allen Doku-Bereichen von @mespotine](https://forum.cockos.com/showthread.php?t=207635)
  
### Theme  
- [Theme Programmierung mit "Walter" in Reaper - Grundlagen](https://www.reaper.fm/sdk/walter/)
- [Umfangreiches Tutorial zur Programmierung von "Walter", der Reaper-Themesprache](http://www.houseofwhitetie.com/reaper/walter_themers_guide.pdf)  

### Diverses
- [OSC in Reaper](https://www.reaper.fm/sdk/osc/osc.php)
- [verprogrammierbare Mouse-Cursor in Lua](https://www.reaper.fm/sdk/cursors/cursors.php)
- [Extension-Programmierung - Grundlagen (wie z.B.: SWS oder ultraschall-plugin)](https://www.reaper.fm/sdk/plugin/plugin.php)
- [Programmierung von VST-Plugins für Reaper](https://www.reaper.fm/sdk/vst/vst_ext.php) 

### Design
- [Frontify Online Styleguide, einigermaßen aktuell](https://company-84856.frontify.com/d/sQ03BjGaxnRg)