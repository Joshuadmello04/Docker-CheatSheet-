"""Docker Cheat Sheet — Build • Ship • Run

“Works on my machine” ends here.

A clean, exam-safe, lab-tested Docker cheat sheet based strictly on:
- Core Docker commands
- Docker fundamentals
- Real execution flow used in labs & exams


Docker Mental Model
-------------------
Dockerfile  ->  Image  ->  Container
              (Blueprint) (Running Process)

Image      : packaged app + dependencies
Container  : running instance of an image
Docker     : engine that runs Linux processes cleanly


What is Docker
--------------
Docker is a containerization platform that:
- Packages applications with dependencies
- Runs services in isolated containers
- Solves Dev / Test / Prod mismatch

Why Docker?
- Dependency hell
- Long setup times
- Different OS environments

Docker fixes the matrix from hell.


Containers vs Virtual Machines
------------------------------
Virtual Machine:
App + Libs + OS  ->  GBs  ->  Slow boot

Container:
App + Libs  ->  MBs  ->  Fast boot

Containers share the host OS kernel -> lighter & faster.


Image vs Container
------------------
Image      = template / package / plan
Container  = running instance of an image

One image can create multiple containers.


Test Docker Installation
------------------------
docker run hello-world

If this runs, Docker is installed correctly.


Docker Image Commands
---------------------
docker images
docker rmi <IMAGE_ID>

Rule:
You cannot delete an image if a container exists from it.


Docker Container Commands
-------------------------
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
(First 3 characters of ID are enough)


Logs & Inspect
--------------
docker logs josh
docker inspect josh

logs    -> application output
inspect -> IP, mounts, env vars, state


Time-Based Containers
---------------------
docker run ubuntu sleep 20
docker run -d ubuntu sleep 15

Used for testing and background jobs.


Image Tags
----------
docker run redis
docker run redis:4.0

Default tag : latest
Tags        : image versioning


Port Mapping
------------
Host Port : Container Port

docker run -p 80:5000 knagendra0521/simple-webapp
docker run -p 8000:5000 knagendra0521/simple-webapp

Exposes container services to the host.


Volume Mapping (Persistence)
----------------------------
docker run -v /opt/datadir:/var/lib/mysql mysql

Host Directory  <->  Container Directory
Data survives container deletion.


CMD vs ENTRYPOINT
-----------------
CMD:
- Default command
- Can be overridden

FROM ubuntu
CMD ["sleep", "5"]

ENTRYPOINT:
- Fixed command
- Arguments appended

FROM ubuntu
ENTRYPOINT ["sleep"]
CMD ["5"]


Docker Networking
-----------------
Default networks:
bridge (default)
host
none

docker run ubuntu --network=host

User-defined network:
docker network create --driver bridge --subnet 182.18.0.0/16 custom-network

Containers communicate using DNS service names.


Docker Storage Internals
------------------------
/var/lib/docker
 |-- containers
 |-- images
 |-- volumes

Image layers     -> read-only
Container layer  -> read-write (copy-on-write)


Docker Compose (Multi-Container)
--------------------------------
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
- Multi-service apps
- Local development


Docker Swarm (Orchestration)
----------------------------
docker swarm init
docker swarm join --token <token>
docker service create --replicas=3 my-web-server

Swarm handles:
- Scaling
- Load balancing
- High availability


Final Truth
-----------
Images don’t run. Containers do.
Containers are cattle, not pets.
"""
