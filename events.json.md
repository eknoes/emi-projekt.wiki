### Eigenschaften eines Events  
**id:** Eindeutige Nummer  
**name:** Name des Events  
**date:** Ein 2-Elementiges Array, date[0] = Startzeit date[1] = Endzeit  
**desc:** Beschreibung des Events
**image:** Array, erster Eintrag Bild, zweiter Eintrag Quelle (`"image": ['http://bild.jpg', 'http://quelle'],`   
**adress:** Adresse des Events (nützlich z.B. für Maps)  
**youtube:** Link zu einem YT Video _(optional)_  
**tags:** Array mit Tags zum Event _(optional)_  
**categories:** Ein Array, wobei Rangfolge der Kategorien categories[0]->categories[1]->usw.
**admission:** Der Eintrittspreis als Integer _(optional)_  