# Creation of our Bootstrap-Project

## Step 1: Generation

Generated the Project on  https://start.spring.io/

<img width="826" alt="image" src="https://github.com/vanessa-ivanov/SimpleApp/assets/174342475/85045b3f-2c97-4e28-a1a3-7323c978e049">

* Project: Maven
* Language: Java
* Spring Boot: 3.3.1
* Group: com.interns
* Artifact: simpleApp
* Name: simpleApp
* Description: Small project for work
* Package name: com.interns.simpleApp

#### Important! Dependencies: Spring Web

## Step 2: Error Handling (in IntelliJ)

#### Now there is a Folder in the Download folder, take it, extract it, open it with IntelliJ

#### Maybe there is an error saying that you are on an old version, then follow these steps:
File (left upper corner) -> Project Structure -> Modules -> Language level: -> just take one of the newer versions and everything should work fine

#### Maybe there is an error saying: "package org.springframework.boot does not exist", then follow these steps:
Open "pom.xml" -> RIGHT CLICK -> Generate -> Dependency -> search for: "spring-book-starter-web" -> add it -> go on File (upper left corner) -> Invalidate Caches -> Now IntelliJ should restart and everything should work just fine.

## Step 3: Write a Code

Now here lays our main Java file Springboot generated for us: C:\Users\UZY07ZZ\Documents\Projekte\simpleApp\src\main\java\com\interns\simpleApp\SimpleAppApplication.java

At the moment it´s just a small code without a big function or any real purpose:

<img width="700" alt="image" src="https://github.com/vanessa-ivanov/SimpleApp/assets/174342475/238b9ecd-17a5-4f5b-901c-b60d313d015c">

When you run the code a Tomcat webserver starts on port 8080 (not http but looks like it!)

<img width="909" alt="image" src="https://github.com/vanessa-ivanov/SimpleApp/assets/174342475/a49c96dc-01ae-4fea-8d69-6da94c8fe6b0">

To see the current content of the webserver you have to open a browser and search for "localhost:8080/hello" and now you should see a message saying "Hello World!"


You need the "hello" after the "/" in the URL because we specified it here:

<img width="500" alt="image" src="https://github.com/vanessa-ivanov/SimpleApp/assets/174342475/717bda6a-3014-4ad3-94e9-29ae5a6af3cf">

If you search for "localhost:8080/hello?name=`String`" you can change the message to "Hello `String`!" which we specified here:

<img width="500" alt="image" src="https://github.com/vanessa-ivanov/SimpleApp/assets/174342475/d7ab34c3-3d5b-495a-b43f-569d5e7d275c">


## Step 4: Making new plans

Our Java web application is currently in a early testing phase an fullfills (as I mentioned before) no real function. So our next steps contain that we research, learn and experiment so we can make the application grow (so it´s not just java but html, and css too) as well as building and deploying an Image.