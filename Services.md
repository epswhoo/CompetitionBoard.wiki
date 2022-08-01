Da mehrere Anwender gleichzeitig auf die Tabelle zugreifen und sie verändern, wird ein globaler Datenspeicherung mit Lese und Schreibzugriff benötigt.

# TitleDBSvc

* Nach Punkt 2 der Anforderungen kann der ''TitleRepoSvc'' den Titel speichern, editieren und löschen. Kann die Aktion nicht ausgeführt werden, so wird ein Fehlercode zurückgegeben.


# RnHsRepoSvc

* Nach Punkt 3 der Anforderungen kann der ''RnHsRepoSvc'' mit einer Liste an Kopfnummer eine Liste an RnHs erstellen und den ''RnHsDBSvc'' zum Speichern verwenden. Kann die Aktion nicht ausgeführt werden, so wird ein Fehlercode zurückgegeben.

* Nach Punkt 4 der Anforderungen kann der ''RnHsRepoSvc'' mit Angabe einer Reihenfolgenposition an dieser Position einen ''RnH'' einfügen. D.h. der ''RnHsDBSvc'' wird verwendet um Reihenfolge anzupassen. Anschließend wird der ''RnHsDBSvc'' verwendet, um das neue ''RnH'' einzufügen. Liegt die Reihenfolgenposition außerhalb der Liste der ''RnHs'' oder kann die Aktion nicht ausgeführt werden, so wird ein Fehlercode zurückgegeben.

* Nach Punkt 5 der Anforderungen kann der ''RnHsRepoSvc'' den ''RnHsDBSvc'' verwenden, um ein ''RnH'' zu editieren. Kann die Aktion nicht ausgeführt werden, so wird ein Fehlercode zurückgegeben. 

* Nach Punkt 9 der Anforderungen kann der ''RnHsRepoSvc'' die Note eines ''RnH'' zu editieren und die Disqualifizierung, falls sie eingetragen ist, zu löschen, solange die Note zwischen 0.0 und 10.0 liegt und der Status auf ''CompetitionFinished'' steht. Liegt die Note nicht innerhalb von 0.0 und 10.0, so wird ein Fehlercode zurückgegeben. Steht der Status nicht auf ''CompetitionFinished'', so wird ein Fehlercode zurückgegeben. Kann die Aktion aus einem anderen Grund nicht ausgeführt werden, so wird ein Fehlercode zurückgegeben.

* Nach Punkt 12 der Anforderungen kann der ''RnHsRepoSvc'' den ''RnHsDBSvc'' verwenden, um ein ''RnH'' die Note zu löschen und ihn disqualifiziert zu markieren. Kann die Aktion nicht ausgeführt werden, so wird ein Fehlercode zurückgegeben. 




# Anforderung
12. Die Note muss auch den Status disqualifiziert haben können.
13. Die Note kann als platziert markiert werden.
14. Die gesamte Tabelle muss löschbar sein.

# RnHsDBSvc

* Nach Punkt 3 der Anforderungen kann der ''RnHsDBSvc'' einen RnH hinzufügen, editieren und löschen. Kann die Aktion nicht ausgeführt werden, so wird ein Fehlercode zurückgegeben.

* Nach Punkt 4 der Anforderungen kann der ''RnHsDBSvc'' zu einer gegebenen Reihenfolgeposition die Reihenfolgeposition alle anderen ''RnH'', deren Reihenfolgeposition größer oder gleich sind, um eins erhöhen. Kann die Aktion nicht ausgeführt werden, so wird ein Fehlercode zurückgegeben.

* Nach Punkt 9 der Anforderungen kann der ''RnHsDBSvc'' die Disqualifizierung zurücknehmen und eine Note speichern. Kann die Aktion nicht ausgeführt werden, so wird ein Fehlercode zurückgegeben.

* Nach Punkt 12 der Anforderungen kann der ''RnHsDBSvc'' die Note löschen und eine Disqualifikation speichern. Kann die Aktion nicht ausgeführt werden, so wird ein Fehlercode zurückgegeben.
