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



