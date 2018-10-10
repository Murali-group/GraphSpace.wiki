### Running Docker
The reason we have a [docker image](https://hub.docker.com/r/melvin15may/graphspace-t/) is to make it easier for you to run GraphSpace on your local machine. Follow these steps to build and run the graphspace docker image on your machine:
1. Install Docker
 
   Check out [How To Install and Use Docker on Ubuntu 16.04](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-16-04) to learn how to install Docker on Ubuntu instances.

2. Install Docker-compose

   Check out [How To Install Docker Compose on Ubuntu 16.04](https://www.digitalocean.com/community/tutorials/how-to-install-docker-compose-on-ubuntu-16-04) to learn how to install Docker Compose on Ubuntu instances.

3. Clone the [GraphSpace repo](https://github.com/Murali-group/GraphSpace/tree/notifications).

   `git clone -b notifications https://github.com/Murali-group/GraphSpace.git`

4. Go to GraphSpace repo.


5. Purging all dangling and unused images, containers, volumes, and networks

   ``` 
   # These commands work for Ubuntu 16.04
   sudo docker system prune
   sudo docker system prune -a
   ```

6. Run docker 
   ```
   sudo docker-compose up
   ```
7. Go to `0.0.0.0:8000` in your browser to access GraphSpace.

If you face any problems, please refer to this [issue](https://github.com/Murali-group/GraphSpace/issues/349) and let us know if it doesn't help.

### Upgrade Docker
Follow these steps:
1. Fork the GraphSpace repository.
2. Update the `DockerFile` with new packages.
   
   _Learn more about how to work with DockerFile [here](https://rominirani.com/docker-tutorial-series-writing-a-dockerfile-ce5746617cd)_
4. Update `docker_command.sh` file, add command to run the installed package/service. These commands are executed when the docker image is run on a container.
5. After thorough testing send a PR.