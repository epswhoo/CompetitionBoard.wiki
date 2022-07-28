# SourceCode-Verwaltung

Um den SourceCode gemeinsam zu bearbeiten wird er in eine Cloud geladen und ein SourceCode-Manager verwendet, um ihn runter- und hochzuladen.

Für diese SourceCode-Verwaltung gibt es verschiedene Tools. Die bekanntesten sind
* SVN
* Git

Bei Rittal wird beides verwendet, bei der Isabellenhütte wird SVN verwendet. Beide Tools funktionieren in unserem Gebrauch sehr ähnlich.

Wenn nun der SourceCode in einer Cloud gespeichert wird, gibt es immer mindestens zwei Speicherorte
* Cloud
* lokal auf dem eigenen PC

Zum Weiterentwickeln des SourceCodes wird er von der Cloud auf den eigenen Rechner runtergeladen, bearbeitet und schließlich wieder hochgeladen. Beide Verzeichnisse müssen regelmäßig synchronisiert werden. Folgende Aktionen gibt es

{| class="wikitable"
! Name !! Beschreibung
|- 
| Checkout || lädt den SourceCode runter (wird nur einmal gemacht, danach bleibt der Code lokal)
|-
| Pull || holt die aktuellste Version, d.h. alle Änderungen, die andere in der Zwischenzeit gemacht haben
|-
| Commit || markiert die eigenen Änderungen, die hochgeladen werden sollen
|-
| Push || lädt die gemachten Änderungen hoch (Diesen Schritt gibt es nur bei Git, nicht bei SVN)
|}

Es gibt noch mehr Aktionen. Aber diese sollen hier erstmal reichen.

Als CloudService nehmen wir GitHub, da wir keinen eigenen Server haben. Hier ist schon alles für Git eingestellt und eine CLoud vorhanden.

Beide Tools haben eine Dateihistorie. D.h. man kann jederzeit alte Dateiversionen wieder herstellen.

# Dokumentation

Neben der Entwicklung der Software ist eine Dokumentation der Anforderungen und Aufbau und Bemerkungen zur Software notwendig. GitHub liefert ebenfalls ein Wiki, das für die Dokumentation verwendet wird.

# Aufgaben-Management

In der Entwicklung einer Sache (hier Software) wird das gesamte Problem in viele kleine Teilprobleme zerlegt und die kleinen Teilprobleme nach und nach abgearbeitet. Außerdem kann dann besser abgeschätzt werden, in welchen Zeitrahmen welches Feature umgesetzt werden kann. Hier bietet GitHub ebenfalls schon ein Board. Die Aufgabenverwaltung in GitHub ist allerdings nicht so übersichtlich. Deshalb verwenden wir für eine bessere Übersicht das Extension-Tool ZenHub für GitHub. ZenHub ist ein Tool für Projektmanagement. Hier werden die Aufgaben auch visuell nach Status getrennt. Es gibt geplante, in Bearbeitung, in Test und abgeschlossene Aufgaben. 
