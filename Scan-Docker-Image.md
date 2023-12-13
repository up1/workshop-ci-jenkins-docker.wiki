# Scan Docker Image
* [Trivy](https://github.com/aquasecurity/trivy)
* [Docker Scout](https://docs.docker.com/scout/)

## Working with Trivy
```
$docker run --rm  aquasec/trivy -q image --abort-on-container-exit --severity CRITICAL --light node
```

## Working with Docker Scout
```
$docker login

$docker scout cves somkiat/frontend
```