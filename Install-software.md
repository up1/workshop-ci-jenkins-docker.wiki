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

## 2. Install NodeJS

```
$curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.1/install.sh | bash
$source ~/.bashrc
$nvm list-remote
$nvm install v20.9.0
$node -v
```

## 3. Install [Habor](https://goharbor.io/)
* Image registry server

```

```