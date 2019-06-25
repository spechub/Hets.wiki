_Status 12.06.2019_

__Disclaimer:__ the used Docker files are __not__ merged into the master branch yet, they can be found on the 1867-dockerfile branch.

-------

There are two options to use the Hets Docker Container:
1. Use a standalone Hets Docker Container, this is just the hets-server executable running in a Docker environment
2. Use a Hets Docker Container with a PostgreSQL database running aswell

For both options Docker CE (Community Edition) must be installed on your system, please follow the instructions for your operating system: https://docs.docker.com/install/

## 1. Hets standalone container
To use Hets as a standalone container you need to pull the container from [Docker hub](https://hub.docker.com/r/spechub2/hets) first:
```
docker pull spechub2/hets
```
### Starting the container
To start the container execute the following commands.

First create a directory called `hets_data` in your current working directory otherwise starting the container will fail:
```
mkdir hets_data
```
Starting the container creates a bind mount to _hets\_data_ in your current working directory.

Execute the following command to start the container:
```
docker run -d \
-p 8000:8000 \
--mount type=bind,source=$PWD/hets_data,target=/data/ \
--name="hets_docker_container" \
--rm \
spechub2/hets:latest
```
(Actually, you can replace `$PWD/hets_data` with any folder of your convenience.)

Hets is now running as a server with port 8000 exposed to the host. [REST calls](https://github.com/spechub/Hets/wiki/RESTful-Interface) are now possible.

A graphical user interface (GUI) is reachable in your browser under the address: http://localhost:8000

### Stopping the container

To shutdown the container run:
```
docker stop hets_docker_container
```

## 2. Hets container with a PostgreSQL database
__Note__: this part is not finished yet!

To use this variant of Hets you need to install _docker-compose_ on your system, please follow the installation instructions for your operating system: https://docs.docker.com/compose/install/

### Starting the containers
_Tested on commit 9db5d1c6a, branch 1867-dockerfile_

To start the containers, the containers must be built, normally this is possible directly via the Hets Dockerfile, the Hets container can also be built as a standalone. For postgres the Postgres 11.2-alpine image of Docker Hub is used.

To start both containers, docker-compose is used in the Hets/Docker folder, `run-docker` can be executed, the script asks if the containers should be built and then starts the containers in detached mode. The Dockerfile in the same directory is used to build the Hets image.

When the containers have been started, hets-server is accessible via port 8000 of the host.

Since there are currently problems with the bind mount, the data in the Postgres Container is not persistent yet.

## Useful commands
* `./run-docker` to start the container with possibly previous build (press 'y')
* `docker ps` to check if the containers are running
* `docker-compose down` to shut down the containers
* `docker exec -it docker_hets_1 bash` for running a bash shell in the Hets container, `docker_hets_1` is the name of the container
* `docker logs [Container name]` for reading STDOUT of a container