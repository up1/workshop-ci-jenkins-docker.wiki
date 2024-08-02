# Deploy with Jenkins
* https://plugins.jenkins.io/publish-over-ssh/
* https://plugins.jenkins.io/ssh-steps/

## SSH Pipeline Steps
```
pipeline {
    agent any

    stages {
        stage('Hello') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'uat-server', passwordVariable: 'PASS', usernameVariable: 'USER')]) {
                    script {
                        def remote = [:]
                        remote.name = USER
                        remote.host = '178.128.55.156'
                        remote.user = USER
                        remote.password = 'xitgmLwmp12q'
                        remote.allowAnyHosts = true
                        sshCommand remote: remote, command: "touch somkiat_pipeline.txt"
                    }
                }
                
            }
        }
    }
}

```

## Script to delete all jobs
```
import jenkins.model.Jenkins
import hudson.model.Job

for (job in Jenkins.instance.items) {
  println job.name
  job.delete()
}
```
