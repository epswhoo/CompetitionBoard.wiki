# Projekt

Aus Punkt 1 der Anforderungen erhalten wir ein Desktop-Projekt mit einer View. Hierzu bietet sich in Visual-Studio ein WPF-, Web- oder ein MAUI-Projekt an. Um die neue Technologie MAUI kennenzulernen, werden wir ein MAUI-Projekt verwenden. Dazu benötigen wir für die Models MAUI-Bibliotheken.

# Board

Die Tafel benötigt ein Model ''Board''. 
* Dieses ''Board'' beinhaltet nach Punkt 2 der Anforderung einen Prüfungstitel ''CompetitionTitle'' (string).
* Nach Punkt 3 der Anforderungen besitzt ''Board'' eine Liste von ''RnPs'' (IEnumerable<RnP>).

| **Board**| |
| --- | --- | 
| **Name** | **Typ**|
| CompetitionTitle | string|
| RnPs | IEnumerable<RnP>|

# RnP

* Nach Punkt 3 benötigt ein ''RnP'' eine Kopfnummer ''HorseNo'' (integer).
* Nach Punkt 4 der Anforderungen benötigt ein ''RnP'' eine Reihenfolgenposition ''Order'' (integer) und eine eindeutige ID ''ID'' (interger).
* Nach Punkt 7 der Anforderungen besitzt ein ''RnP'' einen Status ''Status'' (Enum RnPStatus). 
* Nach Punkt 9 der Anforderungen besitzt ein ''RnP'' ein Note ''Mark'' (double). 
* Nach Punkt 12 der Anforderungen besitzt ein ''RnP'' einen Marker ''IsDisqualificated'' (bool), der angibt, ob er disqualifiziert ist.
* Nach Punkt 13 der Anforderungen besitzt ein ''RnP'' einen Marker ''IsRanked'' (bool), der angibt, ob er platziert ist.

| **Board**| |
| --- | --- | 
| **Name** | **Typ**|
| HorseNo| integer|
| ID| integer|
| Order| integer|
| Status| RnPStatus|
| Mark| double|
| IsDisqualificated| bool|
| IsRanked| bool|

# RnPStatus

* Nach Punkt 8 der Anforderungen besitzt ein ''RnPStatus'' die Fälle: noch nicht da, auf Abreiteplatz, in Vorbereitungsviereck, in Prüfungsviereck, Prüfung abgeschlossen. Der Default-Status ist: noch nicht da.

| **RnPStatus**| |
| --- | --- | 
| **States** |
| NotPresent |
| WarmUp |
| OnPreparationField |
| OnCompetitionField |
| CompetitionDone |