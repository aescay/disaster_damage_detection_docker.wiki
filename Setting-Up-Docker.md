### Step 1: Create a new project folder and navigate to that  
`$ mkdir <proj_name> && cd <proj_name>`

### Step 2: Create a Dockerfile
`$ nano <proj_name>` or `$ vim <proj_name>`  

### Step 3: Setup Dockerfile
See common templates or view my [general template](https://github.com/aescay/disaster_damage_detection_docker/wiki/Common-Dockerfile-Template).  

### Step 4: Build the Docker container
`$ docker build -t <name> .`

---
## Additional setup for high performance computing clusters
### Step 5: Upload to Github

### Step 6: Create an Automated Build from your Github repo on [Docker Hub](https://hub.docker.com)