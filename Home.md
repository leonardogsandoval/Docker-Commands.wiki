Welcome to the Docker-Commands wiki!

docker run ubuntu:latest cat /etc/release*  >> this will execute the catcommand when the container is running

Docker run -d ubuntu:latest sleep 1500  >>> to run a container in detach mode, from the image ubuntu, and make it sleep 1500 secs



docker ps  >>> to check the running containers

**docker stop <Container ID>**  >> Stop the container

**Docker inspect <Container ID>**  >>> You can check details of the running container, E.g the IP Address of the container

docker run -p8080:8080 -v /root/my-jenkins-data:/var/jenkis_home jenkins >>>>  this will install jenkins and will map a volume from host to the container



## Create a Docker Image

1: create a docker file name DockerFile
Inside select the base image, could be OS- Ubuntu
update the base OS and install dependencies
Install python dependencies and then copy the Source Code to the containers
then run the application as EntryPoint

FROM Ubuntu
RUN apt-get update && apt-get -y install python
RUN pip install flask flask-mysql
COPY . /opt/source-code
ENTRYPOINT FLASK_APP=/opt/source-code/app.py flask run


them we can build the image with that DockerFile
docker build . -f DockerFile -t /home/my-app





