# Build an image using github actions
### Create Workflow
1. Go to your repository in github then go to Actions.
2. Choose "Docker image" and click on configure
![image](https://github.com/vanessa-ivanov/SimpleApp/assets/174342544/4e135c46-6398-42a4-8f11-7f866c7b4dfd)
3. Commit changes

### Create a JAR file
1. In InteliJ IDEA go to File -> Project Structure and click Artifacts
2. Under Output Layout click ont the + -> JAR -> From modules with dependencies...

![image](https://github.com/vanessa-ivanov/SimpleApp/assets/174342544/d7ae5aae-33c3-40bc-a83d-6f47ab9f9bc7)

3. In the dialog that opens, click on main class then locate and add the file, click OK.

![image](https://github.com/vanessa-ivanov/SimpleApp/assets/174342544/7a70cf8d-f37e-4992-92db-e877b448fb44)

4. Back in the main menu -> Build -> Build Artifacts. Select .jar and click on build

![image](https://github.com/vanessa-ivanov/SimpleApp/assets/174342544/38b45acf-16a2-4163-9400-5db34cfb6d81)

### Create Dockerfile
1. Go to your repository on github and create new file and name it Dockerfile
2. Add the following code
```
FROM openjdk:17
EXPOSE 8080
WORKDIR /SimpleApp
ADD out/artifacts/simpleApp_jar/simpleApp.jar /simpleApp.jar
ENTRYPOINT ["java", "-jar", "/simpleApp.jar"]
```
**Explanation**
* FROM: Creates a new image from base image (in this case openjdk:17)
* EXPOSE: The Port on which the application is listening
* WORKDIR: Your working directory
* ADD: You can add local or remote files/ directories (simpleApp.jar)
* ENTRYPOINT: In order to specify default executable
* (The Instructions musst be written in capital letters)
3. Commit your work


