The reference guide for [deploying the stack via docker-compose](https://opaldoc.obiba.org/en/dev/admin/installation.html#docker-image-installation) contains the bare minimum suitable for local sandboxing and experimentation. We suggest some additions to this for a longer term deployment. An example `docker-compose.yml` file with our recommendations is as follows:
````
version: '3'
services:
  opal:
    image: obiba/opal:latest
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
      - /project folder/opal:/srv
  mongo:
    image: mongo
    environment:
      - MONGO_INITDB_ROOT_USERNAME=${MONGO_INITDB_ROOT_USERNAME}
      - MONGO_INITDB_ROOT_PASSWORD=${MONGO_INITDB_ROOT_PASSWORD}
    volumes:
      - /project folder/data:/data/db    
  rock1:
    image: tombisho/surv-synth-med:latest
    environment:
      - ROCK_ID=default-1
      - ROCK_CLUSTER=default
      - ROCK_ADMINISTRATOR_NAME=${ROCK_ADMINISTRATOR_NAME}
      - ROCK_ADMINISTRATOR_PASSWORD=${ROCK_ADMINISTRATOR_PASSWORD}
````
## What does the directory structure look like?
The exact location of the files is up to you, but the structure of the folder could look like this:

```
project
│   docker-compose.yml   
│   .env
│ 
└───opal
│   │
│   └───work
│   └───fs
│   └───...
│   
└───data
    │   database files
    │   ...
```


## Who should be able to run Docker?
The use of the `docker` and `docker-compose` command should be restricted to users with `sudo` rights. This should be the default when installing Docker and we recommend not changing this.

## Which database, mongoDB or MySQL?
While MySQL is more familiar to many, we recommend mongoDB as it is simpler to set up

## Where do passwords go?
Passwords can be removed from the `docker-compose.yml` file and secured in a separate file called `.env`. This file should only be accessible by appropriate users. For example, set the owner to `root` and the permissions to `400`:
```
sudo chown root .env
sudo chmod 400 .env
```
Example `.env` file:
```
ROCK_ADMINISTRATOR_PASSWORD=password
ROCK_ADMINISTRATOR_NAME=administrator
ROCK_ADMINISTRATOR_USER=administrator
MYSQL_ROOT_PASSWORD=password
MYSQL_USER=opal
MYSQL_PASSWORD=password
OPAL_ADMINISTRATOR_PASSWORD=password
MYSQL_DATABASE=opal
MYSQLDATA_USER=opal
MYSQLDATA_PASSWORD=password
MONGO_USER=root
MONGO_PASSWORD=password
MONGO_INITDB_ROOT_USERNAME=root
MONGO_INITDB_ROOT_PASSWORD=password

```
## Can I change the passwords later?
Technically this is possible but it is not easy.

## How are back ups made?
You should back up the `opal` and `data` folders using you preferred method.



### INTRODUCTION

```https``` is used by Opal to communicate with clients over an encrypted connection. There are two possibilities for setting up ```https```.

The most secure option is to obtain a certificate signed by a Certification Authority (CA) and install this on your server, which is best practice used on websites that require secure communication. In addition to providing encrypted communication, signed certificates digitally bind a cryptographic key to an organisation's details. InterConnect uses these digital certificates to ensure that analysts and users are really connecting to the servers they want to connect to and not a server impersonating the owner/organisation. There is a small cost associated with obtaining a signed certificate, and there is some additional work to set up a DNS entry for your server to be able to use the certificate.

Alternatively, a self-signed certificate is generated and used by Opal by default. A copy of this can be sent to InterConnect technical support and placed in the certificate store on the InterConnect analysis server. This allows encrypted communication and improved security over blindly accepting a self-signed certificate, but is less secure than using a certificate signed by a CA.

### OBTAINING A CERTIFICATE SIGNED BY A CERTIFICATION AUTHORITY (PREFERRED)

Before performing these steps, a fully qualified domain name and DNS entry on the Internet are required.

1. Configure your server to use the fully qualified domain name by adding an entry to the ```/etc/hosts``` file
2. Obtain a signed certificate from a CA (the details of doing this will depend on the CA you use, InterConnect technical support can advise)
3. Depending on your CA, you may need to create a concatenated public key (certificate) from the identity certificate to the root certificate. Again, InterConnect technical support can provide specific assistance.
3. In Opal, navigate to the "Administration" page, and click on the "General" section.
4. Click on "Set Key Pair" and choose "Import key pair"
5. Paste the appropriate keys into the text boxes and click "Save"
6. Restart Opal ```sudo service opal restart``` 