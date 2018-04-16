Put here all errors message you meet buildings service-tileservergl.

# ERROR: Cannot locate specified Dockerfile: Dockerfile
```bash
make dockerrun
export RANCHER_DEPLOY=false && make docker-compose.yml && docker-compose up -d
make[1]: Entering directory '/home/ltteo/GIT/service-tileservergl'
source rc_user && .venv/bin/mako-render --var "rancher_deploy=false" --var "ci=false" --var "image_tag=staging" docker-compose.yml.in > docker-compose.yml
make[1]: Leaving directory '/home/ltteo/GIT/service-tileservergl'
Building tileserver-gl
ERROR: Cannot locate specified Dockerfile: Dockerfile
Makefile:37: recipe for target 'dockerrun' failed
``` 
**How to resolve**: Initialize the submodule using `git submodule init && git submodule update`
  

# ERROR: Service 'tileserver-gl' failed to build: Get https://registry-1.docker.io/v2/: net/http: request canceled while waiting for connection (Client.Timeout exceeded while awaiting headers)

```bash
ltteo@CS005040:~/GIT/service-tileservergl$ make dockerrun   
export RANCHER_DEPLOY=false && make docker-compose.yml && docker-compose up -d
make[1]: Entering directory '/home/ltteo/GIT/service-tileservergl'
source rc_user && .venv/bin/mako-render --var "rancher_deploy=false" --var "ci=false" --var "image_tag=staging" docker-compose.yml.in > docker-compose.yml
make[1]: Leaving directory '/home/ltteo/GIT/service-tileservergl'
Building tileserver-gl
Step 1/11 : FROM node:6-stretch
ERROR: Service 'tileserver-gl' failed to build: Get https://registry-1.docker.io/v2/: net/http: request canceled while waiting for connection (Client.Timeout exceeded while awaiting headers)
Makefile:37: recipe for target 'dockerrun' failed
```
**OS**: Ubuntu of bund

**Reason**: You probably have installed docker with `apt-get install docker`, this command install a very old version of docker.

**How to resolve**: `sudo apt-get remove docker` then `reboot`