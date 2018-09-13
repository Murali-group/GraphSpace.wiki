### Running Docker
The reason we have a [docker image](https://hub.docker.com/r/melvin15may/graphspace-t/) is to make it easier for you to run GraphSpace on your local machine. Follow these steps to build and run the graphspace docker image on your machine:
1. Clone the [GraphSpace repo](https://github.com/melvin15may/GraphSpace/tree/e%23264).
2. Go to GraphSpace repo.
2. Run docker 
   ```
   sudo docker-compose up
   ```
5. Go to `0.0.0.0:8000` in your browser to access GraphSpace.

If you face any problems, please refer to this [issue](https://github.com/Murali-group/GraphSpace/issues/349) and let us know if it doesn't help.

### Upgrade Docker
Follow these steps:
1. Fork the GraphSpace repository.
2. Update the `DockerFile` with new packages.
   
   _Learn more about how to work with DockerFile [here](https://rominirani.com/docker-tutorial-series-writing-a-dockerfile-ce5746617cd)_
4. Update `docker_command.sh` file, add command to run the installed package/service. These commands are executed when the docker image is run on a container.
5. After thorough testing send a PR.