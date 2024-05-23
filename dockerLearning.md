# Problem:
When we create an application in a specific environment, replicating that environment for the application to function the same on every machine and operating system can be quite problematic. Various factors like different operating systems, package versions, dependencies, or even certain command-line interfaces that don't work uniformly across different systems can lead to complications. Dealing with these issues becomes even more cumbersome when multiple team members need to work on or run similar applications, requiring the setup of the same environment multiple times.

The solution lies in containers. By encapsulating all the dependencies, including the operating system, within a container, we can easily share it across the team, eliminating the need to repeatedly set up the same environment.


 Containers are lightweight, allowing us to build, destroy, share, or deploy them effortlessly. Each container operates independently with its own operating system, tooling, and configuration.

Docker daemon is the underlying technology enabling this functionality, facilitating tasks like container creation and image pulling. Additionally, Docker Desktop provides a graphical user interface for managing & visualization of Docker containers and images.

## first command

``` docker run -it ubuntu ```

-it---inside interactive mode
ubuntu--image name

means-we are saying----> docker run a container which has ubuntu os

 now will see in terminal---
### root@11fd0295a057:/#
--this means now we are inside the container.
whatever command i will run, that will excute inside that container.

11fd0295a057--container ID
ctrl+d---> exit from container 

# what is image?
 It’s a lightweight, standalone, and executable software package that includes everything needed to run a piece of software, including the code, a runtime, libraries, environment variables, and config files.

# what is container?

A **Docker container** is like a mini-computer inside your actual computer. It's a lightweight, standalone environment that runs on your machine, but is isolated from the rest of your system. 

Think of it as a box that has its own set of tools, code, libraries, configuration files, and even its own mini-operating system. Everything inside this box is self-contained and doesn't interfere with anything outside the box.

When you run a Docker container, it's like turning on this mini-computer. It starts up, runs your application, and then when it's done, you can turn it off without affecting anything else on your machine.

The beauty of Docker containers is that they are portable. You can create a container on your machine, then take this container and run it on any other machine that has Docker installed, regardless of the underlying operating system.
So, in essence, a Docker container is a portable, self-sufficient environment for running applications. It ensures that your application runs the same way, no matter where it's deployed. This consistency makes it easier to develop, test, and deploy applications across different environments.



comands-- (run these comands in terminal of your pc, not in the root termial inside an container)
docker container ls -- ➡️ show docker running containers
docker container ls -a  show all docker containers including closed containers
docker images   show images
docker start container_name started that container
docker stop container_name stopped that container

execute an command inside an container & then get back to your local terminal--
docker exec determined_villani ls
            (container_name) (command)
attach the terminal to container & not wanted comeback to your local termial after executing an command--
use---- -it 
docker exec -it determined_villani bash
or
docker exec -it determined_villani sh
(if your container running busybox)

now run the commands-
ls

give container name--
docker run -it --name my_container <image_name>

docker run -itd --name spiderman --rm busybox
an container will be run with a name spiderbox, with an busybox image, in detach mode.
rm--them moment container stopped, it will be removed



port mapping--
mapped the port inside the container---> to the port of my local machine-(basically expose the port inside an container)

docker run -it -p 1025:1025 image_name
                local       container
                machine :   port
                port      


environment variables:
if you required to pass some extra data using environment variables inside an container-
docker run -it -p 1025:1025 -e key=value -e key=value image_name






in Dockerfile--
1.first we select an base image (which can be any image--ubuntu,node, any image)

while copying first source then destination
COPY main.js index.js 

whenever any one runs this image, this commands will be run at the end
ENTRYPOINT [ "node", "main.js" ]

after written all the configuartion in Dockerfile, then convert it into an image---
then in console--(in the same folder where  Dockerfile is there)
docker build -t <image_name> <Dockerfile path>
docker build -t basic-nodejs .

---now image build process started
whatever configuartion ive provided, it will run all of them, and the final result converted into an image.


publshing to hub--
1.create an repo in the hub
2.create an image with the same name of repo
run--docker push <that_repo/image_name>


docker compose--
if i required to run multiple containers with differnt differnt images then ive to run --
docker run -it -p 1025:1025 -e key=value -e key=value image_name
multiple times, ---which is teadious process & also if we are working on a team, we need to know how many contianers i need to run and each time i need to ask the environment variables, ports, & other configuartion so to simplify this process--docker compose--

docker compose--used when we required to run multiple containers--

provide configuration in docker-compose.yml file
this way--
version: '3.8' #docker compose version

services:
  <any name you wanted>:
    image: postgres  #come from hub.docker.com
    (now for port mapping & env varibles)
      ports:
      -'5432:5432'
    environment:
      POSTGRES_USER: postgres
      POSTGRES_DB: review
      POSTGRES_PASSWORD: password

  <one more service name>:
    image: redis
    ports:
      - "6379:6379"


then in console--(in the same folder where compose file is there)
docker compose up

--now all configuarted images will be pulled and running with the respecitve containers


docker compose down  ---
remove the stack of containers
(but images will be there in locally)

docker compose up -d  ---
run the stack of containers in the background.
after running that terminal gets back to pc's terminal

