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

## Java & Hibernate
Die Anwendung die erstellte Instanzen von den Klassen Mission und Task persistieren soll besteht aus folgenden Dateien:
* Mission.java (POJO)
* Task.java (POJO)
* Mission.hbm.xml (Hibernate Mappingdatei zwischen Java-Klassen und Datenbanktabellen)
* hibernate.cfg.xml (Hibernate Konfigurationsdatei für die zu verwendene Datenbank)
* Administrator.java (hier steckt die Logik der Anwendung)
* HibernateUtil.java (optional, dient lediglich als Singleton-Implementation für die SessionFactory)

### POJO
Simple Klassen für Mission und Task mit Konstruktor, Getter- und Settermethoden, deren Instanzen in der DB persistiert werden sollen.

### Konfigurationsdatei
Schauen wir uns mal die hibernate.cfg.xml an.  
![Hibernate Konfigurationsdatei](https://raw.githubusercontent.com/JannikAdam97/hibernate_eportfolio/master/wikiPics/Hibernateconfig.png)  
In der Konfigurationsdatei wird Hibernate für die Datenbank, die wir verwenden, konfiguriert.  
Hier müsst ihr wissen welchen Datenbanktreiber- und dialekt eure Datenbank verwendet. Für die MySQL Workbench Datenbank ist es wie in dem Bild angegeben. Dann müssen wir mit der URL noch angeben wie man unsere Datenbank erreichen kann und den Benutzer der Datenbank den Hibernate verwenden soll, mit ensprechendem Passwort.  
Interessant ist jetzt nur noch die letzte Zeile in der wir unsere Mappingdatei(en) angeben, die Hibernate verwenden soll.

### Mapping
Schauen wir uns das Mapping für die Klasse Mission in der Mission.hbm.xml an.
```
<class name="Mission" table="mission">      
  <meta attribute="class-description">
      Diese Klasse beinhaltet die Details des Lernziels;
  </meta>
      
  <id name="id" type="int" column="id">
     <generator class="native"/>
  </id>
      
  <property name="owner" column="owner" type="string"/>
  <property name="missionname" column="missionname" type="string"/>
  <property name="description" column="description" type="string"/>
  <set name="tasks" cascade="all">
      <key column="missionid"/>
      <one-to-many class="Task"/>
  </set>
</class>
```
In dem Tag **\<class\>** geben wir an auf welche Datenbanktabelle eine Klasse gemappt werden soll.  
Achtung! -> Case-sensitive  
In dem Tag **\<meta\>** können wir eine Beschreibung hinterlegen.  
In dem Tag **\<id\>** geben wir an welches Attribut der Klasse als Primärschlüssel verwendet werden soll. Dieser wird mit dem Tag **\<generator\>** ergänzt, damit sagen wir Hibernate wie die IDs von neuen Einträgen zu generieren sind.  
In den Tags **\<property\>** geben wir die restlichen Attribute der Klassen an, die auf die entsprechenden Datenbanktabellenspalten gemappt werden.  
Mit dem Tag **\<set\>** geben wir an, dass die Objektreferenzen der Mission im Set 'tasks' als Fremdschlüsselbeziehung in der Tabelle 'task' in der Spalte 'missionid' eingetragen werden sollen.  
Der Aufbau für das Mapping für Task ist ähnlich.

### Logik (Administration.java)
So, jetzt kommen wir zum Herzstück der Anwendung. Hier wollen wir mit Instanzen von Mission und Task simple CRUD-Methoden auf die Datenbank ausüben.  
Zuerst müssen wir eine SessionFactory erstellen. Ein kurzer Blick in HibernateUtil.java verrät, dass wir diese durch  
` sessionFactory = new Configuration().configure().buildSessionFactory(); `  
erzeugen. Aber zurück zu Adminstration.java; ich zeige euch wie man eine neue Task an eine bereits persisiterte Mission hinzufügen kann. Wir nennen die Methode addTask(...). Grundsätzlich gibt es nicht viel zu implementieren. Wir müssen uns mithilfe der **SessionFactory** eine **Session** holen. Das ist die primäre Schnittstelle, mit der wir zu unserer Datenbank kommunizieren. In einer Session können wir **Transaktionen** starten, mit denen wir (getane) Arbeit übermitteln.  
Die Methode sieht folgendermaßen aus.
```
public void addTask(Task task, Integer missionID) {
        Session session = sessionFactory.openSession();
        Transaction tx = null;

        try {
            tx = session.beginTransaction();
            Mission mission = (Mission) session.get(Mission.class, missionID);
            mission.getTasks().add(task);
            tx.commit();
        } catch (HibernateException e) {
            if (tx!=null) {
                tx.rollback();
            }
            e.printStackTrace();
        } finally {
            session.close();
        }
}
```

Als Parameter wird die Task-Instanz und die ID der Mission, an der wir die Task anhängen sollen, übergeben.
In der Methode öffnen wir zunächst eine Session mit **openSession()**. Bei Transaktionen kann einiges schief gehen, daher arbeiten wir mit einem try{}catch{}finally{}-Block, damit wir im Falle eines Fehlers die Datenbank bzw. die Session auf einen konsistenten Zustand zurücksetzen können.  
Wir starten eine Transaktion, da wir mit der Datenbank arbeiten wollen. Wir holen uns das Missionsobjekt mit **session.get(\<Klasse\>, ID)**. Jetzt können wir das Taskobjekt mit der Setter-Methode von Mission an das Missionobjekt übergeben. Jetzt haben wir das Taskobjekt erfolgreich zur Mission hinzugefügt. Der Aufruf der Methode **session.save(\<Objekt\>)** ist nicht notwendig, da sich das Missionobjekt im aktuellen Sessionkontext befindet. Somit müssen wir die Transaktionen lediglich übermitteln mit *commit()*. Zum Schluss schließen wir noch die Session und jetzt kann jede übergebene Task an eine bereits persistierte Mission mit deren ID in die Datenbank eingelagert werden.  

## Schlusswort
Eigentlich ganz simpel. Es ist zwar viel Initialrbeit gefordert, aber die Arbeit mit Hibernate ist relativ simpel gehalten, dazu kommt, dass wir rein objektorientiert Arbeiten können, auch mit der Datenbank. In meinem Repo findet ihr noch die restlichen CRUD-Methoden.  
Ich hoffe ich konnte eine gute Einführung geben.