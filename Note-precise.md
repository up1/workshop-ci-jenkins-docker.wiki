## Main pipeline
```
pipeline {
    agent {
        label 'node01'
    }

    stages {
        stage('Code') {
            steps {
                git branch: 'main', url: 'https://github.com/up1/workshop-ci-jenkins-docker.git'
            }
        }
        stage('Build') {
            steps {
                echo 'Hello World'
            }
        }
        stage('Scan code') {
            steps {
                build wait: false, job: 'sonarqube'
            }
        }
        stage('Unit test') {
            steps {
                echo 'Hello World'
            }
        }
        stage('Deploy') {
            steps {
                sh '''docker compose up -d db
                docker compose build backend
                docker compose up -d backend'''
            }
        }
        stage('API testing') {
            steps {
                sh 'docker compose up backend_test --abort-on-container-exit --build'
            }
        }
    }
}

```

## SonarQube pipeline
```
pipeline {
    agent {
        label 'node01'
    }

    stages {
        stage('Code') {
            steps {
                git branch: 'main', url: 'https://github.com/up1/workshop-ci-jenkins-docker.git'
            }
        }
        stage('Scan code') {
            steps {
                sh 'docker compose up sonarscanner_frontend --abort-on-container-exit'
            }
        }
    }
}

```