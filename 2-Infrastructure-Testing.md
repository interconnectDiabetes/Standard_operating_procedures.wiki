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
5. Do the same for the “Data Databases” (the database URL must be different from the one
for the identifiers).

## UPLOADING DATA FOR TESTING

Some test data will be imported from a file. This file needs to be accessible from the Opal server. For that purpose, Opal has a "file system" where the data files can be uploaded.

From the "Dashboard" page, click on "Manage Files":

1. Navigate to the directory where the data file will be uploaded.
2. Click on the "Upload" button; this will open a "File Upload" window which allows you to select a file to upload from your computer.
3. Click on "Choose File" and select the LifeLines.sav file you have saved previously. Once done, click on the "Upload" button.

___
Since LifeLines.sav is an SPSS file, it includes both the data dictionary (i.e. variable coding and
labels) and the participant data.
___

## CREATE A PROJECT AND IMPORT DATA

In Opal, a project is the workspace for managing data. It is required to create a project before importing data into Opal.

1. Go to the "Projects" page.
2. Add a Project by clicking on the "Add Project" button. Then, in the "Add Project" popup
window,
   * Enter test in the name field,
   * Select the database you created previously as the project’s data store,
   * Save the project.

Then import data into this project.

1. Go to the test project page, _tables_ section,
2. Click on the "Import" button to open the "Import Data" window.
3. For the "Data Format" drop-down, select "SPSS" option and click on the "Next" button.
4. Under "Data File", click "Browse" to select (tick) the ```LifeLines.sav``` file, then click on "Select".
5. Click on the "Next" button so that you skip the "Configure data import" step.
6. Tick the checkbox to the left of the ```LifeLines``` table and click on the "Next" button.
7. You can review the data for the table ```LifeLines``` to be imported, then click on the "Next" button.
8. Keep the default setting for data file archiving and click on the "Finish" button.

You can follow the import task progress by going to the tasks section of the project page. Once
importation is completed successfully, the ```LifeLines``` table should appear in the tables section
of the project page.

# TEST THE R SERVER WITH TEST DATA
You will use the data you imported in the previous section in order to test whether the R Server is correctly installed and works correctly with Opal.

From the shell prompt of the server, start the R console:

    R

The following R script should be executed without errors (make sure to change in this script the administrator’s password with the one of your server):

    # Load Opal R library
    require('opal')
    # Then, create an opal object with the login information
    # Change the login credentials and url with the appropriate values!
    o <- opal.login(username = 'administrator', password = 'password', url = 'https://localhost:8443')
    # To verify if the connexion with Opal works,
    # get the list of all projects
    opal.datasources(o)
    # Assign the content of the LifeLines table (from the test project)
    # into a data frame in a R session of the R server
    opal.assign(o,'D','test.LifeLines', missings = TRUE)
    # Get the summary of this data frame from the remote R session
    opal.execute(o,'summary(D)')
    # Terminate the remote R session
    opal.logout(o)

The expected output result from the data frame summary command is:


    GESLACHT    GEWICHT           LENGTE      HEALTH17A1 HEALTH17B1 HEALTH17D1
    1:2551   Min.   : 31.00   Min.   :144.2   1: 425     1:   0     1:4666
    2:2473   1st Qu.: 66.94   1st Qu.:172.2   2:4599     2:5024     2:   0
             Median : 76.08   Median :178.5              3:   0     3: 150
             Mean   : 76.20   Mean   :178.6              4:   0     4: 208
             3rd Qu.: 85.42   3rd Qu.:184.9                         5:   0
             Max.   :130.68   Max.   :210.5
         DBPa        SMK11    SMK31        SMK4A1       SMK4A21
    Min.   : 39.00   1: 997   1: 811   Min.   : 0.000   1: 708
    1st Qu.: 71.00   2:4027   2:4213   1st Qu.: 0.000   2:  58
    Median : 80.00                     Median : 2.000   3:4258
    Mean   : 79.78                     Mean   : 3.915
    3rd Qu.: 88.00                     3rd Qu.: 7.000
    Max.   :126.00                     Max.   :24.000
