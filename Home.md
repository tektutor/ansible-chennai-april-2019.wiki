**Frequently used Docker commands**<br>
You can install Docker latest version on Ubuntu with the below commands

**Installing docker in Ubuntu**<br>
sudo apt-get update<br>
sudo apt-get install apt-transport-https ca-certificates curl gnupg-agent software-properties-common<br>
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -<br>
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"<br>
sudo apt-get update<br>
sudo apt-get install docker-ce<br>
You can install Docker latest version on CentOS with the below commands<br>

**Installing docker in CentOS**<br>
sudo yum install -y yum-utils device-mapper-persistent-data lvm2<br>
sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo<br>
sudo yum install docker-ce<br>

**Listing docker images**<br>
docker images

**Deleting a docker image**<br>
docker rmi ubuntu

**Pulling/Downloading a docker image from hub.docker.com docker remote registry**<br>
docker pull hello-world

**Creating a new container in the foreground mode**<br>
docker run -it --name ubuntu1 --hostname ubuntu1 ubuntu /bin/bash

**Creating a new container in the background/daemon mode**<br>
docker run -dit --name ubuntu1 --hostname ubuntu1 ubuntu /bin/bash

**Listing only currently running containers**<br>
docker ps

**Listing only currently running container ids**<br>
docker ps -q

**Listing all containers including the exited ones**<br>
docker ps -a

**Listing all container ids including the exited ones**<br>
docker ps -aq

**Finding the IP adress of a container**<br>
docker inspect ubuntu1 | grep IPA<br>
docker inspect -f {{.NetworkSettings.IPAddress}} ubuntu1<br>

**Building a docker image from a Dockerfile**<br>
docker build -t tektutor/ansible-ubuntu .

**Deleting a currently running container graciously**<br>
docker stop ubuntu1 && docker rm ubuntu1

**Deleting multiple containers graciously**<br>
docker stop $(docker ps -q) && docker rm $(docker ps -aq)

**Deleting an image**<br>
docker rmi hello-world