### isInPeriod(checkDate, periodStart, periodEnd)
Diese Funktion checkt, ob ein bestimmter Zeitpunkt in einer bestimmten Zeitperiode liegt. Falls es nur um den Tag geht, muss man darauf achten, nur Daten ohne Uhrzeit zu übergeben.  
**Bsp:**  
`isInPeriod("2014/11/24", "2014/11/24", "2014/11/24");` **true**  
`isInPeriod("2014/11/24 07:00:00", "2014/11/24 07:05:00", "2014/11/25");` **false**  
`isInPeriod("2014/11/24", "2014/11/20", "2014/11/28");` **true**    

***

### getEvents(askDate, callback)  
Diese Funktion gibt alle Events, die an dem jeweiligen Tag liegen, als Objekte in einem Array an die gegebene callback funktion weiter. Da das Auslesen der JSON-Datei asynchron verläuft, muss eine callback Funktion aufgerufen werden, es kann kein return genutzt werden.
**Bsp:**  
`getEvents("2014/11/24", function(result) {`  
`  var events = result;`  
`});`  
Events beinhaltet nun die Events des jeweiligen Tages als JSON-Objekt.