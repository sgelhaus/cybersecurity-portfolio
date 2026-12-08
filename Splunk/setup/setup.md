# Splunk Docker Image on Apple Silicon 

Problem: Splunk Enterprise does not offer an ARM64 build for Apple Silicon computers.

Workaround: The official Splunk docker image supports x86-64 which can be run on Apple Silicon using emulation. 

### Setup
macOS 27.2.1  
Docker Desktop Version 4.100.1  
Engine: 29.9.3  

Docker > Settings > General

Make sure this is checked: Use Rosetta for x86_64/arm64 emulation on Apple Silicon

### Docker Commands

| Command | Purpose |
|---|---|
| docker pull | Downloads an image |
| docker create | Creates a container |
| docker start | Starts a container |
| docker run | Creates and starts container |
| docker stop | Stops a container |
| docker rm | Removes a container |
| docker rmi | Removes an image |
| docker ps | Lists all currently running containers |


### Download the docker image

```
docker pull --platform linux/amd64 splunk/splunk:latest
```

### Instantiate the image as a container

```
docker create \      
  --platform linux/amd64 \
  --name splunk \
  -p 8000:8000 \
  -p 8088:8088 \
  -p 9997:9997 \
  -e SPLUNK_GENERAL_TERMS=--accept-sgt-current-at-splunk-com \
  -e SPLUNK_START_ARGS="--accept-license" \
  -e SPLUNK_PASSWORD='SecretPa$$word1' \
  splunk/splunk:latest
```

| Port | Purpose |
|---|---|
| 8000 | web interface |
| 8088 | HTTP Event Collector receives log (optional) | 
| 9997 | Splunk receiving port for forwarded logs when using universal forwarders (optional) |

Choose a passowrd long and complex enough to meet complexity requirements.

Accept licenses is required to start container.  

This emulation portion command, tells docker to run image using the x86-64 architecture
```
--platform linux/amd64
```

### Run container 

```
docker start splunk
```
View Splunk running by opening web browser to address

http://localhost:8000/

then login with admin / SecretPa$$word1

### Delete a container
```
docker rm -f splunk    
```
