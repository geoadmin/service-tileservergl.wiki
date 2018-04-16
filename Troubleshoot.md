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
HOW TO RESOLVE: Initialize the submodule using `ERROR: Cannot locate specified Dockerfile: Dockerfile`
  