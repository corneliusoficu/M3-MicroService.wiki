The M3 users microservice can be run inside a Docker container on Windows, Linux or Mac. The following guide assumes mininal working knowledge of Docker.
## Prerequisite: Docker
****Windows and Mac****

If you don't have Docker already installed, Docker Toolbox is a convenient package of the Docker binary, VirtualBox (which is used to house containers) and a GUI called Kitematic. Download the version for your operating system here: https://www.docker.com/docker-toolbox

After Docker installs, choose to launch the Docker Quickstart Terminal which will automatically setup Docker and VirtualBox for the first time.

__Be sure to note the IP of the docker virtual machine, if running through VirtualBox!__
```
                        ##         .
                  ## ## ##        ==
               ## ## ## ## ##    ===
           /"""""""""""""""""\___/ ===
      ~~~ {~~ ~~~~ ~~~ ~~~~ ~~~ ~ /  ===- ~~~
           \______ o           __/
             \    \         __/
              \____\_______/


docker is configured to use the default machine with IP 123.456.78.90
For help getting started, check out the docs at https://docs.docker.com
```

****Linux****

To install Docker for Ubuntu you can simply open a terminal and type:
```
wget -qO- https://get.docker.com/ | sh
```
For other Linux distributions check https://www.docker.com/community-edition#/download for more details.

To verify if docker is setup correctly type
```
sudo docker run hello-world
```
## Create Volume for data storage inside the virtual machine
Because we use MongoDB as our storage method, we need to create a volume inside the virtual machine where MongoDB can store information. To achieve this we can simply tell docker to create a volume called __mongodata__ using the command:
```
docker volume create --name=mongodata
```
This will allow us to save user data when the container is shut down.
## Create and run the Mongo container
In order to store data we will use a MongoDB official image Which will turn into a container using the previously created volume for data persistence. The execution of the following command will download the mongo image and will start the mongodb server listening at port 27017.
```
docker run -p 27017:27017 -v mongodata:/data/db --name mongodb mongo
```
`docker run mongo` will try to run an already downloaded image with the name mongo, if it doesn't find one it will download it from [Docker Hub](https://hub.docker.com/).

`-p 27017:27017` will map the port 27017 of the mongodb server, accesibile only from inside the container, to the outside port 27017 so the database can be accessed from outside the container.

`-v mongodata:/data/db` mounts the mongodata volume previously created from the underlying host system as `/data/db` inside the container, where MongoDB by default will write its data files.

`--name mongodb` gives the newly created container the name __mongodb__ to be easily identified. If the parameter is not specified, docker will give a random name to the container.

## Create and run the Spring-Boot container
This is the last container required for the microservice to run properly. It contains the image of the spring-boot application using Apache Tomcat as a server.

Same as before we will run the following command to download and run the container:
```
docker run -p 8080:8100 --name M3 --link mongodb corneliu97/users-microservice
```
`docker run corneliu97/users-microservice` will download and run the spring-boot application container from [Docker Hub](https://hub.docker.com/).

`-p 8080:8100` will map the port 8100 where tomcat listens for connections to the outside port 8080.

`--name M3` will assign the name __M3__ to the container.

`--link mongodb` will link the __M3__ container with the previously created container __mongodb__.

******Important! Create and run the MongoDB container before creating this one or else the linking will fail!******

## Test that everything is running correctly

After starting the 2 containers you can execute the command `docker ps` to verify that the containers are working

You should see the following output:
```
CONTAINER ID        IMAGE                           COMMAND                  CREATED             STATUS              PORTS                      NAMES
372d3a5b8062        corneliu97/users-microservice   "sh -c 'java $JAVA..."   2 hours ago         Up 2 hours          0.0.0.0:8080->8100/tcp     M3
957312c66474        mongo                           "docker-entrypoint..."   2 hours ago         Up 2 hours          0.0.0.0:27017->27017/tcp   mongodb
```
Finally to verify the application, open up a browser and acces the url: `http://IP:8080/swagger-ui.html`, providing the ip of the virtual machine obtained when you opened the Docker Quickstart Terminal. This will show the API Documentation of the spring-boot application running inside the container.
