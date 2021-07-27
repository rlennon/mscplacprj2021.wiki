Authors: Sharon, Sunoj

# Dockerrizing the Application

This document contains information regarding the process of Dockerizing the application, run the application locally, 
and publishing the Docker image in Private DockerHub Repository.

## Dockerization

It uses a multi-step process to Dockerize the application for reasons such as no particular information regarding the type of the application and tools involved.
The Dockerfile contains in the root directory works for Java with Maven build.

### Step-1

  Uses the src folder and pom.xml file presents in the repository to build an image of the package.

### Step-2

  Copies the above build image to the working directory and run the command in CMD.

## Run The Dockerized Image Locally

* docker build -t app . 
* docker images
* docker run -i app

## Note: 

1. for linux systems, it may require to use (sudo docker build -t app .).
2. replace app with placementproject for running the java app for this project.

### Explanation of the Commands

1. docker build -t app . (build an application named app in the current directory, -t specifies the image tag with a default value 'latest')
2. docker images (display all images in the local docker engine)
3. docker run -i app (run the application in an interactive mode: STDIN remains attached to the terminal)

