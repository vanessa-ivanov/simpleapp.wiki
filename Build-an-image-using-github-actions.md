# Build an image using github actions

## Create Dockerfile
1. Go to your repository on github and create new file and name it Dockerfile
2. Add the following code
```
FROM openjdk:17
EXPOSE 8080
WORKDIR /SimpleApp
COPY *.jar spring-boot-starter-parent.jar
ENTRYPOINT ["java", "-jar", "spring-boot-starter-parent.jar"]
```
### Explanation
* FROM: Creates a new image from base image (in this case openjdk:17)
* EXPOSE: The Port on which the application is listening
* WORKDIR: Your working directory
* COPY: Copys the jar file to spring-boot-starter-parent.jar
* ENTRYPOINT: In order to specify default executable
* (The Instructions musst be written in capital letters)

## Create Workflow in order to build your projekt
1. Go to your repository in github then go to Actions.
2. Choose Java with Maven this should build your java application and create a jar file
   ```
   name: Build java with Maven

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
   ```
### Explanation
* **name:** here you can name your workflow
* **on:** defines when your workflow gets triggered in our case on push
* **jobs:** what needs to be done
* **build:** compiles and prepares software artifacts (necessary files to deploy and run the software application)
* **runs-on:** runs on latest available version of Ubuntu****
* **actions/checkout@v4:** checks out repository

## Create a workflow in order to build and publish your image
1. Go to your repository in github then go to Actions.
2. Go to "set up a workflow yourself"
```
name: Docker

on:
  schedule:
    - cron: '25 9 * * *'
  push:
    branches: [ "main" ]
    # Publish semver tags as releases.
    tags: [ 'v*.*.*' ]
  pull_request:
    branches: [ "main" ]

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}


jobs:
  build-an-push-image:

    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
      attestations: write
      id-token: write

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Log in to the Container registry
        uses: docker/login-action@65b78e6e13532edd9afa3aa52ac7964289d1a9c1
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Extract metadata (tags, labels) for Docker
        id: meta
        uses: docker/metadata-action@9ec57ed1fcdbf14dcef7dfbe97b2010124a938b7
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}

      - name: Build and push Docker image
        id: push
        uses: docker/build-push-action@f2a1d5e99d037542a71f64918e516c093c6f3fc4
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}

      - name: Generate artifact attestation
        uses: actions/attest-build-provenance@v1
        with:
          subject-name: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME}}
          subject-digest: ${{ steps.push.outputs.digest }}
          push-to-registry: true
```
### Explanation
* **env:** defines custom environment variables for the workflow. They are needed for the Container registry domain and the Docker image name that gets build in this workflow
* **permissions:** Sets permissions on granted to the GITHUB_TOKEN (a GitHub Actions secret) for the actions in this job
* **Log in to the Container registry:** In this step the _docker/login-action_ is used to log in to the Container registry using the account and password that publishes the packages
* **Extract metadata (tags, labels) for Docker:** Uses _docker/metadata-action_ to extract tags and labels that will be needed to the specified image. 
* **Build and push Docker image:** This step uses the _docker/build-push-action_ to create your image, according to the dockerfile in your repository. When it succeds the image gets pushed into GitHub Packages
* **Generate artifact attestation:** Here an artifact attestation gets generated for the image. Which helps to keep track of everything and make sure it is safe when the image is build or stored.

## Summary 
After completing the steps mentioned, you should be able to see the package. Just go to your profile then click on packages.



