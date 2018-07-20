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

### Restart Container  
`$ docker start -ia <container_name>`  


