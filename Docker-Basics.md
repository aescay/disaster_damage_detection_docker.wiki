### Building Image
This builds from an existing folder with a Dockerfile.  
The Docker file must be in the same folder with this setup.  
`$ docker build -t <IMAGE_NAME> .`

### Create Container
`$ docker run [OPTIONS] <IMAGE_NAME> [COMMAND]`  
Options:  
`-d` Detached (run in background)  
`-a` Attach to STDOUT/STDERR  
`-i` Interactive (keep STDIN open)  
`-t` Allocate pseudo-TTY  
`--name [NAME]` Set container name 
  
`-v` Mounting a Data volume  
`$ docker run -v /full/local/path:/mounted_dir`  
OR  
add VOLUME to Dockerfile
  
`-p` Setup port forwarding  
`$ docker run -p 9999:8888`  
OR  
add EXPOSE to Dockerfile  

### Restart Container  
`$ docker start -ia <container_name>`  

### Dockerhub
Login:  
`$ docker login`  
  
Upload:  
`$ docker push <full_image_name>`  
if that crashes try tagging your image first:  
`$ docker tag <image_name> <dockerhub_name>/<image_name>`  
  
Download Image:  
`$ docker pull <full_image_name>`

