In this section are instructions for cohorts to set up a test dataset on their server that we can test against.

The tests you will perform on Opal are quite simple:

1. You will upload a test dataset in Opal. This will ensure that Opal is correctly configured, that it is properly connected to its database, and that it can be administered through its web interface.
2. You will make some calculations on this dataset from a distant computer. These calculations will be made using R, and success of this testing will guarantee that R Server Admin is properly installed.

# GETTING THE TEST DATASET
The test dataset (generated data) to be downloaded is [LifeLines.sav](http://wiki.obiba.org/download/attachments/23920726/LifeLines.sav?version=3&amp;modificationDate=1374072365000&amp;api=v2).

# SETUP THE DATA FOR TESTING
Opal’s administrative web interface can be accessed with any modern web browser by pointing it
to:

    https://<host>:8443

where ```<host>``` is the IP address or the host name where Opal is located on the network.

## CONFIGURING THE DATABASES

Before proceeding, Opal storage databases have to be configured. If you already done this, go
to the next section.

Otherwise, for being fully operational, Opal requires to register two databases (that can be located in the same database server): one for the participant identifiers and one for their data.

First, prepare the databases in the database server:
* One with name ```opal_ids```
* One with name ```opal_data```

Create a user with administrator privileges on these databases. See [MongoDB Database Creation](http://wiki.obiba.org/display/OPALDOC/Databases+Administration#DatabasesAdministration-MongoDB) or [MySQL Database Creation](http://wiki.obiba.org/display/OPALDOC/Databases+Administration#DatabasesAdministration-MySQLServerConfiguration) instructions for more details.

Then databases registration is done as follows:
1. Login as an administrator in Opal web interface,
2. A "Post-Install Configuration" page is displayed allowing to set up the Opal databases,
3. In the "Identifiers Database" section, click on "Register" and select the database type of
your choice (“SQL” or “MongoDB”).
4. Input information for the database: provide the name of the database along with
connection information (URL, username and password) and save the settings.
Page 9
5. Do the same for the “Data Databases” (the database URL must be different from the one
for the identifiers).

## UPLOADING DATA FOR TESTING

Some test data will be imported from a file. This file needs to be accessible from the Opal server. For that purpose, Opal has a "file system" where the data files can be uploaded.

From the "Dashboard" page, click on "Manage Files":

1. Navigate to the directory where the data file will be uploaded.
2. Click on the "Upload" button; this will open a "File Upload" window which allows you to select a file to upload from your computer.
3. Click on "Choose File" and select the LifeLines.sav file you have saved at section 2.1. Once done, click on the "Upload" button.
___
Since LifeLines.sav is an SPSS file, it includes both the data dictionary (i.e. variable coding and
labels) and the participant data.
___