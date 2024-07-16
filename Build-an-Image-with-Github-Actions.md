**This is a tutorial on how to create a workflow that builds an image for a springboot application and pushes it into Github Packages.**  
  
**What you need:**
* git repository
* java springboot application
***
## Create your workflow
1. Go to your repostitory on github.
2. Then click on Actions -> set up your own workflow
  
**This is the workflow we created:**  
```
name: Build java with Maven

on:
  push:
    branches: [ "main" ]
  pull_request:
    branches: [ "main" ]

env: 
  REGISTRY: ghcr.io
  
jobs:

  build:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write

    steps:
    - uses: actions/checkout@v4
    - name: Set up JDK 22
      uses: actions/setup-java@v3
      with:
        java-version: '22'
        distribution: 'temurin'
        server-id: github 
        settings-path: ${{ github.workspace }}
    - name: Build with Maven
      run:  mvn spring-boot:build-image -Dspring-boot.build-image.imageName=${{ env.REGISTRY }}/vanessa-ivanov/simpleapp

    - name: Log in to the Container registry
      uses: docker/login-action@65b78e6e13532edd9afa3aa52ac7964289d1a9c1
      with:
        registry: ${{ env.REGISTRY }}
        username: ${{ github.actor }}
        password: ${{ secrets.GITHUB_TOKEN }}  

    - name: Push Docker Image
      run: |
        docker push ${{ env.REGISTRY }}/vanessa-ivanov/simpleapp
  
```  
### **Let's break it down**    
##### name  
```name: Build java with Maven```  
This defines the name of your workflow so choose sth that describes what your workflow does.  
##### on  
```
on:
  push:
    branches: [ "main" ]
  pull_request:
    branches: [ "main" ]
```
Here you can write when your workflow should get triggered. In this case on push or when a pull request is done.  
##### env
```
env: 
  REGISTRY: ghcr.io
```  
env stands for environment variable and in this case REGISTRY is set to ghcr.io. This means that the container image should be pulled from the GitHub Container Registry. (a servies that manages and distributes images)  
##### jobs  
Defines a collection of jobs/tasks that need to be executed during the workflow. Each job specifies a series of steps or tasks to be performed in a specified environment.  
##### build  
```
build:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
```  
It defines a build job that runs on ubuntu-latest. It specifies certain permissions, in our case permissions where contents are allowed to be read, and packages are permitted to be written.    
##### steps  
Specifies the steps that need to be done in order to complete the job.  
##### name  
It indicates the name or label of a task or step.  
###### check out repository
```- uses: actions/checkout@v4```   
In this step it fetches the repository's source code and makes it available for subsequent steps in the workflow.  
###### set up JDK
```
- name: Set up JDK 22
      uses: actions/setup-java@v3
      with:
        java-version: '22'
        distribution: 'temurin'
        server-id: github 
        settings-path: ${{ github.workspace }}
```  
It configures the Java Development Kit (JDK) version 22 from the Temurin distribution, setting the server ID as github and specifying the settings path as the github workspace directory.
###### Build the image  
```
- name: Build with Maven
      run:  mvn spring-boot:build-image -Dspring-boot.build-image.imageName=${{ env.REGISTRY }}/vanessa-ivanov/simpleapp
```  
This step executes a Maven command (mvn spring-boot:build-image) to build a Spring Boot application image and it specifies the Docker image name by using an environment variable (${{ env.REGISTRY }}/vanessa-ivanov/simpleapp).  
###### Log in to Container registry  
```
- name: Log in to the Container registry
      uses: docker/login-action@65b78e6e13532edd9afa3aa52ac7964289d1a9c1
      with:
        registry: ${{ env.REGISTRY }}
        username: ${{ github.actor }}
        password: ${{ secrets.GITHUB_TOKEN }} 
```  
It logs into the container registry specified by the REGISTRY environment variable (${{ env.REGISTRY }}), using the GitHub Actions actor's username (${{ github.actor }}) and the GITHUB_TOKEN secret for authentication. It is typically used to authenticate and authorize access to push Docker images to the specified registry.  
###### Push the Docker Image  
```
- name: Push Docker Image
      run: |
        docker push ${{ env.REGISTRY }}/vanessa-ivanov/simpleapp
```  
It uses the Docker CLI command docker push to push the image tagged as ${{ env.REGISTRY }}/vanessa-ivanov/simpleapp to the registry specified in the REGISTRY environment variable (ghcr.io).   

***
## View your Package
Go to your Github account and click on Packages, in there you should find the Package with the image we build in the previous guide.

***

## Find out more  
Github Actions: https://docs.github.com/en/actions  
Containers and VMs: https://www.freecodecamp.org/news/a-beginner-friendly-introduction-to-containers-vms-and-docker-79a9e3e119b




