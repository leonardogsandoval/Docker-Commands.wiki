Welcome to the Docker-Commands wiki!

docker run ubuntu:latest cat /etc/release*  >> this will execute the catcommand when the container is running

Docker run -d ubuntu:latest sleep 1500  >>> to run a container in detach mode, from the image ubuntu, and make it sleep 1500 secs



docker ps  >>> to check the running containers

**docker stop <Container ID>**  >> Stop the container

**Docker inspect <Container ID>**  >>> You can check details of the running container, E.g the IP Address of the container

docker run -p8080:8080 -v /root/my-jenkins-data:/var/jenkis_home jenkins >>>>  this will install jenkins and will map a volume from host to the container



## Create a Docker Image

1: create a docker file name DockerFile
Inside select the base image, every container must be based on aOS or another image created before based on a OS, could be OS- Ubuntu. All Docker files must start with a FROM instruction

update the base OS and install dependencies
Install python dependencies and then copy the Source Code to the containers


then run the application as EntryPoint, which is a Command that will run when the image is installed as a container


FROM Ubuntu
RUN apt-get update && apt-get -y install python
RUN pip install flask flask-mysql
COPY . /opt/source-code
ENTRYPOINT FLASK_APP=/opt/source-code/app.py flask run


them we can build the image with that DockerFile
docker build . -f DockerFile -t /home/my-app

When the docker build command is executed, every line of the DockerFile is a layer inside the container, and each layer add software to the container increasing the disk space it will use, The amount of space the image is using can be checked with the command:
> Docker history <imagename>



