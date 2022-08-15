Da mehrere Clients auf die gleichen Daten zugreifen, müssen die Daten global gesichert werden. Dazu eignet sich eine MS SQL Datenbank. Um auf die Datenbank zuzugreifen wird ein MS SQL Server verwendet. Um den Server zu verwalten wird das Verwaltungstool MS SQL Server Management Studio verwendet. 


# MS SQL Server installieren

Download-Link

`https://go.microsoft.com/fwlink/?linkid=866658`


# MS SQL Server Management installieren

Download-Link

`https://docs.microsoft.com/de-de/sql/ssms/download-sql-server-management-studio-ssms?view=sql-server-ver16`


# MS SQL Server einrichten

Für das Einrichten der DB wird das MS SQL Server Management Studio verwendet.

[[https://github.com/epswhoo/CompetitionBoard/wiki/images/MenueMSSMS.png|alt=octocat|width=500px]]

## Anmeldemodus

Damit man sich global auf die Daten einwählen kann, muss der Server das erlauben. Das passiert, indem die Anmlwdung auf **SQL-Server- und Windows Authentifizierungsmodus** gestellt wird.

[[https://github.com/epswhoo/CompetitionBoard/wiki/images/ServerEigenschaften.png|alt=octocat|width=500px]]

[[https://github.com/epswhoo/CompetitionBoard/wiki/images/ServerSicherheit.png|alt=octocat|width=500px]]


## Neuer Sql-Benutzer

Nun müssen eine SQL-Server-Authentifizierungsanmeldung erstellt werden. D.h. es müssen User und PW eingetragen werden, mit denen auf die DB zugegriffen werden kann.

[[https://github.com/epswhoo/CompetitionBoard/wiki/images/NeueAnmeldung.png|alt=octocat|width=500px]]

[[https://github.com/epswhoo/CompetitionBoard/wiki/images/Anmeldung.png|alt=octocat|width=500px]]


# DB einrichten

Nun muss die CompetitionBoardDB erstellt und der Besitzer mit den oben angelegten Anmeldung verknüpft werden.

[[https://github.com/epswhoo/CompetitionBoard/wiki/images/NeueDB.png|alt=octocat|width=500px]]

[[https://github.com/epswhoo/CompetitionBoard/wiki/images/NeueDBBesitzer.png|alt=octocat|width=500px]]

[[https://github.com/epswhoo/CompetitionBoard/wiki/images/NeueDBSpeichern.png|alt=octocat|width=500px]]


# DB wiederherstellen

Die Datenbankstruktur ist im Repository unter 

`...`

gespeichert. Die Datei muss lokal ins Verzeichnis

`C:\Program Files\Microsoft SQL Server\MSSQL15.SQLEXPRESS\MSSQL\Backup`

kopiert werden. Nun muss die DB mit dem MS SQL Server Management Studio wiederhergestellt werden.

[[https://github.com/epswhoo/CompetitionBoard/wiki/images/DBWiederherstellen.png|alt=octocat|width=500px]]



# Tabellen

## Titel

## RnHs
