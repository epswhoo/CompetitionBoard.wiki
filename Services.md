Da mehrere Anwender gleichzeitig auf die Tabelle zugreifen und sie verändern, wird ein globaler Datenspeicherung mit Lese und Schreibzugriff benötigt.

# TitleDBSvc

* Nach Punkt 2 der Anforderungen kann der ''TitleRepoSvc'' den Titel speichern, editieren und löschen. Kann die Aktion nicht ausgeführt werden, so wird ein Fehlercode zurückgegeben.


# RnHsRepoSvc

* Nach Punkt 3 der Anforderungen kann der ''RnHsRepoSvc'' mit einer Liste an Kopfnummer eine Liste an RnHs erstellen und den ''RnHsDBSvc'' zum Speichern verwenden. Kann die Aktion nicht ausgeführt werden, so wird ein Fehlercode zurückgegeben.

* Nach Punkt 4 der Anforderungen kann der ''RnHsRepoSvc'' mit Angabe einer Reihenfolgenposition an dieser Position einen ''RnH'' einfügen. D.h. der ''RnHsDBSvc'' wird verwendet um Reihenfolge anzupassen. Anschließend wird der ''RnHsDBSvc'' verwendet, um das neue ''RnH'' einzufügen. Liegt die Reihenfolgenposition außerhalb der Liste der ''RnHs'' oder kann die Aktion nicht ausgeführt werden, so wird ein Fehlercode zurückgegeben.

* Nach Punkt 5 der Anforderungen kann der ''RnHsRepoSvc'' den ''RnHsDBSvc'' verwenden, um ein ''RnH'' zu editieren. Wird der Status von ''CompetitionFinished'' auf einen anderen Status gesetzt, so müssen mit Hilfe des ''RnHDBSvc'' Note und Disqualifikation zurückgesetzt werden. Eine Note darf nur eingetragen sein, wenn sie zwischen 0.0 und 10.0 liegt, der Status auf ''CompetitionFinished'' steht und der ''RnH'' nicht disqualifiziert ist. Liegt die Note nicht innerhalb von 0.0 und 10.0, so wird ein Fehlercode zurückgegeben. Steht der Status nicht auf ''CompetitionFinished'', so wird ein Fehlercode zurückgegeben. Ausserdem darf ein ''RnH'' nur platziert sein, wenn sie eine Note besitzt, sonst wird ein Fehlercode zurückgegeben.


* Nach Punkt 14 der Anforderungen kann der ''RnHsRepoSvc'' den ''RnHsDBSvc'' verwenden, um den Titel und alle ''RnHs'' zu löschen. Kann die Aktion nicht ausgeführt werden, so wird ein Fehlercode zurückgegeben.

# RnHsDBSvc

* Nach Punkt 3 der Anforderungen kann der ''RnHsDBSvc'' einen RnH hinzufügen, editieren und löschen. Kann die Aktion nicht ausgeführt werden, so wird ein Fehlercode zurückgegeben.

* Nach Punkt 4 der Anforderungen kann der ''RnHsDBSvc'' zu einer gegebenen Reihenfolgeposition die Reihenfolgeposition alle anderen ''RnH'', deren Reihenfolgeposition größer oder gleich sind, um eins erhöhen. Kann die Aktion nicht ausgeführt werden, so wird ein Fehlercode zurückgegeben.