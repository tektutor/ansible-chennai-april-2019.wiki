**Installing Ansible in CentOS 7**<br>
sudo yum install -y ansible

**Install Vim Editor, Git & tree utity**<br>
sudo yum install -y vim tree git

**Instructions to install docker-ce in CentOS 7**<br>
sudo yum install -y yum-utils device-mapper-persistent-data lvm2<br>
sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo<br>
sudo yum install docker-ce<br>

**You can check if your Docker is installed properly by checking docker version**<br>
docker --version

**To be able to use docker as a regular non-root user, you may do this**<br>
sudo usermod -aG docker jegan<br>
sudo su jegan

**Starting Docker Engine Service in CentOS**<br>
sudo systemctl enable docker<br>
sudo systemctl start docker

**Downloading/Pulling an image to Local Docker Registry<br>**
docker pull hello-world

**Deleting an unwanted image from Local Docker Registry**<br>
docker rmi hello-world

**Listing docker images<br>**
docker images

**Listing currently running docker containers<br>**
docker ps

**Listing only the container ids of currently running docker containers<br>**
docker ps -q

**Listing all containers including the ones that are exited**<br>
docker ps -a

Listing only the container ids of all containers<br>
docker ps -aq

**Stopping a currently running container**<br>
docker stop ubuntu1
docker stop <container-id>

**Starting a stopped/exited container**<br>
docker start ubuntu1<br
docker start <container-id>

**Removing a container**<br>
docker stop ubuntu1 && docker rm ubuntu1<br>
docker rm -f ubuntu1<br>

**Removing all containers**
docker stop $(docker ps -q) && docker rm $(docker ps -aq)<br>
docker rm -f $(docker ps -aq)

**Listing all default docker networks**<br>
docker network ls

**Creating a new docker network<br>**
docker network create my-network-1

**Creating a new container and connecting to our custom network**<br>
docker run -d --name ubuntu1 --hostname ubuntu1 --network=my-network-1 ubuntu bash

**Finding more details about a particular docker network**<br>
docker network inspect my-network-1