# Allgemein
1.	Im Dressurturnier treten pro Prüfung/Anforderungen eine Gruppe von Reiter+Pferd (R+P) gegeneinander an.
2.	Die Prüfungen unterscheiden sich in Schwierigkeitsgraden und Lektionen.
3.	In einer Prüfung kann ein Pferd von mehreren Reiten geritten werden. Genauso kann ein Reiter in einer Prüfung mit mehreren Pferden antreten.
4.	Jedes Pferd erhält über das ganze Turnier eine eindeutige Kopfnummer. Ein Reiter wird über seinen Namen identifiziert.
5.	Nach abgeschlossener Prüfung erhält ein R+P eine Note oder ist disqualifiziert. Eine Note kann zwischen 0.0 und 10.0 gegeben werden. In der Regel wird eine Note zwischen 4.0 und 9.0.

# Prüfung
1.	Beginnt eine Prüfung, so kommen nach und nach die R+P zum Abreiteplatz.
2.	Ist ein R+P als übernächsten dran, so wird das R+P in der Vorbereitungsviereck geschickt.
3.	Ist ein R+P als nächstes dran, so wird es ins Prüfungsviereck geschickt.
4.	Verlässt ein R+P das Prüfungsviereck, so ist seine Prüfung abgeschlossen.
5.	Haben die Richter sich für eine Note entschieden, so wird sie vom Sprecher veröffentlicht. Ein R+P kann auch disqualifiziert werden. Dann erhält es keine Note.
6.	Haben alle R+P ihre Prüfung abgeschlossen, wird von den Richtern festgelegt, wer zur Siegehrung darf. Die Platzierten werden vom Sprecher ausgerufen.

# Tafeln

Damit die Reiter beim Abreiten einschätzen können, wieviel Zeit sie noch bis zu ihrer Prüfung haben, wird eine Tafel aufgestellt mit dem aktuellen Status. Genauer bedeutet es:

1. Zunächst wird der Name der Prüfung auf die Tafel geschrieben. Danach wird auf der Tafel eine Liste mit drei Spalten angelegt. In Jede Zeile werden die Kopfnummern der Pferde eingetragen, die an der Prüfung teilnehmen. Dabei kann eine mehrmals eingetragen werden, wenn z.B. zwei Reiter mit dem selben Pferd antreten. In der ersten Spalte wird später der Status eingetragen, in der zweiten jetzt schon die Kopfnummer und in der letzten später die Note.

[[https://github.com/epswhoo/CompetitionBoard/wiki/images/BoardStart.png|width=500px]]

2. Anschließend wird die Tabelle nochmal korrigiert, falls es einen Tippfehler gab oder falls eine Nummer zuviel oder zwenig eingetragen wurde.
3. Erscheinen nun die Reiter auf den Abreiteplätzen, so wird das an der Tafel mit einem Punkt in der Statusspalte markiert.
4. Werden nun R+P ins Vorbereitungsviereck geschickt, so erhalten sie zwei Punkte in der Statusspalte.
5. Werden R+P ins Prüfungsviereck geschickt, so werden sie mit einem Strich durchgestrichen.
6. Hat ein R+P die Prüfung abgeschlossen, so wird es doppel druchgestrichen.
7. Ist die Note bekannt, so wird die Note im Feld Note eingetragen.

[[https://github.com/epswhoo/CompetitionBoard/wiki/images/BoardInProgress.png|alt=octocat|width=500px]]

8. Sind alle R+P die Prüfung geritten, so wird die Platzierung bekannt gegeben. Ist ein R+P platziert, so wird die Note umkreist.

[[https://github.com/epswhoo/CompetitionBoard/wiki/images/BoardFinished.png|width=500px]]

# Anforderung
1. Die Tafel soll digitalisiert werden.
2. Der Prüfungstitel ist editierbar und sichtbar.
3. Mit Hilfe einer Liste von Kopfnummer kann die Tabelle erstellt werden.
4. In ieder Zeile muss eine neue Kopfnummer davor und danach eintragbar sein.
5. Jede Zeile muss editierbar sein.
6. Jede Zeile muss löschbar sein.
7. Jede Zeile hat einen Status. 
8. Der Status hat die Fälle: noch nicht da, auf Abreiteplatz, in Vorbereitungsviereck, in Prüfungsviereck, Prüfung abgeschlossen. Der Default-Status ist: noch nicht da.
9. Jede Zeile hat eine Note. 
10. Die Note ist editierbar sein.
11. Die Note ist ausgeblendet, solange sie noch nicht eingetragen wurde.
12. Die Note muss auch den Status disqualifiziert haben können.
13. Die Note kann als platziert markiert werden.
14. Es kann eine Mindestnote für Platzierungen eingegeben werden.
15. Die gesamte Tabelle muss löschbar sein.