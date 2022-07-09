# Docker /CLI Commands:

## DOCKER PULL:

Will be used to download the image from docker hub to local

Command: docker pull :version

## DOCKER IMAGE:

Useful to see the images that are available locally

Command: docker images

## DOCKER RUN: 

Useful for the running containers from an image.

--Normal mode  :  attached mode

Command: docker run image-name:version   

--detach mode:  #helps to run the container in background and return cursor to CLI

Command: docker run -d image-name:version   

## DOCKER PS: 

list running containers information

Command: docker ps


## DOCKER STOP: 

Useful for stopping the containers with container ID

command:  docker stop container-id
