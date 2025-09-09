# Dependency Tracking
* https://dependencytrack.org/


## 1. Install Dependency Track Server
* Required RAM 8+GB
```
$curl -LO https://dependencytrack.org/docker-compose.yml
$docker compose up -d
```

Login to server
* http://localhost:8080/
  * username=admin
  * password=admin

## 2. Create CycloneDX Software Bill of Materials (SBOM) from Node.js NPM projects.
* [cyclonedx-node-npm](https://github.com/CycloneDX/cyclonedx-node-npm)

```
$npm install --global @cyclonedx/cyclonedx-npm
```

Generate SBOM for backend
```
$cd backend
$cyclonedx-npm -o result.json
```

## 3. Upload SBOM file to [Dependency Track Server API](https://docs.dependencytrack.org/usage/cicd/)

### 3.1 Step to get API Keys
* Home -> Administrator -> Access management -> Teams -> Automation

### 3.2 Send data to API
```
$curl -X "POST" "http://146.190.110.248:8081/api/v1/bom" \
     -H 'Content-Type: multipart/form-data' \
     -H "X-Api-Key: your-key" \
     -F "autoCreate=true" \
     -F "projectName=demo" \
     -F "bom=@result.json"
```
