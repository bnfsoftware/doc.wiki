# Setup

    sudo apt update
    sudo apt install apt-transport-https ca-certificates curl software-properties-common
    curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
    sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu bionic stable"
    sudo apt update
    apt-cache policy docker-ce
    sudo apt install docker-ce

## Check status

   sudo systemctl status docker


## Create access token on Docker Hub

    sudo docker login --username bnfsoftware

## Pull image

    sudo docker pull bnfsoftware/XXXX:XXXX

## Create container

    sudo docker run --restart=always -d IMAGE_NAME

## Update image script sh

run with sudo

```
#!/bin/sh

docker pull bnfsoftware/PROJECT_NAME:TAG
docker kill $(docker ps -q)
docker rm $(docker ps -a -q)
docker run --name PROJECT_NAME -d -p 8081:8080 --restart=always --env SQLALCHEMY_DATABASE_URI=XXXXXX -v “/home/data:/private --env GUNICORN_WORKERS=5 bnfsoftware/PROJECT_NAME:TAG

```