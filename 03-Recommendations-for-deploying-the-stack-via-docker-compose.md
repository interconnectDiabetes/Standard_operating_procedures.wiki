## Prerequisite - install docker engine and docker compose

Installation of docker-compose is operating system dependent. First you need to install the *docker engine* from the instructions [here](https://docs.docker.com/engine/install/#server). Then you will need the *docker compose plug in* from the instructions [here](https://docs.docker.com/compose/install/linux/).

## Recommended directory structure
The exact location of the files is up to you, but you will need to create a folder to hold the `docker-compose.yml` file and `.env` file. The `opal` folder is created automatically when the containers are started for the first time. The structure of the folder could look like this:
```
project
│   docker-compose.yml   
│   .env
│ 
└───opal
    │
    └───logs
    └───...

```

## Set up passwords
Passwords should be removed from the `docker-compose.yml` file and secured in a separate file called `.env`. This file should only be accessible by appropriate users. For example, set the owner to `root` and the permissions to `400`:
```
sudo chown root .env
sudo chmod 400 .env
```
Example `.env` file. Note that the `MONGO_USER` and `MONGO_INITDB_ROOT_USERNAME` must match, likewise for `MONGO_PASSWORD` and `MONGO_INITDB_ROOT_PASSWORD`:
```
ROCK_ADMINISTRATOR_PASSWORD=password
ROCK_ADMINISTRATOR_NAME=administrator
ROCK_ADMINISTRATOR_USER=administrator
OPAL_ADMINISTRATOR_PASSWORD=password
MONGO_USER=root
MONGO_PASSWORD=password
MONGO_INITDB_ROOT_USERNAME=root
MONGO_INITDB_ROOT_PASSWORD=password
```

## docker-compose file
The reference guide for [deploying the stack via docker-compose](https://opaldoc.obiba.org/en/dev/admin/installation.html#docker-image-installation) contains the bare minimum suitable for local sandboxing and experimentation. We suggest some additions to this for a longer term deployment. An example `docker-compose.yml` file with our recommendations is shown below.

**NOTE**
You will need to change `project` folder to the location you set up in the section above:

````
version: '3'
services:
  opal:
    image: obiba/opal:4.5
    restart: always
    ports:
      - "8843:8443"
      - "8880:8080"
    links:
      - rock1
      - mongo
    environment:
      - JAVA_OPTS=-Xms1G -Xmx8G -XX:+UseG1GC
      - OPAL_ADMINISTRATOR_PASSWORD=${OPAL_ADMINISTRATOR_PASSWORD}
      - MONGO_HOST=mongo
      - MONGO_PORT=27017
      - ROCK_HOSTS=rock1:8085
      - MONGO_USER=${MONGO_USER}
      - MONGO_PASSWORD=${MONGO_PASSWORD}
      - ROCK_ADMINISTRATOR_USER=${ROCK_ADMINISTRATOR_USER}
      - ROCK_ADMINISTRATOR_PASSWORD=${ROCK_ADMINISTRATOR_PASSWORD}
    volumes:
      - opal_vol:/srv
      - /project:/srv/logs # change project to something else
  mongo:
    image: mongo
    restart: always
    environment:
      - MONGO_INITDB_ROOT_USERNAME=${MONGO_INITDB_ROOT_USERNAME}
      - MONGO_INITDB_ROOT_PASSWORD=${MONGO_INITDB_ROOT_PASSWORD}
    volumes:
      - mongo_vol:/data/db    
  rock1:
    image: tombisho/surv-synth-med:v1.0.0
    restart:always
    environment:
      - ROCK_ID=default-1
      - ROCK_CLUSTER=default
      - ROCK_ADMINISTRATOR_NAME=${ROCK_ADMINISTRATOR_NAME}
      - ROCK_ADMINISTRATOR_PASSWORD=${ROCK_ADMINISTRATOR_PASSWORD}
volumes:
   opal_vol:
   mongo_vol:

````
The deployment can then be started with this command:
`sudo docker compose up -d`

## Reverse proxy

We recommend the use of a reverse proxy to manage traffic to the Docker containers. A potential set up for a [reverse proxy](https://opaldoc.obiba.org/en/dev/admin/configuration.html#reverse-proxy-configuration) is available. Note that these instructions use port `8443` which is Opal's default port: when using Docker the default is `8843`. Again, due to institutional variation we can't describe exactly how you do this, for example you may wish to use NGINX rather than Apache. 

## Should I use an SSL certificate?
We recommend the use of an SSL certificate to fully protect access to your server. While it is possible to set up the certificate in Opal, it is easier to use a [reverse proxy](https://opaldoc.obiba.org/en/dev/admin/configuration.html#reverse-proxy-configuration). Note that these instructions use port `8443` which is Opal's default port: when using Docker the default is `8843`. Again, due to institutional variation we can't describe exactly how you do this, for example you may wish to use NGINX rather than Apache.


## Who should be able to run Docker?
The use of the `docker` and `docker compose` command **must** be restricted to users with `sudo` rights. This should be the default when installing Docker and we recommend not changing this. If a user is able to run `docker` or `docker compose` commands they will be able to completely access the containers and their data.

## Which database, mongoDB or MySQL?
While MySQL is more familiar to many, we recommend mongoDB as it is simpler to set up

## Can I change the passwords later?
Technically this is possible but it is not easy. Therefore we recommend that you start with strong passwords that you keep indefinitely.

## Are the passwords secure?
There may be concerns that passwords are held in plain text. The database containers (MySQL, mongoDB) cannot be accessed from outside docker, so a user would need to be root anyway to access them. Opal can be accessed, so the best precaution is to store the password in a separate file and change the permissions on the file to require root access. See the question below about docker secrets.

## Can passwords be held in docker secrets?

To use docker secrets with docker compose there are 2 options. The first of these is to store the secrets (i.e. passwords) in files, and reference the file in your `docker-compose.yml` file. This is no more secure than the `.env` file method and requires you to manage multiple files instead of one. The second method requires docker to be run in swarm mode and then requires some complexity around reading in the file from `/run/secrets` to move the secret to an environment variable. See [here](https://medium.com/@adrian.gheorghe.dev/using-docker-secrets-in-your-environment-variables-7a0609659aab) for details.

## How are back ups made?
The files that need to be backed up are stored in a directory named volumes inside the Docker data root.
To check what your data root is, please run the following command:
```
sudo docker info --format='{{.DockerRootDir}}'
```
Unless you specified a different data root, your data root should be the default `/var/lib/docker`.
Whatever your data root is, you only need to back up the `volumes` folder inside.

## How are updates performed?
Due to institutional variation, you should follow your own policy for updating the Operating System.
The `docker-compose.yml` file specifies a tag (e.g. `:v1.3.2`) that defines the version of the application images. Changing the tag in the file and running `sudo docker pull -a` will update the images to the new version.

We will contact you via email or Slack when containers need to be updated.

## Will more Rock servers be needed?
In the future it may be necessary to add more Rock servers to the `docker-compose.yml` file. These will provide different configurations of DataSHIELD R packages for analysis users (called 'profiles'), split hardware resources between users and add more hardware resources to meet user needs. More information can be found [here](https://opaldoc.obiba.org/en/dev/cookbook/r-datashield/r-profiles.html)