# Projekt

Aus Punkt 1 der Anforderungen erhalten wir ein Desktop-Projekt mit einer View. Hierzu bietet sich in Visual-Studio ein WPF-, Web- oder ein MAUI-Projekt an. Um die neue Technologie MAUI kennenzulernen, werden wir ein MAUI-Projekt verwenden. Dazu benötigen wir für die Models MAUI-Bibliotheken.

# Board

Die Tafel benötigt ein Model ''Board''. 
* Dieses ''Board'' beinhaltet nach Punkt 2 der Anforderung einen Prüfungstitel ''CompetitionTitle'' (string).
* Nach Punkt 3 der Anforderungen besitzt ''Board'' eine Liste von ''RnHs'' (IEnumerable<RnH>).

| **Board**| |
| --- | --- | 
| **Name** | **Typ**|
| CompetitionTitle | string|
| RnPs | IEnumerable<RnH>|

# RnH

* Nach Punkt 3 benötigt ein ''RnH'' eine Kopfnummer ''HorseNo'' (integer).
* Nach Punkt 4 der Anforderungen benötigt ein ''RnH'' eine Reihenfolgenposition ''Order'' (integer) und eine eindeutige ID ''ID'' (interger).
* Nach Punkt 7 der Anforderungen besitzt ein ''RnH'' einen Status ''Status'' (Enum RnHStatus). 
* Nach Punkt 9 der Anforderungen besitzt ein ''RnH'' ein Note ''Mark'' (double). 
* Nach Punkt 12 der Anforderungen besitzt ein ''RnH'' einen Marker ''IsDisqualificated'' (bool), der angibt, ob er disqualifiziert ist.
* Nach Punkt 13 der Anforderungen besitzt ein ''RnH'' einen Marker ''IsRanked'' (bool), der angibt, ob er platziert ist.

| **RnH**| |
| --- | --- | 
| **Name** | **Typ**|
| HorseNo| integer|
| ID| integer|
| Order| integer|
| Status| RnHStatus|
| Mark| double|
| IsDisqualificated| bool|
| IsRanked| bool|

# RnHStatus

* Nach Punkt 8 der Anforderungen besitzt ein ''RnHStatus'' die Fälle: noch nicht da, auf Abreiteplatz, in Vorbereitungsviereck, in Prüfungsviereck, Prüfung abgeschlossen. Der Default-Status ist: noch nicht da.

| **RnHStatus**|
| --- | 
| **States** |
| NotPresent |
| OnWarmUpField |
| OnPreparationField |
| OnCompetitionField |
| CompetitionDone |