Diese Datei enthält die eventsHandler Klasse. Diese liest einmalig alle Events aus der JSON-Datei ein und stellt danach z.B. eine Suchfunktion zur Verfügung.

Es muss einmalig eine Instanz der Klasse erzeugt werden, danach muss die init()-Funktion aufgerufen werden. Diese parst einmalig die JSON Datei und ruft danach die übergebene callback-Funktion auf. Nach dem die Instanz initialisiert wurde, können alle ihre Methoden genutzt werden.

**Bsp.:**

`    var events = new eventsHandler("resources/events.json");`

_Eine Instanz der Klasse wird erzeugt. Dabei wird der Pfad zur JSON-Datei übergeben._

    `events.init(function() {`
            `// Hier können alle Methoden aufgerufen werden. Deshalb ist es sinnvoll, alles in dieser Funktion zu wrappen.`
        `});`


### eventsHandler.init(callback)
Diese Funktion initialisiert die Instanz und parst das aktuelle JSON-File.

**Bsp:**  
_siehe oben_

***

### eventsHandler.onDay(day)
Diese Funktion gibt alle Events als Array zurück, die an diesem beliebigen Tag stattfinden. Der Tag kann in einem beliebigen Format angegeben werden, innerhalb der Funktion wird ein JavaScript Date Object erzeugt.

**Bsp:**  
_siehe test_events.html_

***

### eventsHandler.getSingle(id)
Gibt ein beliebiges Event, je nach id, zurück.

**Bsp:**  
_siehe test_events.html_

***

### eventsHandler.search(value)
Durchsucht alle Events nach einer bestimmten Zeichenkette. Intern wird mit einer rekursiven Funktion gearbeitet, die diese Zeichenkette solange an den Leerzeichen trennt und den Rest weitergibt, bis nur noch ein einzelnes Keyword übrig ist. Danach werden nur noch die Inhalte durchsucht, in welchen schon das vorhergegangene Keyword gefunden wurde. Es werden Name, Beschreibung, Tags und Kategorien durchsucht.
Diese Funktion gibt ein Array zurück, welches wieder Arrays der Länge 2 enthält. Darin befinden sich einerseits ein kurzer Beschreibungsausschnitt, mit dem hervorgehobenen Suchwort, und das gesamte Event an sich.

**Bsp:**  
_siehe test_events.html_

***

### eventsHandler.isInPeriod(checkDate, periodStart, periodEnd)
Diese Funktion checkt, ob ein bestimmter Zeitpunkt in einer bestimmten Zeitperiode liegt. Falls es nur um den Tag geht, muss man darauf achten, nur Daten ohne Uhrzeit zu übergeben.  
**Bsp:**  
`eventsHandler.isInPeriod("2014/11/24", "2014/11/24", "2014/11/24");` **true**  
`eventsHandler.isInPeriod("2014/11/24 07:00:00", "2014/11/24 07:05:00", "2014/11/25");` **false**  
`eventsHandler.isInPeriod("2014/11/24", "2014/11/20", "2014/11/28");` **true**    

***