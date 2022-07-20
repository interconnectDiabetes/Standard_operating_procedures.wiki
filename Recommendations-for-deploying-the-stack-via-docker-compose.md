The reference guide for [deploying the stack via docker-compose](https://opaldoc.obiba.org/en/dev/admin/installation.html#docker-image-installation) contains the bare minimum suitable for local sandboxing and experimentation. We suggest some additions to this for a longer term deployment. An example `docker-compose.yml` file with our recommendations is found at the end of this section

## Who can run Docker?
The use of the `docker` and `docker-compose` command should be restricted to users with `sudo` rights. This should be the default when installing Docker and we recommend not changing this.

## mongoDB or MySQL?
While MySQL is more familiar to many, we recommend mongoDB as it is simpler to set up

## Passwords in a protected .env file
Passwords can be removed from the `docker-compose.yml` file and secured in a separate file called `.env`. This file should only be accessible by appropriate users. For example, set the owner to `root` and the permissions to `400`:

````
sudo chown root .env
sudo chmod 400 .env
````

## AUTHENTICATION SERVER SETTINGS

Opal users can be managed centrally from an InterConnect server, although permissions for these users are set locally for each Opal instance. In this section we will edit the Opal configuration file to connect to the authentication server.

1. Edit the Opal config file:

   ```sudo vim /etc/opal/opal-config.properties```

2. In the appropriate section, set the following values:

   ```##
   # Obiba Authentication Realm for single sign-on support
   ##
   
   # Agate server URL
   org.obiba.realm.url=https://studies.interconnect-diabetes.eu/authenticate
   
   # Opal server identification
   org.obiba.realm.service.name=opal
   org.obiba.realm.service.key=opal
   ```

3. Restart Opal:

   ```
   sudo service opal restart
   ```

## HTTPS SETTINGS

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