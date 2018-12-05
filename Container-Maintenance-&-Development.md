This sections covers the development of the scaffolding that holds up the ISSF, but is not part of the ISSF software unto itself. As you should already know, ISSF is designed around the principle of containerization, whereby the software is put into a container (like a virtual machine but smaller with less overhead) and run from there.

## Advantages of Containerization

- Helpful if we need to migrate server infrastructure 
- Makes development really easy. It runs identically on any major OS. 
- Easy to spin up, break, trash, etc. Just delete and start anew if you break it.
- Extra security options by compartmentalizing the main software from the database and the host OS.

## Building the ISSF container

### Docker Philosophy:

Software running on Docker can exist as an **image**, almost akin to a binary file, and a **container**, akin to source code. With Docker, an **image** is not modified directly, changes are made to a **container** which is then built into an  **image**.

Often times there will come a need to update a library running on the container. This can be done in an **impermanent** fashion by simply running the `docker_shell.sh` script, running the command in bash and being on your way. But your changes will *not be saved* and the state of the container will be reset when it is shutdown.

In order to make **permanent** changes to the state of the container, we must **build it into an image.**


### Building the container for use with docker-compose

In the [docker-compose.yml](https://raw.githubusercontent.com/toobigtoignore/issf/master/docker-compose.yml) file, you will notice the lines


```yaml

 web: 
    #image: tbti/web:latest 
    build: "."
 
```

This tells docker *not* to pull the ISSF image from the Docker Hub, but rather to build the container into an image on our local machine, and then use that local image in our ``docker-compose`` setup.

If you *do* want to use the current ISSF image on Docker Hub, simply unc

this is for when you have to build the ISSF container yourself locally, as opposed to pulling the pre-built image from the Docker hub, but still need the rest of the containers and your orchestration of them to continue as if nothing has changed. This is needed for doing development on the container itself, because you’re now working locally with the container and making changes that are reflected on your system only.

If you’re building the container and need to work on it independently from the other containers, run 

`docker build -t tbti/issf -f Dockerfile.issf .`

This will build the container into an image, based on the Dockerfile in the `.` directory, which is where we are currently. 

Notice that if you’re building the container for use with `docker-compose` we use the context : `'./'` notation in the `docker-compose` file to symbolize that we want to build the container locally, _not pull_ a pre-built image.

Launch the container, with docker run --name="issf" tbti/issf /bin/bash


### Commit:
Next, we need to commit this build. This is a little reminiscent of git, but not nearly as powerful.

`docker commit -m "Commit message" -a "Firstname Lastname" issf tbti/issf:latest`

### Login and push:
Now log into docker and push your commit: 
`docker login docker push tbti/issf`

Use `scripts/dockerbuild.sh` to build the container into an image locally. This is what we use to compile the container before publishing to the Docker Hub. Make sure you take note of what this script does, as it takes the liberty of clearing out old docker images/containers that have built up over time!

## 6.2. Building the other containers
Don’t! Both the pg_admin and postgres containers require no custom work done to them, so there’s no point in building those from scratch. Just simply pull the image for the docker hub.

## 6.3. Container Development Workflow Tips
Many of the changes you make to the container will involve, at the very least, you restarting the container. But sometimes you need to actually destroy the container and start again. This is why dockernuke.sh in the scripts directory exists. Be careful as it will erase all docker containers and images, giving you a superficial fresh install of docker.

## 6.4. Submitting build changes
Changes to the container can be submitted through GitHub with the same process as if it was regular code. Publishing docker images to the Docker Hub is currently only done by the project maintainer.

If you haven’t already read up on the regular development/contribution process, do so before submitting a Pull Request.