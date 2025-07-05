**Git**
_Git is a distributed version control system used to track changes in source code during software development. It allows multiple developers to work on a project simultaneously, manage code history, and collaborate efficiently._

**GitHub**
_GitHub is a cloud based platform that hosts Git repositories and provides tool for collaboration, version control, and project management. It supports features like pull request, issues , and GitHub actions for CI/CD._

**Docker**
_Docker is platform that enables developers to package applications into containers-lightweight, portable, and self-sufficient units that include everything needed to run the application (code, runtime, libraries, etc)._

**Virtualization**
_Virtualization is process of creating virtual instances of computing resources, such as operating system, server, or storage, on a single physical hardware system using a hypervisor._

**Container**
 _A container is a lightweight, portable, and isolated environment that runs a piece of software and all its dependencies. Unlike virtual machines, containers share the host OS kernel, making them faster and more resources efficient._

****Hypervisor ****
 _A hypervisor (also called a virtual Machine  Monitor or VM) is a software layer that enables the creation and management of virtual machines (VMS) by allocating physical resources to each VM._



_docker container run -d --name nginx-1 -p 80:80 nginx_
_docker container ls _
_docker swarm init --advertise-addr=192.168.0.13_


_docker swarm join --token_
_SWMTKN-1-621hdy7u66x8ls8nnvq45ce7hv665sdntyr5mhv6psw7tb2tt-626ezmw64lrg04hr67cgoqjk0 192.168.0.13:2377_

_ssh-keygen_

_**After creating Swarm:**_

docker network create --driver overlay vote 

docker network ls

docker node ls

docker service create --network vote --name voteapp --replicas 6 -p 8080:80 docker/example-voting-app-vote


docker service ls 

docker service ps voteapp 



docker run --name supergrok -d jpetazzo/supergrok 


docker logs supergrok



docker service create --name redis --network vote redis 

docker service ls




