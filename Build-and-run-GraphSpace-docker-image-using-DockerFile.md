### Running Docker
The reason we have a [docker image](https://hub.docker.com/r/melvin15may/graphspace-t/) is to make it easier for you to run GraphSpace on your local machine. Follow these steps to build and run the graphspace docker image on your machine:
1. Clone the [GraphSpace repo](https://github.com/melvin15may/GraphSpace), branch [e#264-docker-file](https://github.com/melvin15may/GraphSpace/tree/e%23264-docker-file).
2. Build GraphSpace docker image using the command:
   ```
   sudo docker build -t <name-of-docker-image> <location-of-DockerFile>
   ```
   _For example_
   ```
   sudo docker build -t graphspace-test:local /home/ubuntu/Documents/GraphSpace
   ``` 
3. Change the name of image in `docker-compose.yml` file:
   ```
   image: <name-of-docker-image>
   ```
4. Run docker 
   ```
   sudo docker-compose up
   ```
5. Go to `0.0.0.0:8000` in your browser to access GraphSpace.

### Upgrade Docker
Follow these steps:
1. Fork the GraphSpace repository.
2. Pull the branch [e#264-docker-file](https://github.com/melvin15may/GraphSpace/tree/e%23264-docker-file).
3. Update the `DockerFile` with new packages.
   
   _Learn more about how to work with DockerFile [here](https://rominirani.com/docker-tutorial-series-writing-a-dockerfile-ce5746617cd)_
4. Update `docker_command.sh` file, add command to run the installed package/service. These commands are executed when the docker image is run on a container.
5. After thorough testing send a PR.