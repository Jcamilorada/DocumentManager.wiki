DocumentManager Backend
=======================
This project is created using spring boot technology. The "DocumentManager" backend module is mainly rest services.

The Java **Develop** is used using Domain Driven Development. The main idea is that domain layers represent business scenarios. 
The Application contains tree main layers.

1. **Rest Services** Send and receive data front ui side or external server.
2. **Presistence Mongo** Interact with Mongo db data.
3. **Presistence Git** Interact with git repository accessing files information, commits or general repository data.
4. **Domain** Interact with persistence beans in order to complete user scenarios. ie get documents by user name.

### Test Rest Services.
The rest services generate the information for documents stores (commited) on test_repository on the root folder of the project.  **before** test the rest services first configure the folder path. this property that store this information is repository.path in **DocumentManager\java\src\main\resources** folder.


To run the project
------------------

    1 Using maven and java command line.
        a. mvn clean package on main project (the one with pom.xml)
        b. java -jar /target/generated jar

    2 Using maven
        a. mvn spring-boot:run

Technical Information
---------------------
* [Spring Boot.](http://projects.spring.io/spring-boot/) For self hosting application.
* [Spring MVC.](http://docs.spring.io/spring/docs/current/spring-framework-reference/html/mvc.html) For handle Json request. 
* [Spring data Jpa.](http://projects.spring.io/spring-data-jpa/) For data access.

Before Run the Project
----------------------
Install [Maven](http://maven.apache.org/download.cgi) For the dependency management.

Maven on Unix based systems.
----------------------------
    export M2_HOME=/home/juan/Applications/apache-maven-3.2.3
    export M2=$M2_HOME/bin
    export PATH=$M2:$PATH

___
Getting Started
===============
How to create the project on IntelliJ IDEA
------------------------------------------

    1 On Idea main menu.
        a. Import project. Select the folder that contain the pom.xml file.
        b. Choose maven as project type.
        c. Enabled automatically download sources and documentation (Is really useful).
    2. To run/debug the project run Application on configuration package.

Setting the Copyright notice on IntelliJ IDEA
---------------------------------------------
Go to File > Settings. Then Go to Editor > Copyright > Copyright Profiles
Here you need to click the + button and create a new Profile, name it "GNU GPL v3" (without the marks) now, add the following text on the Copyright text field box:

    $file.fileName is part of Document Manager (c) $today.year.
    
    Document Manager is free software: you can redistribute it and/or modify
    it under the terms of the GNU General Public License as published by
    the Free Software Foundation, either version 3 of the License, or
    (at your option) any later version.
    
    Document Manager is distributed in the hope that it will be useful,
    but WITHOUT ANY WARRANTY; without even the implied warranty of
    MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
    GNU General Public License for more details.
Finally, go to Copyright, and select the GNU GPL v3 on the "Default Project Copyright" dropdown.