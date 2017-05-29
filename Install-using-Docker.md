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
## Create and run Mongo container
In order to store data we will use a MongoDB official image Which will turn into a container using the previously created volume for data persistence. The execution of the following command will download the mongo image and will start the mongodb server listening at port 27017.
```
docker run -p 27017:27017 -v mongodata:/data/db --name mongodb mongo
```

