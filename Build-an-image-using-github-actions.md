# Build an image using github actions
### Create Workflow
1. Go to your repository in github then go to Actions.
2. Choose Java with Maven this should build your java application and create a jar file
3. Than search for "Docker image" and add it to your workflow, it should look like this
   ```
   name: Docker Image CI

   on:
     push:
       branches: [ "main" ]
     pull_request:
       branches: [ "main" ]

   jobs:

     build:
       runs-on: ubuntu-latest

       steps:
       - uses: actions/checkout@v4
       - name: Set up JDK 22
         uses: actions/setup-java@v3
         with:
           java-version: '22'
           distribution: 'temurin'
           cache: maven
       - name: Build with Maven
         run: mvn clean package
  
     build-image:

       runs-on: ubuntu-latest

       steps:
       - uses: actions/checkout@v4
       - name: Build the Docker image
         run: docker build . --file Dockerfile --tag my-image-name:$(date +%s)
   ```
4. Commit changes

### Create Dockerfile
1. Go to your repository on github and create new file and name it Dockerfile
2. Add the following code
```
FROM openjdk:17
EXPOSE 8080
WORKDIR /SimpleApp
COPY *.jar spring-boot-starter-parent.jar
ENTRYPOINT ["java", "-jar", "spring-boot-starter-parent.jar"]
```
**Explanation**
* FROM: Creates a new image from base image (in this case openjdk:17)
* EXPOSE: The Port on which the application is listening
* WORKDIR: Your working directory
* COPY: Copys the jar file to spring-boot-starter-parent.jar
* ENTRYPOINT: In order to specify default executable
* (The Instructions musst be written in capital letters)
3. Commit your work


