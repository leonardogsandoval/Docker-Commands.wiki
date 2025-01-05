## Docker Explained

Docker uses images and containers to allow apps to run anywhere, consistently
**Challenges Docker Addresses**: Docker helps solve issues related to getting code to work properly across multiple machines by using containers to package and run applications consistently.
**How Docker Works**: Docker uses images and containers to create virtual operating system instances, making it easier to deploy applications across different environments.
**Differences from Virtual Machines:** Unlike virtual machines, Docker containers do not emulate hardware and are designed to run a single application at a time, using control groups and namespaces to manage resources and access.

## CONTAINERS RUNTIME

creating a container includes mounting a directory for the container's file system, creating a user namespace, using the chroot command, and assigning the container to a control group.
Differences between container runtimes and container engines: Wwhile runtimes handle the creation and management of containers, engines provide the overall experience, including pulling images from registries and interacting with containers through an API.

### OCI RUNTIMES

The Open Container Initiative (OCI) provides standards for container runtimes, including the Runtime Specification (Runtime Spec). Popular OCI compliant runtimes include runc, crun, and youki.


### CRI RUNTIMES

The Container Runtime Interface (CRI) is used by Kubernetes to avoid dependency on a single container runtime. Popular CRI compliant runtimes include containerd and CRI-O, both of which can use other runtimes like gVisor or kata for creating containers.
The containers runtime does all this automatically,  creating a container, including mounting a directory for the container's file system, creating a user namespace, using the chroot command, and assigning the container to a control group.

### DOCKER ENGINE

Container engines work with container runtimes to manage containers, providing tools and automation, The two popular container engines are Docker Engine and Podman.
Docker CE includes the Docker command-line client, Dockerfile syntax for creating images, and an HTTP REST-based API for communication.Docker Engine uses containerd as its default runtime, but this can be changed.



## WHERE ARE THE FILES FOR DOCKER

Main Directory: Almost all of Docker's data lives in the /var/lib/docker directory. This includes containers, container images, and metadata.
Container Volumes: Container volumes are stored in the /var/lib/docker/overlay directory.
Unix Socket: Docker uses a Unix socket for communication, which is located at /var/run/docker.sock.
Configuration File: Docker's configuration and properties, such as HTTP proxies and runtime configuration, are stored in /etc/docker/daemon.json. This file might not exist initially but is checked by the Docker engine every time it runs.



## CONTAINER IMAGES

**Containers and Images:**Container images act as "file systems" for containers packaged on single file, similar to virtual discs in virtual machines. when the container Runtime creates a container it extracts the files and directory from the image and puts them into a folder and tells the container that it is its root directory.

**Structure of Container Images**: Container images are typically compressed tar files containing one or more layers. Each layer is a compressed archive that contributes to the container's file system.

**Manifest and Configuration:** Each image includes a manifest file that provides information about the image and its layers. This manifest guides the container runtime on how to extract layers and configure the container.

we can inspect the content of a Image with tar command

tar -t -f hello-world.tar.gz

and we can read the manifest.json inside the image, the -O only print the file, without extracting it to the disk


tar -x -O -f ./hello-world.tar.gz manifest.json | jq .

we can also inspect the layers.tar
vagrant@docker1:~/Ex_Files_Docker_EssT/Exercise Files/03_02_before$ tar -x -O -f ./hello-world.tar.gz 7b473dec0fa9e1cd2ffeb04ca39b125972ca0927000ccd033404674671768b8a/layer.tar | tar -t -f -

this command will extract the tar file to the screen only, and then will list the content of the layer.tar showing the files that the image will be used when mounted.


## STORAGE DRIVERS
container runtime can create as many containers as we want without decompresing the same image everytime, we can point fake root directories within containers that consume same images to the same directory. since container images can share layers between each other runtimes can put every single layer into a directory and then mix them together into a single directory for a container, Runtimes do this using storage drivers.

Storage drives define how layers are stored on disk and represented to containers, they are responsible of decompressing layers into a directory structure and presenting them as a fake root directory. overlay2 is an example of a storage driver.

## DEBUG LOG FOR DOCKER
check first if the file exists and wheter it is empty or not.
sh -c 'echo "{\"debug\": true}" >> /etc/docker/daemon.json'


we can check the /var/log/docker.log  or in the journalctl log for docker



## DOCKERFILES
## Create a Docker Image

1: create a docker file name DockerFile
Inside select the base image, every container must be based on aOS or another image created before based on a OS, could be OS- Ubuntu. All Docker files must start with a FROM instruction.

FROM $image      example: FROM ubuntu
FROM $image:$tag    example: FROM ubuntu:kinetic
FROM $image AS $alias example: FROM ubuntu AS base



update the base OS and install dependencies
Install python dependencies and then copy the Source Code to the containers

COPY can copy a file to a dest Folder in the container image, or a entire folder to a folder in the container image, or a file to a file in the container image.

in the COPY command, ? and * are allowed, for example  COPY .songs/song-?.mp3 /songs  , this will replace single character with the question mark. an example of the wildcard * usages is: COPY .songs/song*.mp3 /songs, this will copy all the songs that start with song, independent of the amount of characters that complete the file name.

then run the application as EntryPoint, which is a Command that will run when the image is installed as a container


FROM Ubuntu
RUN apt-get update && apt-get -y install python
RUN pip install flask flask-mysql
COPY . /opt/source-code
ENTRYPOINT FLASK_APP=/opt/source-code/app.py flask run


them we can build the image with that DockerFile
docker build . -f DockerFile -t /home/my-app

When the docker build command is executed, every line of the DockerFile is a layer inside the container, and each layer adds software to the container increasing the disk space it will use, The amount of space the image is using can be checked with the command:
> Docker history <imagename>

Welcome to the Docker-Commands wiki!

docker run ubuntu:latest cat /etc/release*  >> this will execute the catcommand when the container is running

Docker run -d ubuntu:latest sleep 1500  >>> to run a container in detach mode, from the image ubuntu, and make it sleep 1500 secs



docker ps  >>> to check the running containers

**docker stop <Container ID>**  >> Stop the container

**Docker inspect <Container ID>**  >>> You can check details of the running container, E.g the IP Address of the container

docker run -p8080:8080 -v /root/my-jenkins-data:/var/jenkis_home jenkins >>>>  this will install jenkins and will map a volume from host to the container







