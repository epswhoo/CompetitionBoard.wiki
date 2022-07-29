# Projekt

Aus Punkt 1 der Anforderungen erhalten wir ein Desktop-Projekt mit einer View. Hierzu bietet sich in Visual-Studio ein WPF-, Web- oder ein MAUI-Projekt an. Um die neue Technologie MAUI kennenzulernen, werden wir ein MAUI-Projekt verwenden. Dazu benötigen wir für die Models MAUI-Bibliotheken.

# Board

Die Tafel benötigt ein Model ''Board''. Dieses ''Board'' beinhaltet nach Punkt 2 der Anforderung einen Prüfungstitel ''CompetitionTitle'' und nach Punkt 3 der Anforderungen eine Liste von ''RnP''.

->Tabelle

# RnP

Nach Punkt 3 benötigt ein ''RnP'' eine Kopfnummer ''HorseNo''. Nach Punkt 4 der Anforderungen benötigt ein ''RnP'' eine Reihenfolgenposition ''Order'' und eine eindeutige ID ''ID''. Nach Punkt 7 der Anforderungen besitzt ein ''RnP'' einen Status ''Status''. Nach Punkt 8 der Anforderungen besitzt ein ''RnP'' einen Marker ''IsDisqualificated'', der angibt, ob er disqualifiziert ist, und ein Note ''Mark''. 

Nach Punkt 8 der Anforderungen besitzt ein ''RnP'' einen Marker ''IsDisqualificated'', der angibt, ob er disqualifiziert ist, und ein Note ''Mark''. 


# Anforderung
1. Die Tafel soll digitalisiert werden.
2. Der Prüfungstitel ist editierbar und sichtbar.
3. Mit Hilfe einer Liste von Kopfnummer kann die Tabelle erstellt werden.
4. In ieder Zeile muss eine neue Kopfnummer davor und danach eintragbar sein.
5. Jede Zeile muss editierbar sein.
6. Jede Zeile muss löschbar sein.
7. Der Status muss hat die Fälle: noch nicht da, auf Abreiteplatz, in Vorbereitungsviereck, in Prüfungsviereck, Prüfung abgeschlossen. Der Default-Status ist: noch nicht da.
8. Die Note ist ausgeblendet, solange sie noch nicht eingetragen wurde.
9. Die Note ist editierbar sein.
10. Die Note muss auch den Status disqualifiziert haben können.
11. Die Note kann als platziert markiert werden.
12. Die gesamte Tabelle muss löschbar sein.