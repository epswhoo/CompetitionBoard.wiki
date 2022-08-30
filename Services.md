Da mehrere Anwender gleichzeitig auf die Tabelle zugreifen und sie verändern, wird ein globaler Datenspeicherung mit Lese- und Schreibzugriff benötigt.

# TitleDBSvc

* Nach Punkt 2 der Anforderungen kann der *TitleRepoSvc* den Titel speichern, editieren und löschen.<sup>(1)</sup>


# RnHsRepoSvc

* Nach Punkt 3 der Anforderungen kann der *RnHsRepoSvc* mit einem String als Liste an Kopfnummer eine Liste an RnHs erstellen und den *RnHsDBSvc* zum Speichern verwenden.<sup>(1)</sup> Die Aktion kann nicht ausgeführt werden, wenn
  * der *RnHsDBSvc* einen Fehlercode zurückgibt.


* Nach Punkt 4 der Anforderungen kann der *RnHsRepoSvc* mit Angabe einer Reihenfolgenposition an dieser Position einen *RnH* einfügen. D.h. der *RnHsDBSvc* wird verwendet um Reihenfolge anzupassen. Anschließend wird der *RnHsDBSvc* verwendet, um das neue *RnH* einzufügen.<sup>(1)</sup> Die Aktion kann nicht ausgeführt werden, wenn
  * die Reihenfolgenposition außerhalb der Liste der *RnHs* liegt;
  * der *RnHsDBSvc* einen Fehlercode zurückgibt.

 
* Nach Punkt 5 und anderen Punkten der Anforderungen kann der *RnHsRepoSvc* den *RnHsDBSvc* verwenden, um ein *RnH* zu editieren.<sup>(1)</sup> Die Aktion kann nicht ausgeführt werden, wenn
  * eine Note eingetragen und 
    * die Note nicht zwischen 0.0 und 10.0 liegt;
    * der Status nicht auf *CompetitionDone* steht;
    * disqualifiziert aktiviert ist;
  * disqualifiziert ist und
    * der Status nicht auf *CompetitionDone* steht;
    * platziert aktiv ist;
  * platziert aktiv ist und keine Note eingetragen ist;
  * der *RnHsDBSvc* einen Fehlercode zurückgibt.

* Nach Punkt 14 der Anforderungen kann der *RnHsRepoSvc* kann eine Midestnote angegeben werden und alle *RnH* mit höher oder gleicher Note werden als platziert markiert und mit dem *RnHsDBSvc* werden alle geänderten RnHs gespeichert.<sup>(1)</sup> Die Aktion kann nicht ausgeführt werden, wenn
  * eine Mindestnote nicht zwischen 0.0 und 10.0 liegt;
  * nicht alle RnHs entweder eine Note besitzen oder disqualifiziert sind;
  * der *RnHsDBSvc* einen Fehlercode zurückgibt.

* Nach Punkt 15 der Anforderungen kann der *RnHsRepoSvc* den *RnHsDBSvc* verwenden, um den Titel und alle *RnHs* zu löschen.<sup>(1)</sup> Die Aktion kann nicht ausgeführt werden, wenn
  * der *RnHsDBSvc* einen Fehlercode zurückgibt.


# RnHsDBSvc

* Nach Punkt 3 und anderen Punkten der Anforderungen kann der *RnHsDBSvc* einen RnH hinzufügen, editieren und löschen.<sup>(1)</sup>

* Nach Punkt 4 und anderen Punkten  der Anforderungen kann der *RnHsDBSvc* zu einer gegebenen Reihenfolgeposition die Reihenfolgeposition alle anderen *RnH*, deren Reihenfolgeposition größer oder gleich sind, um eins erhöhen.<sup>(1)</sup>


***


<sup>(1)</sup> Kann die Aktion nicht ausgeführt werden, so wird ein Fehlercode zurückgegeben.