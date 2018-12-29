This sections covers the development of the scaffolding that holds up the ISSF, but is not part of the ISSF software unto itself. As you should already know, ISSF is designed around the principle of containerization, whereby the software is put into a container (like a virtual machine but smaller with less overhead) and run from there.

## Advantages of Containerization

- Helpful if we need to migrate server infrastructure
- Makes development really easy. It runs identically on any major OS.
- Easy to spin up, break, trash, etc. Just delete and start anew if you break it.
- Extra security options by compartmentalizing the main software from the database and the host OS.

## Docker Philosophy

Software running on Docker can exist as an **image**, almost akin to a binary file, and a **container**, akin to source code. With Docker, an **image** is not modified directly, changes are made to a **container** which is then built into an  **image**.

Often times there will come a need to update a library running on the container. This can be done in an **impermanent** fashion by simply running the `issf_shell.sh` script, running the command in bash and being on your way. But your changes will *not be saved* and the state of the container will be reset when it is shutdown.

In order to make **permanent** changes to the state of the container, we must **build it into an image.**

## Building the ISSF container

### For use with docker-compose

In the [docker-compose.yml](https://raw.githubusercontent.com/toobigtoignore/issf/master/docker-compose.yml) file, you will notice the lines

```yaml

 web:
    image: tbti/web:latest
    #build: "."

```

This tells docker to pull the ISSF image from the Docker Hub, rather than building the container into an image on our local machine and then using that local image in our ``docker-compose`` setup.

If you *do* want to build the image locally, simply uncomment the ``build`` line, and comment the ``image`` line and it will build the image locally.

### Building and running your modified container

Add your changes to the container. In the case of updating libraries or packages, this will happen in the `Dockerfile` or `requirements.txt`. Then, ensure you've built the container after making those changes:

```bash
docker build -t tbti/web -f Dockerfile .
```

This will build the container into an image, based on the Dockerfile in the `.` directory, which is where we are currently. It will be built with the changes you have made in the `Dockerfile` or `requirements.txt` file.

To prove that everything works, launch the container with:

```bash
docker run --name="web" tbti/web /bin/sh
```

### Committing your changes

Next, we need to commit this build. This is a little reminiscent of git, but not nearly as powerful.

```bash
docker commit -m "Commit message" -a "Firstname Lastname" web tbti/web:latest
```

### Pushing your changes

Now log into docker and push your commit:

```bash

docker login
docker push tbti/web
```

**Note:** This requires that your Docker Hub user have permission to push to the tbti/web image. If you do not have this permission, contact another developer to get access granted, or to get them to compile and push the image for you.

### Workflow tips

Many of the changes you make to the container will involve, at the very least, you restarting the container. But sometimes you need to actually destroy the container and start again. This is why ```docker_nuke.sh``` in the scripts directory exists. Be careful as it will erase all docker containers and images, giving you a superficial fresh install of docker.

## Building the other containers

The other containers are maintained by other people, and we use their prebuilt images to avoid the complexity of maintaining forks of other containers. In other words, if you find yourself needing to build one of those containers, re-evaluate your strategy.
