"""DOCKER CHEAT SHEET — BUILD • SHIP • RUN
======================================

“Works on my machine” ends here.

A clean, exam-safe, lab-tested Docker cheat sheet based strictly on:
- Core Docker commands
- Docker fundamentals
- Real execution flow used in labs & exams


----------------------------------------------------------------
DOCKER MENTAL MODEL (REMEMBER THIS FIRST)
----------------------------------------------------------------
Dockerfile  →  Image  →  Container
              (Blueprint) (Running Process)

Image      : Packaged application + dependencies
Container  : Running instance of an image
Docker     : Engine that runs Linux processes in isolation

Rule of thumb:
You RUN containers, not images.


----------------------------------------------------------------
WHAT IS DOCKER
----------------------------------------------------------------
Docker is a containerization platform that:
- Packages applications with all dependencies
- Runs each service in isolated containers
- Eliminates Dev / Test / Prod mismatch

Why Docker?
- Dependency hell
- Long setup time
- Different OS environments

Docker fixes the “matrix from hell”.


----------------------------------------------------------------
CONTAINERS VS VIRTUAL MACHINES
----------------------------------------------------------------
Virtual Machine:
App + Libraries + OS  →  GBs  →  Slow boot

Container:
App + Libraries       →  MBs  →  Fast boot

Key difference:
Containers share the host OS kernel → lighter & faster.


----------------------------------------------------------------
IMAGE VS CONTAINER
----------------------------------------------------------------
Image      = Template / Package / Plan
Container  = Running instance of an image

One image can create MANY containers.


----------------------------------------------------------------
TEST DOCKER INSTALLATION
----------------------------------------------------------------
docker run hello-world

If this runs successfully → Docker is installed correctly.


----------------------------------------------------------------
DOCKER IMAGE COMMANDS
----------------------------------------------------------------
docker images
docker rmi <IMAGE_ID>

IMPORTANT RULE:
You CANNOT delete an image if a container exists from it.


----------------------------------------------------------------
DOCKER CONTAINER COMMANDS
----------------------------------------------------------------
List containers:
docker ps
docker ps -a
docker container ls

Create & run containers:
docker create --name=josh -it ubuntu bash
docker run -it ubuntu bash
docker run -it centos:7 bash

Flags:
-i  interactive
-t  terminal
-d  detached (background)

Start / Attach / Stop:
docker start josh
docker attach josh
docker stop josh

Remove containers:
docker rm josh
docker rm <CONTAINER_ID>
docker rm f5f 553 bec
(First 3 characters of the container ID are enough)


----------------------------------------------------------------
LOGS & INSPECTION (DEBUGGING)
----------------------------------------------------------------
docker logs josh
docker inspect josh

logs    → Application output
inspect → IP address, mounts, environment variables, state


----------------------------------------------------------------
TIME-BASED / BACKGROUND CONTAINERS
----------------------------------------------------------------
docker run ubuntu sleep 20
docker run -d ubuntu sleep 15

Used for:
- Testing
- Background jobs
- Short-lived tasks


----------------------------------------------------------------
IMAGE TAGS
----------------------------------------------------------------
docker run redis
docker run redis:4.0

Default tag : latest
Tags        : Image version control


----------------------------------------------------------------
PORT MAPPING
----------------------------------------------------------------
Host Port : Container Port

docker run -p 80:5000 knagendra0521/simple-webapp
docker run -p 8000:5000 knagendra0521/simple-webapp

Purpose:
Expose container services to the host machine.


----------------------------------------------------------------
VOLUME MAPPING (DATA PERSISTENCE)
----------------------------------------------------------------
docker run -v /opt/datadir:/var/lib/mysql mysql

Host Directory  <->  Container Directory

Data survives even if the container is deleted.


----------------------------------------------------------------
CMD VS ENTRYPOINT
----------------------------------------------------------------
CMD:
- Default command
- Can be overridden at runtime

FROM ubuntu
CMD ["sleep", "5"]

ENTRYPOINT:
- Fixed command
- Arguments are appended

FROM ubuntu
ENTRYPOINT ["sleep"]
CMD ["5"]


----------------------------------------------------------------
DOCKER NETWORKING
----------------------------------------------------------------
Default networks:
bridge (default)
host
none

docker run ubuntu --network=host

User-defined network:
docker network create --driver bridge --subnet 182.18.0.0/16 custom-network

Containers communicate using DNS service names.


----------------------------------------------------------------
DOCKER STORAGE INTERNALS
----------------------------------------------------------------
/var/lib/docker
 |-- containers
 |-- images
 |-- volumes

Image layers     → Read-only
Container layer  → Read-write (copy-on-write)


----------------------------------------------------------------
DOCKER COMPOSE (MULTI-CONTAINER APPS)
----------------------------------------------------------------
version: "2"
services:
  web:
    image: knagendra0521/simple-webapp
  database:
    image: mongodb
  messaging:
    image: redis:alpine

docker-compose up
docker-compose down

Used for:
- Multi-service applications
- Local development environments


----------------------------------------------------------------
DOCKER SWARM (ORCHESTRATION)
----------------------------------------------------------------
docker swarm init
docker swarm join --token <token>
docker service create --replicas=3 my-web-server

Swarm handles:
- Scaling
- Load balancing
- High availability


----------------------------------------------------------------
FINAL TRUTH (MEMORISE THIS)
----------------------------------------------------------------
Images don’t run. Containers do.
Containers are cattle, not pets.
"""
