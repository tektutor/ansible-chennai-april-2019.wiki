**Frequently used Ansible commands**<br>
Installing Ansible in Ubuntu 16.04 or later (64-bit OS)

**Installing Ansible in Ubuntu**<br>
sudo apt-get update<br>
sudo apt-get install software-properties-common<br>
sudo apt-add-repository --yes --update ppa:ansible/ansible<br>
sudo apt-get install ansible<br>

**Installing Ansible in CentOS 7.4+ (64-bit OS)**<br>
sudo yum install -y epel-release<br>
sudo yum install -y ansible<br>
Checking Ansible version<br>
ansible --version<br>

**Building a custom Docker Ubuntu image with necessary Ansible pre-requisites**<br>

You need admin privileges to build a Docker image, hence make sure you are performing the below as root or sudo.

git clone https://github.com/tektutor/ansible-ubuntu.git<br>
cd ansible-ubuntu<br>
ssh-keygen<br>
cp ~/.ssh/id_rsa.pub authorized_keys<br>
docker build -t tektutor/ansible-ubuntu . 

Once the image is built successfully, you should be able to see your custom image with the below command<br>
docker images

**Building a custom Docker CentOS image with necessary Ansible pre-requisites**<br>
git clone https://github.com/tektutor/centos-sshd-passwordless.git<br>
cd centos-sshd-passwordless<br>
ssh-keygen<br>
cp ~/.ssh/id_rsa.pub authorized_keys<br>
docker build -t tektutor/ansible-centos . 

Once the image is built successfully, you should be able to see your custom image with the below command 
docker images

**Running Ansible ad-hoc commands**<br>
ansible -i hosts all -m ping<br>
ansible -i hosts ubuntu1 -m ping<br>
ansible -i hosts all -m shell -a "uptime"<br>
ansible -i hosts all -m shell -a "hostname -i"<br>

**Running an Ansible playbook**<br>
ansible-playbook -i hosts install-nginx.yml

For consulting/training assignments, you can drop an email to jegan@tektutor.org