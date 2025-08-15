## 1. Install Jenkins on Ubuntu

**Update Debian compatible operating systems**
```
curl -fsSL https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key | sudo tee \
  /usr/share/keyrings/jenkins-keyring.asc > /dev/null

echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] \
  https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null
```

**Install Jenkins**
```
sudo apt update
apt install openjdk-17-jdk-headless
sudo apt install jenkins
```

**Start service**
```
sudo systemctl start jenkins.service
sudo systemctl status jenkins
```

**Enable firewall**
```
sudo ufw allow 8080
sudo ufw allow OpenSSH
sudo ufw enable
sudo ufw status
```

### Change port=80

Edit
```
$systemctl edit jenkins

[Service]
Environment="JENKINS_PORT=80"
AmbientCapabilities=CAP_NET_BIND_SERVICE
```

Restart service
```
sudo systemctl restart jenkins.service
sudo systemctl status jenkins
```


## 2. Install NodeJS

```
$curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.1/install.sh | bash
$source ~/.bashrc
$nvm list-remote
$nvm install v20.9.0
$node -v
```

## 3. Install [Harbor](https://goharbor.io/)
* Image registry server

```
sudo apt update && sudo apt -y full-upgrade
sudo apt install apt-transport-https ca-certificates curl software-properties-common vim git
```

Install Harbor
```
curl -s https://api.github.com/repos/goharbor/harbor/releases/latest | grep browser_download_url | cut -d '"' -f 4 | grep '\.tgz$' | wget -i -
tar zxvf harbor-offline-installer-v*.tgz
cd harbor
cp harbor.yml.tmpl harbor.yml

snap install docker

sudo ./install.sh

docker ps
```


Add registry server to Docker client

Edit file `/etc/docker/daemon.json`
```
{
    "insecure-registries" : ["server ip/domain name", "0.0.0.0"]
}
```

Try to restart docker
```
$sudo systemctl restart docker
```

Login to harbor
```
$docker login <url of server>
```

Push image to server
```
$docker image tag somkiat/frontend:1.0 143.198.219.82/library/frontend:1.0
$docker push 143.198.219.82/library/frontend:1.0
```


References
* https://computingforgeeks.com/install-harbor-image-registry-on-ubuntu/?expand_article=1
* https://computingforgeeks.com/install-docker-ce-on-linux-systems/

## 4. Install [SonarQube](https://www.sonarsource.com/products/sonarqube/)
* [SonarQube server](https://www.sonarsource.com/products/sonarqube/downloads/)
* [Sonar scanner](https://docs.sonarsource.com/sonarqube/latest/analyzing-source-code/scanners/sonarscanner/)

### Install SonarQube server
* [Docker image](https://hub.docker.com/_/sonarqube)
```
$sysctl -w vm.max_map_count=524288
$sysctl -w fs.file-max=131072
$ulimit -n 131072
$ulimit -u 8192

$docker container run -d -p 9000:9000 sonarqube:community
```

## Config with java project

File `sonar-project.properties`
```
sonar.projectKey=demo
sonar.projectName=demo
sonar.projectVersion=1.0

sonar.sources=src
sonar.java.source=src/main/java
sonar.java.binaries=build/classes
sonar.language=java
sonar.sourceEncoding=UTF-8

sonar.junit.reportPaths=build/test-results
sonar.token=sqa_6f68be0a6691dcd789d95cf4546b29a181c01ffb
sonar.login=admin
sonar.password=xitgmLwmp
```