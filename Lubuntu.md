On my work laptop I have configured a Lubuntu 19.04 VMWare virtual machine to get past the annoyance of the corporate firewall. This VM then uses an external USB WiFi adapter to connect to a AP created on my phone.

## Initial Install
The fist thing I did was to update all software after the install:
```
sudo apt-get update
sudo apt autoclean
apt dist-upgrade
```

After creating a snapshot the next step is to install the VMWare tools. Since there is a open-vm-tools packages available this is installed:
```
sudo apt-get install open-vm-tools
sudo apt-get install open-vm-tools-desktop
```

## Install Docker
The Docker installation package available in the official Ubuntu repository may not be the latest version. To ensure we get the latest version, we'll install Docker from the official Docker repository. [[ref]](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-18-04) 
```
sudo apt update
sudo apt install apt-transport-https ca-certificates curl software-properties-common

curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu bionic stable"

sudo apt update
apt-cache policy docker-ce
sudo apt install docker-ce
sudo systemctl status docker
```

To make sure you can access and download containers from Docker Hub the following command is used:
```
sudo docker run hello-world
```