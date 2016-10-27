This section explains in details how to install and configure both Opal, R and a database application.
Opal will be used as the core data warehouse in your installation. Opal provides all the necessary tools to import, transform and describe data. Note that Opal is not a database: Opal needs to connect to a database application to store its data.

R provides a software environment for statistical computing and graphics. R will be used as a server: Opal will connect to this server to control remote accesses, push data to be analysed and retrieve results.
The instructions given assume that Opal, R and the database servers will be deployed on Ubuntu 14.04 LTS. These applications can also be installed on other Debian-like Linux distributions (Debian 7 for instance). Packages for Fedora-like Linux distributions (Fedora, CentOS 6 or 7) are also available: alternative installation instructions for these systems are provided as reference to the relevant installation guides.

Most of the following instructions and related information are taken from [Opal Server Administrator Guide](https://wiki.obiba.org/display/OPALDOC/Opal+Server+Administrator+Guide). Please refer to this online documentation for updated information.

#HARDWARE REQUIREMENTS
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
The following softwares must be installed on your server before you install Opal.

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

#### MYSQL INSTALLATION

MySQL database server can be installed using the following _apt_ command:

    sudo apt-get install mysql-server

Alternatively see [MySQL RPM Repository](http://dev.mysql.com/doc/mysql-repo-excerpt/5.6/en/linux-installation-yum-repo.html) instructions.

Finalise the installation by following the recommended [MySQL server configuration](https://wiki.obiba.org/display/OPALDOC/Databases+Administration#DatabasesAdministration-MySQLServerConfiguration).

## INSTALLATION OF OPAL

Latest Opal server installation recommendations are available online in the [Opal Installation
Guide](https://wiki.obiba.org/display/OPALDOC/Opal+Installation+Guide).

Once installed the Opal server is up and running (though not fully configured).

**Prerequisite:** The package ```apt-transport-https``` is required for OBiBa’s repository to communicate through HTTPS. If you don’t have it installed on your system, install it via:

```sudo apt-get install apt-transport-https```

Then run the following commands to register the OBiBa Debian packages repository where Opal and other tools lies and install Opal server:

    wget -q -O - https://pkg.obiba.org/obiba.org.key | sudo apt-key add -
    echo 'deb https://pkg.obiba.org stable/' | sudo tee /etc/apt/sources.list.d/obiba.list
    sudo apt-get update
    sudo apt-get install opal

Alternatively see [OBiBa RPM repository](http://www.obiba.org/pages/rpm/) instructions.

## CONFIGURATION, ADMINISTRATION AND EXECUTION OF OPAL

### OPTIONS FOR JAVA VIRTUAL MACHINE
Default configuration of Opal is usually not suitable for a production server. More specifically, the Opal application is allocated a maximum of 2GB of RAM by default which could be not enough for operating on large datasets.

To increase the allocated memory edit the file ```/etc/default/opal``` and modify the value
of ````JAVA_ARGS``` accordingly: ```-Xmx``` argument is to be changed for a higher value (at least 4GB).

Then restart Opal server for making the new settings effective:

    sudo service opal restart

### OPAL SERVICE LOG FILES

For troubleshooting, the log files to be inspected are located in ```/var/log/opal``` directory.

Opal offers many configuration possibilities (see Opal documentation for more details):

* Some are file-based (located in the folder ```/etc/opal```)
*Others are accessible from the web application interface (located at ```https://<host>:8443```)

# INSTALLING R SERVER

The R server consists of several pieces of software:
• ```R``` is the R language interpreter,
• ```Rserve``` is an R package that allows to start an R session from a distant connection,
• ```R Server Admin``` is a Java-based application that allows to start and stop ```Rserve``` from a distant connection.

The latest R server installation recommendations are available online in the [R Server Installation Guide](https://wiki.obiba.org/display/OPALDOC/R+Server+Installation+Guide).

## SOFTWARE REQUIREMENTS

| Software| Suggested Version| Use| Installation/Configuration|
| ------------- | ------------- | ------------- | ------------- |
| Java Runtime Environment| JRE 8.x  | Java runtime environment - needed to run Opal |[JRE 8 Ubuntu Installation Guide]() |
| R| >= 3.1.x| Statistical analysis engine| [R CRAN](http://cran.r-project.org/)|

## INSTALLATION OF R SERVER
A Debian package is provided to conveniently install all the softwares required to build an R server that is ready to be used by Opal.
The default R provided by the Linux distribution is not the latest one: the R Debian repository is to be added first.

    sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys E084DAB9
    echo 'deb https://cran.rstudio.com/bin/linux/ubuntu trusty/' | sudo tee /etc/apt/sources.list.d/cran.list
    sudo apt-get update

Then the R server installation is performed using the following commands:

    sudo apt-get install opal-rserver
    sudo service rserver restart

Once done, the R server should be up and running. Default settings are usually enough for Opal to connect to this server.

Alternatively see [CRAN RPM repository](https://cran.r-project.org/bin/linux/redhat/README) and [OBiBa RPM repository](http://www.obiba.org/pages/rpm/) instructions.

# SECURITY CONFIGURATION

Several servers are running on your system, but only a limited number of services should be
exposed. The communication to these services must be encrypted and can be restricted to a
limited set of clients.

The following firewall rules must be applied:

1. Allow HTTPS connections to Opal through the port ```8443``` (this port number can be
configured; a reverse proxy can also be setup),
2. Allow SFTP connections to Opal through the port ```8022``` (this firewall rule is optional, as
file upload can also be performed through ```HTTPS```),
3. Allow a limited set of external IP addresses to connect to the
host: ```131.111.251.165``` and ```131.111.251.227``` (for the analysis server and InterConnect
admin).

The other services (R and database servers) must not be exposed. Opal server will access them
locally.

Advanced security setting that can be considered is to restrict the supported encryption protocols and algorithms used by Opal server when communicating through ```HTTPS```. This can be achieved at Opal and/or Java levels. See Opal server documentation for more details.