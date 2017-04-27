# HARDWARE REQUIREMENTS
Although it is possible to install Opal, R and the database applications on different machines, this documentation assumes that these different software will be installed on the same host. As a consequence the hardware requirements must satisfy the combination of these three applications.

| Component  | Requirement |
| ------------- | ------------- |
| CPU  | Recent server-grade or high-end consumer-grade processor  |
| Memory (RAM)  | 8GB required, >= 16GB recommended  |
| Disk space| 10GB of free disk space required*|

_* The required disk space varies in function of the number of participants (and variables) in the datasets. For most studies it is recommended to have 50GB unless this is prohibitively expensive._

Note that R is a single-threaded application and having CPUs with multi-cores will not make R computations faster: the performance of a single CPU core should be as good as possible.
Note also that R works in memory, then make sure the server has enough RAM for satisfying R needs without affecting too much the other applications. The recommended RAM size then should be adjusted depending on the size of the datasets and the type of statistical analysis that will be conducted (and the number of researchers running analysis simultaneously).

# INSTALLING OPAL SERVER
This section is about installing both Opal and an associated database application.

## SOFTWARE REQUIREMENTS
The following software must be installed on your server before you install Opal.

**Note:** At least one database management system must be installed. It can be either [MongoDB](https://www.mongodb.com/), [MySQL](https://www.mysql.com/) or both. Unless you have specific needs or constraints, MongoDB is recommended.

| Software| Suggested Version| Use| Installation/Configuration|
| ------------- | ------------- | ------------- | ------------- |
| Java Runtime Environment| JRE 8.x  | Java runtime environment - needed to run Opal |[JRE 8 Ubuntu Installation Guide]() |
| MySQL| >= 5.5.x  | Databasemanagement system - stores data imported into Opal | [MySQL Database Configuration] (https://wiki.obiba.org/display/OPALDOC/Databases+Administration#DatabasesAdministration-MySQL)|
| MongoDB| >= 2.6.x  |Databasemanagement system - stores data imported into Opal |[MongoDB Database](https://wiki.obiba.org/display/OPALDOC/Databases+Administration#DatabasesAdministration-MongoDB) |

### INSTALLATION OF JAVA

Using _apt_, you can install Java 8 via the following sequence of commands:

    sudo add-apt-repository ppa:webupd8team/java
    sudo apt-get update
    sudo apt-get install oracle-java8-installer

Alternatively download [Oracle Java RPM package](http://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html).

### INSTALLATION OF THE DATABASE

One database server is required for Opal server to be able to operate. It is your choice to install MySQL or MongoDB. Due to the data schema used by Opal for storing data in the database, MongoDB is known to be better for large datasets.

##### MONGODB INSTALLATION [RECOMMENDED]

MongoDB is the recommended database engine.
See detailed [MongoDB Ubuntu Installation Guide](https://docs.mongodb.com/master/tutorial/install-mongodb-on-ubuntu/) that can be summarized as follows:

    sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 7F0CEB10
    echo 'deb http://repo.mongodb.org/apt/ubuntu trusty/mongodb-org/3.0 multiverse' | sudo tee /etc/apt/sources.list.d/mongodb.list
    sudo apt-get update
    sudo apt-get install -y mongodb-org

Alternatively see [MongoDB RedHat/CentOS Installation Guide](http://docs.mongodb.org/master/tutorial/install-mongodb-on-red-hat/).

___
Opal requires two databases (that can be located in the same database server): one for the participant identifiers and one for their data.

These do not have to be created in advance: you could just configure the databases in Opal at a later stage. However, **it is recommended the access to the databases is restricted**, although this process has a few more steps. See [MongoDB Database Creation](http://wiki.obiba.org/display/OPALDOC/Databases+Administration#DatabasesAdministration-MongoDB) or [MySQL Database Creation](http://wiki.obiba.org/display/OPALDOC/Databases+Administration#DatabasesAdministration-MySQLServerConfiguration) instructions for more details.
___

#### MYSQL INSTALLATION

MySQL database server can be installed using the following _apt_ command:

    sudo apt-get install mysql-server

Alternatively see [MySQL RPM Repository](http://dev.mysql.com/doc/mysql-repo-excerpt/5.6/en/linux-installation-yum-repo.html) instructions.

Finalise the installation by following the recommended [MySQL server configuration](https://wiki.obiba.org/display/OPALDOC/Databases+Administration#DatabasesAdministration-MySQLServerConfiguration).

## INSTALLATION OF OPAL

<!-- Latest Opal server installation recommendations are available online in the [Opal Installation
Guide](https://wiki.obiba.org/display/OPALDOC/Opal+Installation+Guide). --> 



**Prerequisite:** The package ```apt-transport-https``` is required for OBiBa’s repository to communicate through HTTPS. If you don’t have it installed on your system, install it via:

```sudo apt-get install apt-transport-https```

Then run the following commands to register the OBiBa Debian packages repository where Opal and other tools are hosted, and to install Opal server:

    wget -q -O - https://pkg.obiba.org/obiba.org.key | sudo apt-key add -
    echo 'deb https://pkg.obiba.org stable/' | sudo tee /etc/apt/sources.list.d/obiba.list
    sudo apt-get update
    sudo apt-get install opal

Alternatively see [OBiBa RPM repository](http://www.obiba.org/pages/rpm/) instructions.

Once installed the Opal server is up and running (though not fully configured).

## CONFIGURATION, ADMINISTRATION AND EXECUTION OF OPAL

### OPTIONS FOR JAVA VIRTUAL MACHINE

Default configuration of Opal is usually not suitable for a production server. More specifically, the Opal application is allocated a maximum of 2GB of RAM by default which could be not enough for operating on large datasets.

To increase the allocated memory edit the file ```/etc/default/opal``` and modify the value
of ```JAVA_ARGS``` accordingly: ```-Xmx``` argument is to be changed for a higher value (at least 4GB).

Then restart Opal server for making the new settings effective:

    sudo service opal restart

### OPAL SERVICE LOG FILES

For troubleshooting, the log files to be inspected are located in ```/var/log/opal``` directory.

Opal offers many configuration possibilities (see Opal documentation for more details):

* Some are file-based (located in the folder ```/etc/opal```)
* Others are accessible from the web application interface (located at ```https://<host>:8443```)

# INSTALLING R SERVER

The R server consists of several pieces of software:
* ```R``` is the R language interpreter,
* ```Rserve``` is an R package that allows to start an R session from a distant connection,
* ```R Server Admin``` is a Java-based application that allows to start and stop ```Rserve``` from a distant connection.

The latest R server installation recommendations are available online in the [R Server Installation Guide](https://wiki.obiba.org/display/OPALDOC/R+Server+Installation+Guide).

## SOFTWARE REQUIREMENTS

| Software| Suggested Version| Use| Installation/Configuration|
| ------------- | ------------- | ------------- | ------------- |
| Java Runtime Environment| JRE 8.x  | Java runtime environment - needed to run Opal |[JRE 8 Ubuntu Installation Guide]() |
| R| >= 3.1.x| Statistical analysis engine| [R CRAN](http://cran.r-project.org/)|

## INSTALLATION OF R SERVER

A Debian package is provided to conveniently install all the software required to build an R server that is ready to be used by Opal.
The default R provided by the Linux distribution is not the latest one: the R Debian repository needs to be added first.

    sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys E084DAB9
    echo 'deb https://cran.rstudio.com/bin/linux/ubuntu trusty/' | sudo tee /etc/apt/sources.list.d/cran.list
    sudo apt-get update

Then the R and R server installation is performed using the following commands:

    sudo apt-get install r-base r-base-dev
    sudo apt-get install opal-rserver
    sudo service rserver restart
    sudo apt-get update

Alternatively see [CRAN RPM repository](https://cran.r-project.org/bin/linux/redhat/README) and [OBiBa RPM repository](http://www.obiba.org/pages/rpm/) instructions.


## INSTALLATION OF RSERVE PACKAGES

Rserve is a R package that needs to be installed. This can be done within R by using the CRAN ```install``` command :

    sudo R

then within the R console:

    install.packages(c('Rserve', 'opal', 'ggplot2', 'opaladdons'), repos=c('http://cran.rstudio.com/', 'http://cran.obiba.org'), dependencies=TRUE)

Exit R with 

    quit()

# SECURITY CONFIGURATION

## FIREWALL SETTINGS

Several servers are running on your system, but only a limited number of services should be
exposed. The communication to these services must be encrypted and can be restricted to a
limited set of clients.

The following firewall rules must be applied:

1. Allow HTTPS connections to Opal through the port ```8443``` (this port number can be
configured; a reverse proxy can also be setup),
2. Allow SFTP connections to Opal through the port ```8022``` (this firewall rule is optional, as
file upload can also be performed through ```https```),
3. Allow a limited set of external IP addresses to connect to the
host: ```131.111.251.165```, ```131.111.251.227``` and ```131.111.251.99``` (for the analysis server and InterConnect
admin).

The other services (R and database servers) must not be exposed externally. Opal server will access them
locally.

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

### PROVIDING SELF SIGNED CERTIFICATE TO INTERCONNECT


## Downloading the Certificate from Opal

The self signed certificate can be downloaded the Opal web interface:

1.  Access the Administration page through the Dashboard.
![adga](https://cloud.githubusercontent.com/assets/3254542/22337814/c9365d9e-e3dd-11e6-838f-3f7f527c9a71.JPG)

2. Within the Administration dashboard click on General Settings.
![generalsettings](https://cloud.githubusercontent.com/assets/3254542/22336946/b1912356-e3db-11e6-89c8-4ad504038d5d.PNG)

3. Once inside the public certificate can be downloaded.
![downloadcert](https://cloud.githubusercontent.com/assets/3254542/22337098/11a54358-e3dc-11e6-874f-18fe85158938.PNG)

Please send this file to the InterConnect Technical Team.