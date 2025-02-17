## Docker Explained

Docker uses images and containers to allow apps to run anywhere, consistently
**Challenges Docker Addresses**: Docker helps solve issues related to getting code to work properly across multiple machines by using containers to package and run applications consistently.
**How Docker Works**: Docker uses images and containers to create virtual operating system instances, making it easier to deploy applications across different environments.
**Differences from Virtual Machines:** Unlike virtual machines, Docker containers do not emulate hardware and are designed to run a single application at a time, using control groups and namespaces to manage resources and access.

## CONTAINERS RUNTIME
 Docker uses namespaces to isolates workspaces for the containers resources like PID, Unix TimeSharing, Network, Mount, Interprocess communication are assigned to the container in Isolated structure, but at the end are related to a Host resource that is only used by the container.
Docker uses Cgroups to establish limits on how much CPU or memory a container can use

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

The Docker Daemon and the Docker Rest API can be in a host and you can connect to it from another Host using the remote option
`docker -H=remote-docker-engine-ip:2375 run nginx`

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

 The RUN command will execute commands in the containers with the rot user by default, no need to add the sudo

then run the application as EntryPoint, which is a Command that will run when the image is installed as a container

ENTRYPOINT and CMD commands are used to run the application when a container is created from the image. 

ENTRYPOINT can be used in two ways, Shell Form and Exec Form, just as equal as in the RUN command.

-SHELL FORM sends everything after ENTRYPOINT to /bin/sh , /bin/sh $command is PID 1n and the app will be  a child of this parent PID, and all the signals like  ctrl+c will be sent to the shell, as well as the arguments passed to container will be passed to the shell

-EXEC FORM first word after entrypoint is the program to be executed and all the following words are provided as arguments, the app will be the PID 1

shell form—For example, ENTRYPOINT node app.js

exec form—For example, ENTRYPOINT ["node","app.js"]


CMD behavior depends on whether an ENTRYPOINT is provided or not, and whether CMD is written in shell or exec form
1. If ENTRYPOINT is not provided, CMD is used to specify the app to run and its arguments, could be in SHELL mode or EXEC Mode , as mentioned above for ENTRYPOINT. but when the argumets are given when running creating the container, in the docker run commannd, these arguments will be sent to the default EntryPoint of the base image as no one was specified in our Dockerfile


2. ENTRYPOINT provided and CMD Provided with default arguments for the app in the Entrypoint 
P.E 
ENTRYPOINT [ "/app/app.sh" ]
CMD [ "--argument" ]

the arguments provided in the CMD can be overrided when creating the container from the image with docker run
if there is an argument that shouldn't be overrided, specify it in the ENTRYPOINT line
P.E 
ENTRYPOINT [ "/app/app.sh", "--argument" ]

3. ENTRYPOINT provided CMD missing, already explained in the ENTRYPOINT section

4. ENTRYPOINT missing CMD missing, everything is inherited from the base image

FROM Ubuntu
RUN apt-get update && apt-get -y install python
RUN pip install flask flask-mysql
COPY . /opt/source-code
ENTRYPOINT FLASK_APP=/opt/source-code/app.py flask run


them we can build the image with that DockerFile
docker build . -f DockerFile -t /home/my-app

## LINUX CAPABILITIES

Linux capabilities are groups of privileges that could be allowed to apps. DOcker containers are created with a minimal set of capabilities enabled by default.
`func DefaultCapabilities() []string {
	return []string{
		"CAP_CHOWN",
		"CAP_DAC_OVERRIDE",
		"CAP_FSETID",
		"CAP_FOWNER",
		"CAP_MKNOD",
		"CAP_NET_RAW",
		"CAP_SETGID",
		"CAP_SETUID",
		"CAP_SETFCAP",
		"CAP_SETPCAP",
		"CAP_NET_BIND_SERVICE",
		"CAP_SYS_CHROOT",
		"CAP_KILL",
		"CAP_AUDIT_WRITE",
	}`
However, we can drop or add capabilities.

`docker run --entrypoint sh --rm alpine -c 'touch /tmp/file && chown 1001:1001 /tmp/file && echo "File permission changed."'`

This command will run with the default capabilities, but if a Drop that capability it wont work

`docker run --entrypoint sh --cap-drop CAP_CHOWN--rm alpine -c 'touch /tmp/file && chown 1001:1001 /tmp/file && echo "File permission changed."'`


we can add capabilities

`docker run --entrypoint sh --cap-add CAP_CHOWN--rm alpine -c 'touch /tmp/file && chown 1001:1001 /tmp/file && echo "File permission changed."'`

`docker run --entrypoint sh --cap-add CAP_CHOWN --cap-drop ALL --rm alpine -c 'touch /tmp/file && chown 1001:1001 /tmp/file && echo "File permission changed."'`

-- Device, give access to devices in the Host
--Privileged, give full access to the resources in the host, this is dangerous and should be handled with strong caution.



When the docker build command is executed, every line of the DockerFile is a layer inside the container, and each layer adds software to the container increasing the disk space it will use, The amount of space the image is using can be checked with the command:
> Docker history <imagename>

## ENVIRONMENT VARIABLES
It is a best practice to move certain tipe of information out of the application code and into  an environment variable.
we can use it with 
`docker run --name webapp-e APP_COLOR=blue webapp`
this will pass this as a environment variable to the container
with
`docker inspect webapp`
we can check the environment variables of a container or also with

`docker exec -it webapp env`



## RESOURCE LIMITS

Docker can restrict the amount of resources a container uses with control groups, Namespaces dictate which resources the Container has access to.

With Docker run we can limit resources also with --cpus or --memory

## Docker Logging
we have these two aditional options in the docker run command or the docker container create
--log-driver  specifies the logging driver to use
--log-opts  Options for the specific logging driver

there are a lot of logs drivers, Docker uses by default the json-file loggin driver
--log-driver none, will disable the logging ehn runnng a container



##Welcome to the Docker-Commands wiki!

docker run ubuntu:latest cat /etc/release*  >> this will execute the catcommand when the container is running

Docker run -d ubuntu:latest sleep 1500  >>> to run a container in detach mode, from the image ubuntu, and make it sleep 1500 secs



docker ps  >>> to check the running containers
## DOCKER NETWORKING
every container unshare the net namespace, this namespace allows the container to have its very own network stack, it s own virtual nic that its isolated from the host.

**Default Bridge Network**: Docker containers use the bridge network driver by default, which connects containers to a virtual bridge network on your machine, allowing them to communicate with each other and the outside world.

**Custom Bridge Networks**: You can create custom bridge networks, and containers can join these networks using the --net option. Custom bridge networks allow for better DNS support

**Network Inspection:** The docker network inspect command provides detailed information about network configurations, such as IP addresses, subnets, and gateways, which helps in managing and troubleshooting network setups.


`docker network ls` this command will list all the docker networks in the host

docker network ls
NETWORK ID     NAME        DRIVER    SCOPE
684837b683e8   bridge      bridge    local
b11c6cf770dc   host        host      local
87ccf7de8ccf   network-b   bridge    local
3acfc55aa5c4   none        null      local


to inspect a network we can use `docker network inspect bridge`

### lab example

`docker network create -it --name contA --entrypoint sh curlimages/curl`
`docker network create -it --name contB --entrypoint sh curlimages/curl`
`docker container start contA` and `docker container start contB`

these pair of commands combined together do exactly the same as docker run, this will create two container in the bridge default network

`docker ps` to list the running containers

to attach to the shell of the containers

`docker attach contA`

Once in the shell, check the IP address of the container should be the same subnet as the docker network inspect bridge shows.
also you can ping the other container cont as both are in the same default bridge network.

to create a custom bridge we can use `docker network create networkA`

to create a container using the new custom bridge

`docker container create -it --name contA --entrypoint sh --net networkA curlimages/curl` and `docker container start contA`


if we want to add this container to a another bridge, like adding a new nic card

`docker container stop contA` and `docker network connect contA networkB` and then `docker container start contA`


to stop and remove the containers
`docker container stop contA contB`
`docker container rm contA contB`

## docker stop <Container ID>**  >> Stop the container

## Exposing ports in the container with docker


### lab example
create both containers


`docker container create -it --name contA --entrypoint sh  curlimages/curl` and `docker container start contA`
`docker container create -it --name contB --entrypoint sh --user root curlimages/curl` and `docker container start contB`

attach to them with docker container attach


then in one container start a TCP server in the port 80 with the netcat command

`nc -l -p 80`

and in the other container telnet should test the first container port 80, that why we create the container with user roor, to be able to install the telnet program

`apk add busybox-extras` to install telnet

then `telnet 172.17.0.2:80`

as both containers are in the same bridge this will work, but if we change one of the container to a different bridge this wont work, we could add bot containers to the same network bridge, bu if we only want to have that port available to other containers in different bridges, we could map the port 80 to a port in the host by publishing it







**Docker inspect <Container ID>**  >>> You can check details of the running container, E.g the IP Address of the container

docker run -p8080:8080 -v /root/my-jenkins-data:/var/jenkis_home jenkins >>>>  this will install jenkins and will map a volume from host to the container


`docker container create -it --name contA  --entrypoint sh  --publish 8080:80 curlimages/curl`

this will make the service in the container's port 80 available at the bridge network gateway IP address at port 8080

so in the container we test it with

`telnet 172.18.0.1 8080` the gateway 172.18.0.1 IP address was taken from the IP route table in the destination container, but also can be seen in the host machine, that is the IP address of the docker bridge


4: br-87ccf7de8ccf: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default
    link/ether 02:42:a0:42:c0:2d brd ff:ff:ff:ff:ff:ff
    inet **172.18.0.1/16** brd 172.18.255.255 scope global br-87ccf7de8ccf
       valid_lft forever preferred_lft forever
5: docker0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state DOWN group default
    link/ether 02:42:ed:55:18:39 brd ff:ff:ff:ff:ff:ff
    inet **172.17.0.1/16** brd 172.17.255.255 scope global docker0
       valid_lft forever preferred_lft forever

this means we can reach the container with the exposed port from the host machine

telnet 172.18.0.1 8080
or
telnet localhost 8080


## Host Mode Networking: This allows containers to share the same networking stack as the host, avoiding the overhead of virtual network adapters and IP tables used by bridge networking.
Performance and Port Access: Host mode networking is typically faster and allows containers to access the host's ports directly, which is beneficial for applications needing multiple ports or those sensitive to network access translation (NAT).

when running the container we can use the --net=host, if the -i is not given, the container will exits immediately, 
docker run --rm --net=host -i --entrypoint nc  curlimages/curl -l -p 8080

is the same if we run it with a terminal with -t
docker run --rm --net=host -i -t --entrypoint sh curlimages/curl

and then inside the container we run the netcat command
nc -l -p 8080

## Docker storage

Volumes allows to safely handles data coming into or out of your containers , without worrying about container unavailability.
Docker will map a mount point into the container when a volume is created, the volume driver is responsible for how the volume is created and presented  to you
The default driver is the local volume driver, which creates a directory within Docker's system directory and mounts it into the container.
The local driver can also mount NFS and CIFS/Samba file shares and block devices into containers.

### Creating Volumes: Use the docker volume create command to create volumes. You can specify the volume driver with the -d option and additional configuration options with the -o flag.
Mounting Volumes: There are two ways to mount a volume to a container: the long way using --mount with key-value pairs docker run --mount "type=bind|tnpfs|volume, source=[volume name], destination=[where to mount the volume, a directory], readonly,volume-opt=[volume options]", and the short way using -v with arguments separated by colons docker run --volume "source:destination:ro".
Volume Options: The --mount option allows detailed specifications like type, source, destination, read-only, and volume-opt. The -v option is simpler and usually preferred for ease of use.

### LAB

docker volume create my_volume
docker inspect volume my_volume

vagrant@docker1:~$ docker volume inspect my_volume
[
    {
        "CreatedAt": "2025-01-27T14:15:44Z",
        "Driver": "local",
        "Labels": null,
        "Mountpoint": "/var/lib/docker/volumes/my_volume/_data",
        "Name": "my_volume",
        "Options": null,
        "Scope": "local"
    }
]

docker run -i -t --rm --mount 'type=volume,source=my_volume,destination=/myvolume' alpine

inside the container
echo 'Hello world ' > /myvolume/myfile.log

outside the container, the file can be seen in the mount point
sudo cat /var/lib/docker/volumes/my_volume/_data/myfile.log
Hello world

if we stop the container, the file is still there in the host folder

##BIND MOUNTS
Bind Mounts allow you to map directories on your computer to directories within your containers, making it easier to manage data without creating volumes.

Usage scenarios include hot reloading changes to a running application and backing up/restoring Docker volumes.

Usage scenarios include hot reloading changes to a running application and backing up/restoring Docker volumes.


LAB

docker run -i -t --rm --mount 'type=bind,source=my_dir,destination=/mycontdir' alpine

docker run -v "source:destination"
here, source will need a full path and in Destination if the folder doesnt exists docker will create it



## DOCKER COMPOSE

when running multiple containers together in the same host to make an application work, like a front end, a database, and a backed worker we need to link them together so they can communicate with each other we can do this with the link option

`docker run -d --name=redis redis`
`docker run -d --name=vote -p 5000:80 --link redis:redis voting-app`

this link option creates an entry in the /etc/host of the container with the name and IP address

to automate this and make it simpler, when we have multiple container we can do it with docker compose 


example of a docker compose.yaml

> redis
> > image:redis
> vote
> > image: voting-app
> > ports:
> > - 5000:80
> > links:
> > - redis

if the image is not a public image and need to be built we can replace the image tag with build tag

> redis
> > image:redis
> vote
> > build: ./voting-app
> > ports:
> > - 5000:80
> > links:
> > - redis

IN the docker compose version 2 all the containers are attached to a dedicated new bridge, not the default as in version 1, so the links option is not needed, and the depends on is added to specify which container has to be started first.

version:2
services:
> > redis
> > > image:redis
> > > networks:
> > > > - back-end
> > vote
> > > image: voting-app
> > > ports:
> > > - 5000:80
> > > networks:
> > > > - front-end
> > > > - back-end
> > > depends_on:
> > > - redis
networks:
> > front-end:
> > back-end:

In the docker compose version 3

version:3
services:
> > redis
> > > image:redis
> > vote
> > > image: voting-app
> > > ports:
> > > - 5000:80



# DOCKER REGISTRY

used to share images in private environment, this is a web server that serves Images and we can pull images from it.

there are two ways to create a CIR
1. run a registry with the official docker image registry
2. you can front the registry with a reverse proxy

**CIR with a insecure Registry server**
sudo docker run --rm --name regitry -p 5000:5000 -d registry:2

vagrant@cirvm1:~$ docker ps
CONTAINER ID   IMAGE        COMMAND                  CREATED         STATUS         PORTS                    NAMES
59afa4f3a220   registry:2   "/entrypoint.sh /etc…"   3 seconds ago   Up 2 seconds   0.0.0.0:5000->5000/tcp   registry

this is a HTTP server, so the docker client should support this cir server a an insecure server

create or check a daemon.json in /etc/docker/

`{ "insecure-registries":["host:port"] } `

in my example I did 

`{`
  `"insecure-registries": ["cirvm1.leonardo.com:5000"]`
`}`

and then reloaded the docker

`systemctl restart docker`


then i could push images to the local registry

docker image build -t mydateapp .
docker tag mydateapp:latest cirvm1.leonardo.com:5000/mydateapp:latest
docker push cirvm1.leonardo.com:5000/mydateapp:latest

after this I deleted the local copies of the image

`vagrant@docker1:/etc/docker$ docker images`
`REPOSITORY                           TAG       IMAGE ID       CREATED        SIZE`
`cirvm1.leonardo.com:5000/mydateapp   latest    abb0eccaa27e   20 hours ago   132MB`
`mydateapp                            latest    abb0eccaa27e   20 hours ago   132MB`
`stress                               latest    59021176b4c0   2 weeks ago    124MB`
`test_app                             latest    d5c0b4bdf0bd   3 weeks ago    967MB`
`<none>                               <none>    f038635d7bde   3 weeks ago    967MB`
`alpine                               latest    b0c9d60fc5e3   3 weeks ago    7.83MB`
`image                                latest    fe4bdb6718ef   3 weeks ago    132MB`
`myimage                              latest    2669bc427948   3 weeks ago    132MB`
`<none>                               <none>    1946e9dc10a0   3 weeks ago    132MB`
`<none>                               <none>    322fa4a32976   3 weeks ago    132MB`
`<none>                               <none>    49cd6c6e6c34   3 weeks ago    78.1MB`
`curlimages/curl                      latest    7551dbeefe0d   7 weeks ago    21.8MB`
`ubuntu                               22.04     97271d29cb79   4 months ago   77.9MB`
`vagrant@docker1:/etc/docker$ docker rmi abb0`

and then I tried to run the image so it starts pulling the image from the repository.

 `docker run --rm cirvm1.leonardo.com:5000/mydateapp`

and it pulled the image and run.


## DOcker registry check
in the docker registry we can check if the images is there by
`docker ps`

`sudo docker exec -it add7 bin/sh`

inside the container

`ls /var/lib/registry/docker/registry/v2/repositories/mydateapp/_manifests/tags/latest/index`
`/sha256/`



# AUTHENTICATED REGISTRY
to create an authenticated registry we need a reverse proxy (a proxy that instead of sitting between client and internet, it sits between server and internet) to protect the server and receive the requirements from the clients and send them to the right server.

for the registry we use NGINX as reverse proxy, and it will be connected to the registry through a bridge network. 

a self signed certificate, and CA certificate is used to authenticate the registry.


## Certificates


mkdir -p ~/fileprep/certs

**Generate the ca key with openssl**

cd ~/fileprep/certs
openssl genrsa -out ca.key 4096

** Generate the ca.crt*, the public key with open SSL, replace the fqdn of you server.
set the hostname with

`[vagrant@cirtest ~]$ cat /etc/hosts`
`127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4`
`::1         localhost localhost.localdomain localhost6 localhost6.localdomain6`

`127.0.0.1 cirvm1.leonardo.com cirvm1`
`192.168.56.110 cirvm1.leonardo.com`

check with dnsdomainname

openssl req -x509 -new -nodes -sha512 -days 3650 -subj "/CN=<hostname.domain-name.com>" -key ca.key -out ca.crt
x509 -in ca.crt -text -noout


**Generate the server certificate and sign it with the CA key*
first the private key
openssl genrsa -out <hostname.domain-name.com>.key 4096

and then the csr
openssl req -sha512 -new -subj "/CN=<hostname.domain-name.com>" -key <hostname.domain-name.com>.key -out <hostname.domain-name.com>.csr

to generate the crt, the public key we are going to use an extension file
replace the hostname and the fqdn in it and sabve it to a file

`cat > v3.ext <<-EOF`
`authorityKeyIdentifier=keyid,issuer `
`basicConstraints=CA:FALSE `
`keyUsage = digitalSignature, nonRepudiation, keyEncipherment, dataEncipherment `
`extendedKeyUsage = serverAuth `
`subjectAltName = @alt_names `
`[alt_names] `
`DNS.1=<hostname.domain-name.com> `
`DNS.2=<hostname> `
`EOF`

replace the filename in the following command to generate the public key of the server

openssl x509 -req -sha512 -days 3650 -extfile v3.ext -CA ca.crt -CAkey ca.key -CAcreateserial -in <hostname.domain-name.com>.csr -out <hostname.domain-name.com>.crt

and convert into a .cert file

openssl x509 -inform PEM -in <hostname.domain-name.com>.crt -out <hostname.domain-name.com>.cert

**Copy the certificates to docker folders*
`mkdir -p ~/{registry/{auth,nginx/{conf.d,ssl}}}`
`sudo mkdir -p /etc/docker/certs.d/cirvm1.leonardo.com/ `
`sudo mkdir -p /usr/share/ca-certificates/extra/`

`cp cirvm1.leonardo.com.key ~/registry/nginx/ssl/ `
`cp cirvm1.leonardo.com.crt ~/registry/nginx/ssl/`
`sudo cp cirvm1.leonardo.com.cert /etc/docker/certs.d/cirvm1.leonardo.com/ `
`sudo cp cirvm1.leonardo.com.key /etc/docker/certs.d/cirvm1.leonardo.com/ `
`sudo cp ca.crt /etc/docker/certs.d/cirvm1.leonardo.com/`
`sudo cp ca.crt /usr/share/ca-certificates/extra/`

Restart the docker

`sudo systemctl restart docker`

**Install Docker Compose*

Get the latest version to install

`curl --silent https://api.github.com/repos/docker/compose/releases/latest | grep -oP '"tag_name": "\K.*\d'`

Replace the version and install

`sudo curl -L "https://github.com/docker/compose/releases/download/v2.32.4/docker-compose-linux-x86_64" -o /usr/bin/docker-compose`
`sudo chmod +x /usr/bin/docker-compose `
`sudo chown $USER:$USER /usr/bin/docker-compose`
docker-compose --version


**Create the Docker Compose Yaml file*
# Create the docker-compose.yaml file
`cat <<EOF | sudo tee ~/registry/docker-compose.yaml > /dev/null`
`---`
`version: '3'`
`services:`
`#Registry`
  `registry:`
    `image: registry:2`
    `container_name: registryback`
    `restart: always`
    `environment:`
      `REGISTRY_AUTH: htpasswd`
      `REGISTRY_AUTH_HTPASSWD_REALM: Registry-Realm`
      `REGISTRY_AUTH_HTPASSWD_PATH: /auth/registry.passwd`
      `REGISTRY_STORAGE_FILESYSTEM_ROOTDIRECTORY: /data`
      `REGISTRY_STORAGE_DELETE_ENABLED: "true"`
    `volumes:`
      `- registrydata:/data`
      `- ./auth:/auth`
    `networks:`
      `- registrynetwork`
`#Nginx Service`
  `nginx:`
    `image: nginx:alpine`
    `container_name: nginxfront`
    `restart: unless-stopped`
    `tty: true`
    `ports:`
      `- 443:443`
    `volumes:`
      `- ./nginx/conf.d/:/etc/nginx/conf.d/`
      `- ./nginx/ssl/:/etc/nginx/ssl/`
    `networks:`
      `- registrynetwork`
`#Docker Networks`
`networks:`
  `registrynetwork:`
    `driver: bridge`
`#Volumes`
`volumes:`
  `registrydata:`
    `driver: local`
`EOF`

Change the ownership of the file
cd ~/registry
sudo chown "$USER":"$USER" docker-compose.yaml


**Create the https password*

sudo apt install apache2-utils
cd ~/registry/auth && htpasswd -Bc registry.passwd admin
it will ask for a password, in this case I used ciradmin

cat registry.passwd


** Create the registry.conf file*
make sure to replace the fqdn on it


`cat <<EOF | sudo tee ~/registry/nginx/conf.d/registry.conf > /dev/null
server {
    listen 443 ssl;
	http2 on;
    server_name cirvm1.leonardo.com;

    # SSL
    ssl_certificate /etc/nginx/ssl/cirvm1.leonardo.com.crt;
    ssl_certificate_key /etc/nginx/ssl/cirvm1.leonardo.com.key;

    # Recommendations from https://raymii.org/s/tutorials/Strong_SSL_Security_On_nginx.html
    #ssl_protocols TLSv1.1 TLSv1.2;
    #ssl_ciphers 'EECDH+AESGCM:EDH+AESGCM:AES256+EECDH:AES256+EDH';
    #ssl_prefer_server_ciphers on;
    #ssl_session_cache shared:SSL:10m;

    # disable any limits to avoid HTTP 413 for large image uploads
    client_max_body_size 2000M;

    # required to avoid HTTP 411: see Issue #1486 (https://github.com/moby/moby/issues/1486)
    #chunked_transfer_encoding on;

    location /v2/ {
      # Do not allow connections from docker 1.5 and earlier
      # docker pre-1.6.0 did not properly set the user agent on ping, catch "Go *" user agents
      if (\$http_user_agent ~ "^(docker\/1\.(3|4|5(?!\.[0-9]-dev))|Go ).*$" ) {
        return 404;
      }

      # To add basic authentication to v2 use auth_basic setting.
      #auth_basic "Registry realm";
      #auth_basic_user_file /etc/nginx/conf.d/nginx.htpasswd;

      proxy_pass                          http://registry:5000;
      proxy_set_header  Host              \$http_host;   # required for docker client's sake
      proxy_set_header  X-Real-IP         \$remote_addr; # pass on real client's IP
      proxy_set_header  X-Forwarded-For   \$proxy_add_x_forwarded_for;
      proxy_set_header  X-Forwarded-Proto \$scheme;
      proxy_read_timeout                  900;
    }
  }
EOF`

**start docker compose*
cd ~/registry
sudo docker-compose up -d

**Test the docker login*
sudo docker login cirvm1.leonardo.com


**add the CA in the client machines*

transfer the ca.crt to the client machine
cd /usr/share/ca-certificates/extra/
sudo scp ca.crt vagrant@192.168.56.11:/home/vagrant
sudo cp /home/vagrant/ca.crt /usr/local/share/ca-certificates/

sudo update-ca-certificates

and restart docker
sudo systemctl restart docker

and test the login
docker login cirvm1.leonardo.com

**From a web browser*
https://192.168.56.12/v2/_catalog


**Create a new image, pushit and test it*
`docker image build -t mynew .`
`docker tag mynew:latest cirvm1.leonardo.com/mynew:latest`

`docker push cirvm1.leonardo.com/mynew`

check in the browser
https://192.168.56.12/v2/_catalog


and check with docker
delete the local copies
`docker rmi mynew --force`
`docker rmi cirvm1.leonardo.com/mynew --force`

and run a new container from the repository image
`docker run --rm cirvm1.leonardo.com/mynew`


Docker installation

after following the installation from the docker documentation

sudo groupadd docker && sudo usermod -aG docker $USER



## DOCKER COMMANDS
`docker ps` will list all the running container,including the image the command they are running the container ID and the container name

`docker stop name` will stop the container

`docker ps -a` will list given the stopped containers

`docker rm name` will remove the container completely and wont be listed in docker ps -a

`docker images` will list the images that areavailable locally  to start a container

`docker rmi image` will delete the image locally

`docker run imagename` will create a container using the imagename, if the image is not available locally it will pull it from the repository

`docker pull imagename` this will download the image only, and no container will be created

`docker exec containername cat /etc/hosts`  this swill print the output of the file located inside he container

`docker run -d imagename` will run the container in detach mode, that means the container will run in the background and the prompt will alow you to continue working in the terminal

`docker attach a0430d` will attach the container to the terminal again

`docker run -it centos bash` will allow to login inside the container thanks to the -it flag, and it will run the bash command so the bash process start and allows to type commands in the container

`docker run -d centos sleep 20` will run the sleep 20 command and close the container after that

`docker run redis` will run the latest tag of the image redis

`docker run redis:4.0` will run the 4.0 tag of redis

`docker run -i images` will a activate the interactive mode in the container, so the user can pass keyboard inputs

`docker run -it image` will attach the container terminal to the docker host terminal, it will then show any prompt configured in the image

`docker run webapp` this will start the container and a internal IP address will be assigned to the container, but it will only be accessible in the docker host, with application port, for example 172.17.0.2:5000 this IP is only reached in the same host, I I want to use the HostIP so the application can be used from outside I need to map a port in the host to the container port.

`docker run -p 80:5050 webapp` this will map the host port 80 with the container port 5050, and will allows us to use the application externally with the Host IP address and port 80



`docker system df -v` will show how much disk space is using the docker

`docker history container` will show all the steps that docker ran to create a container