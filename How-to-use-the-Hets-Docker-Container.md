## How to start the Hets Docker Container
_Status 22.05.2019_

__Disclaimer:__ the used Docker files are __not__ merged into the master branch yet, they can be found on the 1867-dockerfile branch.

## Installation
Docker and docker-compose must be installed to operate the Docker Containers for Hets and Postgres:
* To install Docker CE (Community Edition) simply follow the instructions for Ubuntu: https://docs.docker.com/install/linux/docker-ce/ubuntu/.
* To install docker compose follow these instructions: https://docs.docker.com/compose/install/.

## Starting the containers
_Tested on commit 9db5d1c6a, branch 1867-dockerfile_

To start the containers, the containers must be built, normally this is possible directly via the Hets Dockerfile, the Hets container can also be built as a standalone. For postgres the Postgres 11.2-alpine image of Docker Hub is used.

To start both containers, docker-compose is used in the Hets/Docker folder, `run-docker` can be executed, the script asks if the containers should be built and then starts the containers in detached mode. The Dockerfile in the same directory is used to build the Hets image.

When the containers have been started, hets-server is accessible via port 8000 of the host.

Since there are currently problems with the bind mount, the data in the Postgres Container is not persistent yet.

### Useful commands
* `./run-docker` to start the container with possibly previous build (press 'y')
* `docker ps` to check if the containers are running
* `docker-compose down` to shut down the containers
* `docker exec -it docker_hets_1 bash` for running a bash shell in the Hets container, `docker_hets_1` is the name of the container
* `docker logs [Container name]` for reading STDOUT of a container