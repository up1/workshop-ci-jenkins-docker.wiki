# Scan Docker Image
* [Trivy](https://github.com/aquasecurity/trivy)
* [Docker Scout](https://docs.docker.com/scout/)

## Working with Trivy

Docker
```
$docker run --rm  aquasec/trivy -q image --exit-code 1 --severity CRITICAL --light somkiat/backend:1.0
```

CLI
```
$trivy image --severity CRITICAL my_postgres:1.0
$trivy fs --scanners vuln,secret,misconfig  .
```


## Working with Docker Scout
```
$docker login

$docker scout cves somkiat/frontend
```