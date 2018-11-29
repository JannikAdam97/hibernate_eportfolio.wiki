## Voraussetzung
Für das Tutorial benötigt ihr:
* Ein relationales Datenbanksystem
  * Für das Tutorial **könnt** ihr eine [lokale MySQL-Datenbank](https://dev.mysql.com/downloads/windows/installer/) verwenden (web-community version)
* Die (aktuelle) [Hibernate Bibliothek](http://hibernate.org/orm/releases/) als Standalone oder Maven Artefakt
* (aktuelle) JDK :)

Falls Probleme bei der Installation von MySQL Workbench auftreten gibt es [hier](https://raw.githubusercontent.com/JannikAdam97/hibernate_eportfolio/master/wikiPics/MissionTaskHeader.PNG) eine Installationsanleitung von einem anderen E-Portfolio.
Ich würde jedoch empfehlen nicht den Setup-Type "Developer-Default", sondern "Custom" zu wählen.
Benötigte Komponenten sind: MySQL Server, MySQL Workbench, MySQL Shell, MySQL Router, Connector/J, Connector/ODBC

## Ziel
Wir besitzen eine Java-Anwendung die folgende Klassen definiert:
* Class: Mission (aka. Lernziel)
* Class: Task (aka. Aufgabe)

Die Klasse Mission besitzt eine Sammlung von Instanzen der Klasse Task.
Somit besitzt Mission zu Task eine 1:n (One-To-Many) Beziehung.
Instanzen von Mission (und Task) sollen nun mithilfe von Hibernate in der Datenbank persistiert werden.

![Mission class header](https://raw.githubusercontent.com/JannikAdam97/hibernate_eportfolio/master/wikiPics/MissionClassHeader.PNG)
![Task class header](https://raw.githubusercontent.com/JannikAdam97/hibernate_eportfolio/master/wikiPics/MissionTaskHeader.PNG)

## Datenbank