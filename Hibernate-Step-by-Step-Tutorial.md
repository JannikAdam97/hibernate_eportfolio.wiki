## Voraussetzung
Für das Tutorial benötigt ihr:
* Ein relationales Datenbanksystem
  * Für das Tutorial **könnt** ihr eine [lokale MySQL-Datenbank](https://dev.mysql.com/downloads/windows/installer/) verwenden (web-community version). Das Tutorial ist aber auch mit anderen RDBMS durchführbar.
* Die (aktuelle) [Hibernate Bibliothek](http://hibernate.org/orm/releases/) als Standalone oder Maven Artefakt (Einbindung mit Maven wird erklärt)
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
Nach erfolgreicher Installation der MySQL Workbench erstellen wir, nachdem wir uns mit unserem Datenbanksystem verbunden haben, ein neues Datenbankschema. Möglich durch Klicken des entsprechenden Knopfes (hier gelb markiert).
![DB new scheme](https://raw.githubusercontent.com/JannikAdam97/hibernate_eportfolio/master/wikiPics/MySQLWorkbench_newScheme.PNG)  
Ich habe mein Schema '**eportfolio**' genannt.  
Jetzt wollen wir die zwei Datenbanktabellen für Mission und Task erstellen. Dafür klicken wir links im Navigator unter 'Schemas' auf unser neu erstelltes Schema und drücken den Knopf um eine neue Datenbanktabelle zu erzeugen(rechts neber dem Knopf um ein neues Schema zu erstellen). Die Tabellen sollen folgendermaßen eingerichtet werden.
![Mission Tabelle Konfiguration](https://raw.githubusercontent.com/JannikAdam97/hibernate_eportfolio/master/wikiPics/missionTable.PNG)
  
und  
![Task Tabelle Konfiguration](https://raw.githubusercontent.com/JannikAdam97/hibernate_eportfolio/master/wikiPics/taskTable.PNG)

Jetzt können wir bereits erkennen wo ein Problem das Hibernate lösen soll liegt. In der zuvor gezeigten Mission Klasse gibt es ein Attribut 'Set tasks', die Tabelle 'mission' hat das nicht, jedoch hat die Tabelle 'task' eine Spalte für die 'missionid'. Wir sehen hier gibt es einen Konflikt: Objektreferenz vs. Fremdschlüssel.

## Hibernate Einbindung
(Hier ist die Stelle an der ihr mein Repository klonen könnt, dann müsst ihr das theoretisch nicht mehr machen)  
Um Hibernate verwenden zu können brauchen wir eine [aktuelle Maven Version](https://maven.apache.org/download.cgi).

### pom.xml
Bei der Erstellung des Maven Projekts müssen wir lediglich zwei Abhängigkeiten in unserer pom.xml eintragen.
```
<dependency>
  <groupId>org.hibernate</groupId>
  <artifactId>hibernate-agroal</artifactId>
  <version>5.3.7.Final</version>
</dependency>
<dependency>
  <groupId>mysql</groupId>
  <artifactId>mysql-connector-java</artifactId>
  <version>8.0.11</version>
</dependency>
```
Mehr ist nicht notwendig um Hibernate in Betrieb zu nehmen.

### Java & Hibernate
Die Anwendung die erstellte Instanzen von den Klassen Mission und Task persistieren soll besteht aus folgenden Dateien:
* Mission.java (POJO)
* Task.java (POJO)
* Mission.hbm.xml (Hibernate Mappingdatei zwischen Java-Klassen und Datenbanktabellen)
* hibernate.cfg.xml (Hibernate Konfigurationsdatei für die zu verwendene Datenbank)
* Administrator.java (hier steckt die Logik der Anwendung)
* HibernateUtil.java (optional, dient lediglich als Singleton-Implementation für die SessionFactory)