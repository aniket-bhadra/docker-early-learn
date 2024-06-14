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



# docker image vs docker container

 When you run a Docker image, it becomes a container. A container is a runtime instance of an image.Without the image, there would be no container, as the image contains all the necessary components to create the environment you’ve designed.think of the Docker image as a recipe and the container as the dish made from that recipe. You can share the recipe (image) with others, and they can use it to make the dish (container) in their own kitchen (system).Remember, the container is a running entity that you can interact with, stop, start, move, or delete. The image is the static file that allows you to create these dynamic containers.
 Sharing a Docker environment or containers is essentially done by sharing the Docker image. When you share a Docker image, others can use that image to create containers on their own systems, thereby replicating the environment you've set up. The image contains all the necessary components, configurations, and dependencies to create the container. So, in Docker terms, sharing the environment means sharing the image that can be used to instantiate containers.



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
an container will be run with a name spiderman, with an busybox image, in detach mode.
rm--the moment container stopped, it will be removed


### summary
- exec: Use this when you want to *run a command* in an *already running container*.
- run: Use this when you need to *start a new container* from an image.

The it flag is typically used with both exec and run when you want an *interactive terminal. The d flag is used with run to start the container in **detached mode*.

- start: Use this command to *start an existing container* that is currently stopped.
- stop: Use this command to *stop a running container*.


- *Interactive Terminal*: Attaching your local terminal to the container's terminal, allowing you to interact with it directly.
- *Detached Mode*: Running a command in the container without attaching to it, which lets you return to your local terminal immediately.


### port mapping--
mapped the port inside the container---> to the port of my local machine-(basically expose the port inside an container)

docker run -it -p 1025:1025 image_name
                local       container
                machine :   port
                port      

### environment varibels
environment variables:
if you required to pass some extra data using environment variables inside an container-
docker run -it -p 1025:1025 -e key=value -e key=value image_name




# Dockerize a web application

in Dockerfile--
1. first we select an base image (which can be any image--ubuntu,node, any image)

2. while copying first source then destination ➡️
``` COPY main.js index.js ``` 

3. whenever any one runs this image, this commands will be run at the end
``` ENTRYPOINT [ "node", "main.js" ] ```

after written all the configuartion in Dockerfile, then convert it into an image---
then in console--(in the same folder where  Dockerfile is there)
docker build -t <image_name> <Dockerfile path>
docker build -t basic-nodejs .

---now image build process started
whatever configuartion ive provided, it will run all of them, and the final result converted into an image.


### publshing to hub--
.

....................................................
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



docker networking--


- The **Network Interface Card (NIC)** is a physical device that connects your PC to the router and hence, to the internet.

📛📛 what is NIC?
[ When you connect an Ethernet cable to your computer, you’re connecting it to the NIC.

The NIC does a lot of important work:
The primary purpose of a NIC is to provide a physical connection to a network.

It translates the data from your computer into a format that can be transmitted over the network.
It also translates incoming data from the network into a format your computer can understand.
So, in essence, the NIC is doing all the “heavy lifting” of sending and receiving data over the network. Without it, your computer wouldn’t be able to communicate with the network or the internet. It’s a crucial component for network communication.] 📛📛

So, when a container wants to access the internet, here’s what happens:

The container sends out data via its virtual NIC.
This data goes to the Docker bridge.
The Docker bridge then sends this data to the physical NIC of your PC.
The physical NIC sends this data to your router, which then sends it out to the internet.

📛📛the difference between virtual NIC & bridge
[
    The virtual NIC is a software emulation of a network interface card. Each Docker container has its own virtual NIC, which it uses to send and receive data.
The bridge is a type of virtual network that connects these virtual NICs together. It acts like a switch, forwarding data between the containers that are connected to it.
So, when a Docker container sends out data, it sends the data via its virtual NIC to the Docker bridge. The Docker bridge then forwards this data to the appropriate destination, which could be another container, the host machine, or the physical NIC for transmission to the internet.

So, while the virtual NIC and the bridge are closely related (the virtual NIC connects to the bridge), they are not exactly the same thing. The virtual NIC is used by the individual container for network communication, while the bridge allows multiple virtual NICs (and therefore multiple containers) to communicate with each other.
]📛📛

- The bridge network (container network) and the host PC network are indeed different. They are isolated from each other for security and management purposes.
- Because of this isolation, a container cannot communicate directly with the host PC unless explicitly configured to do so.






to see how many containers are conncted with bridge network------
docker network inspect bridge 

host machine and docker between these an bridge is established,all the containers by default connected to this bridge network & through this containers can talk to internet.

to see how many networking driver are avilable locally--
docker network ls

by default we use bridge network driver


host network driver
docker run -it --network=host busybox

here container created from this command will be connected to the directly host pc,


When a Docker container is created with **host network mode**, it shares the network namespace of the host machine. This means that it uses the same network interfaces as the host, including the physical NIC.

Here's the data flow for a container in host network mode accessing the internet:

1. The container sends out data, which goes to its own network namespace. But since it's in host network mode, this is effectively the same as the host's network namespace.
2. The data is then sent to the host PC's network stack, which is connected to the physical NIC.
3. The physical NIC sends this data to your router.
4. The router then sends it out to the internet.

So, in essence, a container in host network mode bypasses the virtual NIC and Docker bridge used in bridge network mode, and communicates directly with the host's network. This can improve network performance, but it also means the container is less isolated from the host, which might be a concern depending on your security requirements.

what is network namespace?
[
A network namespace is like a unique workspace for network resources. It’s a feature of the Linux kernel that provides isolation for network components such as network interfaces, routing tables, firewall rules, and so on.

When you create a network namespace, you’re essentially creating a separate instance of the network stack, with its own set of network devices, IP addresses, routing tables, and firewall rules.

In simple terms, think of it as creating separate rooms (namespaces) in a house (the host machine), where each room has its own set of network devices and rules. Each room is isolated from the others, providing privacy and security.


Network namespaces play a role in all types of Docker networking, not just host mode. Here's how:

1. **Default Bridge and User-Defined Bridge**: When Docker creates a container, it also creates a new network namespace for that container. This is true whether the container is using the default bridge, a user-defined bridge, or even a custom network plugin. Each container's network namespace is isolated, which means it has its own network devices, IP addresses, routing tables, and so on.

2. **Host Mode**: In host mode, the container shares the network namespace of the host machine. This means it uses the same network interfaces as the host, including the physical NIC. It's as if the container is running directly on the host's network.

So, network namespaces are a fundamental part of how Docker provides network isolation between containers, regardless of the specific network mode or type of network being used. They're a key part of how Docker ensures that containers can communicate over a network while remaining isolated from each other. I hope this helps! 

virtual NIC vs network namespace
A network namespace is a feature of the Linux kernel that provides isolation for network components. It’s like a separate workspace for network resources, including network interfaces, routing tables, and firewall rules. When you create a network namespace, you’re essentially creating a separate instance of the network stack.
A virtual NIC (Network Interface Card), on the other hand, is a virtual (software-based) version of a physical network interface card. It’s a device that allows a computer (or a container, in the case of Docker) to connect to a network.
In the context of Docker, when a container is created, Docker creates a new network namespace for that container and also creates a virtual NIC within that namespace. This virtual NIC is what allows the container to send and receive network traffic.

So, while they are part of the same networking system and work together to provide network connectivity and isolation, a network namespace and a virtual NIC are not the same thing.



In Docker, each container has its own network namespace, regardless of which network it’s connected to. This is true even when multiple containers are connected to the same network.

Here’s why: The purpose of a network namespace is to provide isolation for a container’s network resources. This means that each container has its own set of network interfaces, IP addresses, routing tables, and so on, which are all isolated from those of other containers. This isolation is maintained even when containers are connected to the same network.

So, while multiple containers can communicate with each other when they’re connected to the same network, they do not share a network namespace. Each container’s network resources are still isolated within its own network namespace.
but When a Docker container is run in host mode, it shares the same network namespace as the host machine. This means it uses the same network interfaces, IP addresses, routing tables, and so on, as the host machine. It’s as if the container is running directly on the host’s network. This can improve network performance, but it also means the container is less isolated from the host, which might be a concern depending on your security requirements.
]


difference between this 2--
in bridge network we need port mapping, need to expose the ports
in host networking we dont need to expose the ports,automatically the image running port is avilable to us, because host machine & docker container are in the same network.



summary: ✅✅✅✅✅✅✅✅

In the case of the default bridge or user-defined bridge network, when containers want to access the internet, they first send data to their own network namespace. This data then goes to the container's virtual NIC, which is connected to the Docker bridge network. From the bridge, the data goes to the host PC’s network stack, which is connected to the physical NIC. The physical NIC then sends this data to the router, which sends it out to the internet.

In the case of host mode networking, when a container wants to access the internet, it sends data to its network namespace. However, since in host mode the container shares the same network namespace as the host, the data goes directly to the host PC’s network stack, which is connected to the physical NIC. The physical NIC sends this data to the router, which then sends it out to the internet.

note: while multiple containers can communicate with each other when they’re connected to the same network, they do not share same network namespace. Each container’s network resources are still isolated within its own network namespace.
but When a Docker container is run in host mode, it shares the same network namespace as the host machine.This means:It has the same IP address,same set of ports,same routing table as the host.

none driver
docker run -it --network=none busybox
--container created from this command does not have any internet connection.

custom bridge network
to create--
docker network create milkyway
                        (network name)

1. **Create User-Defined Bridge**: When you create a user-defined bridge network (let's call it "milkyway"), Docker sets up a new network that containers can connect to, just like the default bridge network.

2. **Create Container**: When you create a new Docker container, Docker automatically creates a virtual NIC for that container, just like it does for containers on the default bridge network.

3. **Connect to User-Defined Bridge**: If you specify that the container should connect to the "milkyway" network (using the `--network=milkyway` option when you run the container), Docker connects the container's virtual NIC to the "milkyway" bridge instead of the default bridge.

4. **Network Functionality**: The container can now communicate with other containers connected to the "milkyway" network, and it can access the internet (or other networks) through the bridge, just like it would if it were connected to the default bridge network.

So, apart from the fact that the container is connected to a different network, the functionality is indeed the same as with the default bridge network. The container's virtual NIC sends and receives data via the "milkyway" bridge, and the bridge forwards this data to the appropriate destination (either another container on the "milkyway" network, the host machine, or the physical NIC for transmission to the internet).


Differences between user-defined bridges and the default bridge--
--User-defined bridges provide automatic DNS resolution between containers.

--User-defined bridges provide better isolation.

All containers without a --network specified, are attached to the default bridge network. This can be a risk, as unrelated stacks/services/containers are then able to communicate.

Using a user-defined network provides a scoped network in which only containers attached to that network are able to communicate.



--With user-defined networks, you have the flexibility to attach and detach containers on the fly without needing to stop or restart them. This is particularly useful when you want to dynamically modify the network configuration of running containers.

However, for the default bridge network, Docker does not provide the same level of flexibility. If you want to connect a container to the default bridge network or disconnect it, you would need to stop the container and then recreate it with the desired network options.

connect/disconnect the thor container to milkyway--user defined network

docker network connect milkyway thor
docker network disconnect milkyway thor
