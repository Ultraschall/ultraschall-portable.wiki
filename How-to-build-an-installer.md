Auf https://github.com/Ultraschall/ultraschall-installer/actions gehen.

__Pre-release-Installer:__  
Dort kann man links auf Build klicken. Auf der sich öffnenden Seite klickt man auf Run Workflow rechts.  
![image](https://github.com/user-attachments/assets/5f57c340-7bd0-475e-99d6-3b50523175a3)

Dort wählt man entweder develop aus für den develop-Branch des installers(wenn Ihr Änderungen am Installer testen wollt, bevor sie in den Main-Branch des Installers gemerged werden), oder Main-Branch, wenn alle Änderungen des develop-Branches gemerged wurden. Das Builden dauert ca 4-5 Minuten.  

Danach auf Releases gehen um dort herunterzuladen: https://github.com/Ultraschall/ultraschall-installer/releases  
_**!!!WICHTIG!!!:**_ Die Installer sind nicht immer alle korrekt sortiert, sprich, der Installer ganz oben kann ein älterer sein, daher nachschauen, von wann der Installer ist. Der der erst ein paar Minuten alt ist, ist der Richtige.  


__Final Installer:__  
Auf https://github.com/Ultraschall/ultraschall-installer/actions gehen, dann:  
![a](https://github.com/user-attachments/assets/101dd94d-482f-4b66-9899-0322eaf77a01)

Die liegt dann hier und hat den Prefix V5.1_6, d.h. Version 5.1 Build 6.   
https://github.com/Ultraschall/ultraschall-installer/releases 
![b](https://github.com/user-attachments/assets/6b8141db-edc3-4dd6-8abb-2006f3800ca5)

Bei Gefallen bitte das tag v5.1 dran, Assets runterladen und ab auf die Website damit. Fertig!  
![c](https://github.com/user-attachments/assets/98080a42-034d-4419-bdbc-5a9c12979ca7)


**_Updaten der Versionssnummer:_**  
Im Develop-Branch des Installers durch alle Dateien schauen, wo die alte Versionssnummer vorhanden ist(z.B. 5.1.1) und diese durch die Neue ersetzen.
Dann nen PR des develop-Branchs für den Main-Branch vorbereiten(der PR kann erste gemerged werden, wenn der PR reviewed wurde!
Dann mergen und alles ist fertig.