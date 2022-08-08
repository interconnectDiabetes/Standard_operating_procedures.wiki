# Overview

This section will explain how to prepare data that will be uploaded to Opal.

The following steps will be explained:

1. Preparing a data file for the variables that are required to generate the harmonized variables
2. Preparing a data dictionary to describe the data and allow an empty table to be generated in Opal 
3. Creating a project in Opal
4. Creating an empty table in the project by uploading the data dictionary
5. Populating the empty table by uploading and importing the data file
6. Creating a view of the data for harmonisation
7. Setting permissions for harmonisation and analysis

Note that for data that is available in the SPSS, SAS or Stata formats, the dictionary and data can be contained in a single file. This reduces the amount of work that needs to be done. **Therefore we strongly recommend that you don't use the CSV format**

# Prepare data file

## Study specific variables

For your study, a list of study-specific variables will be supplied to you based on the mapping protocol developed by the harmonisation working group. 

These are the variables that need to be uploaded to Opal and will need to be in your data file. The mapping protocol will then convert these study-specific variables into the harmonised variables. 

## Data File Type

The following formats are available for data import:

* **SPSS** source file must be a valid non-compressed binary file with a .sav extension. In Opal an SPSS file represents a table and its variables are used as the table's data dictionary. An Opal compatible SPSS file must have its first variable represent the **anonymous** identifiers. If this is not the case, before a file import, the identifier variable must be moved to the first position of the SPSS variable sheet. If you are an SPSS user, then this method is much quicker than preparing separate data and data dictionary files.

* **Stata** source file must be a valid Stata file with suffix .dta. An Opal compatible Stata file must have its first variable represent the **anonymous** identifiers. If this is not the case, before a file import, the identifier variable must be moved to the first position of the dataset.

* **SAS** source file must be a valid SAS file with suffix .sas7bdat. To capture category labelling, a corresponding .sas7bcat file is required. An Opal compatible SAS file must have its first variable represent the **anonymous** identifiers. If this is not the case, before a file import, the identifier variable must be moved to the first position of the dataset.

* **CSV** is a “delimiter separated values” text file format. In the first row are the variable names, subsequent rows are the participant values. The first column is expected to be the **anonymous** participant identifier. **Note that this format requires a separate dictionary file to be generated (see below). InterConnect technical support can provide examples and help you generate these files**


## Manage data inconsistencies and create clean data sets

Before creating the data file it is sensible to run diagnostic checks on the data. Otherwise, if problems are not discovered until later, then more work will have to be redone.

#### a) Run Descriptive Statistics

Data distribution and variables’ associations should be tested to ensure data quality. Data should be checked for odd distributions (e.g. 92% missing values for income), impossible ranges (e.g. sleeping more than 24 hours per day), and contradictory values (e.g. age of onset of diabetes is higher than the actual age of participant). The data should also conform to the questionnaire flow taking into consideration all skip patterns.

#### b) Manage Problematic Values and Document Decisions

Management of the problematic values is context specific. It is recommended that a local group reviews each case and recommends solution strategies. All data cleaning decisions should be transparent and well documented to be provided to the harmonization working group.

#### c) Manage Problematic Characters

It is recommended that you perform the following checks to avoid problems later in the process:

* Missing values cannot be indicated through the use of a full stop (.) as this is interpreted as a decimal value of 0.0. It is preferable to use a missing indicator such as -9999.

* Check variable names for leading or trailing spaces, and remove these. The TRIM function in Excel can be useful for this.

# Create new project

In Opal, a project is the workspace for managing tables of data. Opal can support several projects and each project can have many tables. If you have not already created a project, is required to create one before importing data into Opal.

1. Go to the "Projects" page.
2. Add a Project by clicking on the "Add Project" button. Then, in the "Add Project" popup window,

   a. Enter a suitable name in the name field (e.g. XYZ_DIAB_CHILD for a project for study XYZ that will investigate diabetes in children),

   b. Select the database you created in section 2 as the project’s data store,

   c. Save the project.


# Uploading data in to Opal - SPSS, SAS and Stata

### This section is not relevant if your data are in CSV and separate data dictionary format - please see the next section

Log into Opal and use the following steps:

|||
|---|---|
|1. Go to the project page that you created previously,|![4-5-3-01](https://cloud.githubusercontent.com/assets/8521654/19857886/53348a6c-9f77-11e6-83c9-d4cfabd9a190.PNG)|
|2. Click on the "Import" button to open the "Import Data" window,|![4-5-3-02](https://cloud.githubusercontent.com/assets/8521654/19857888/5350d852-9f77-11e6-94af-6a4060f200d3.PNG)|
|3. For the "Data Format" drop-down, select "SPSS", "SAS" or "Stata" option and click on the "Next" button. Note that for options followed by (R) you will need the tidyverse R package installed - see Prerequisite above.|![4-5-3-03](https://cloud.githubusercontent.com/assets/8521654/19857889/53557bbe-9f77-11e6-80a2-feb800c8119d.PNG)|
|4. Click "Browse", navigate to your user's home folder and select “Upload” to upload your data file. NOTE: **Do not** upload the data to the project folder or it will be visible to all users,|![4-5-3-04](https://cloud.githubusercontent.com/assets/8521654/19857891/5359492e-9f77-11e6-90b2-6a8cadb5a366.PNG)|
|5. Select the uploaded file, click “Select” and then “Next”,|![4-5-3-05](https://cloud.githubusercontent.com/assets/8521654/19857890/5355eb1c-9f77-11e6-9d56-60fe060f524c.PNG)|
|6. Click on the "Next" button so that you skip the "Import Data" step (no need to enter a table name).|![4-5-3-06](https://cloud.githubusercontent.com/assets/8521654/19857892/535da6fe-9f77-11e6-829d-770ff2230b89.PNG)|
|7. Tick the checkbox to the left of your table and click on the "Next" button.|![4-5-3-07](https://cloud.githubusercontent.com/assets/8521654/19857887/534edbce-9f77-11e6-828f-2f61f97141fc.PNG)|
|8. Click on the "Next" button.|![4-5-3-08](https://cloud.githubusercontent.com/assets/8521654/19857894/53617f40-9f77-11e6-8624-adce2d164f2a.PNG)|
|9. Click on the "Finish" button. The upload process is now complete!|![4-5-3-09](https://cloud.githubusercontent.com/assets/8521654/19857893/536030fe-9f77-11e6-92a2-77523711f6a3.PNG)|

# Uploading data in to Opal - CSV

See the [Appendix](https://github.com/interconnectDiabetes/Standard_operating_procedures/wiki/09-Appendix---uploading-data-in-CSV-format)

# Harmonisation

Harmonisation requires the consortium agree on algorithms that, when applied to each dataset, will result in a common set of variables across all studies in the consortium. These algorithms are then coded in JavaScript on the server. Since writing the code in JavaScript is specialist knowledge, this can initially be done by the InterConnect team. To do this they will need a username that has sufficient permissions to set up the algorithms without being able to see the individual level data (higher privileges would allow individual data to be seen). In Opal terminology, the raw data are held in the table (created in the steps above) and the harmonised data are held in a view (created in the steps below). To complete harmonisation, we need permissions to work with the raw data (table) and harmonised data (view).

![harmonisation](https://user-images.githubusercontent.com/8521654/182142631-260039d6-ec8f-441f-9ec2-d7f66c05847c.png)


## Create view to hold the harmonised data

Now a view of the data must be created, where the study-specific variables will be transformed into the harmonised variables (without compromising the individual level data). Permission to edit the dictionary and view the summaries is given to harmonisation users, and permission to view summaries is given to DataSHIELD users. Note that some users may be both harmonisation and DataSHIELD users.

|||
|---|---|
|1. Go to the project page, _tables_ section,|![5-1-2-6](https://cloud.githubusercontent.com/assets/8521654/19856603/1a7e8056-9f72-11e6-91c9-63f9290e2d0d.png)|
|2. Click the Add Table button and choose “Add view…”,|![image](https://cloud.githubusercontent.com/assets/8521654/22739615/3fcd9910-ee04-11e6-8d57-8eeecbe89ba3.png)|
|3. In the name field, type a name for the view (you could append '_harm' to your previous table name), |![image](https://user-images.githubusercontent.com/8521654/45159272-3bdd1200-b1de-11e8-884f-a5d3ba17db5a.png)|
|4. Select the raw data table from the dropdown and click "Add". Then click "Save" and the view will be created|![image](https://user-images.githubusercontent.com/8521654/45159224-1f40da00-b1de-11e8-97d8-f16778d1e498.png)||

## Creating users

It is necessary to create log in accounts for other users so that they can have access to summary data and perform analyses.

|||
|---|---|
|1. Go to the administration page, _Users & Groups_ section and click on the table you created previously when uploading your data,|![image](https://user-images.githubusercontent.com/8521654/183374087-7db0d04e-6753-4b52-987c-819117377708.png)|
|2. Click _Add user_ and then choose _Add user with password..._|![image](https://user-images.githubusercontent.com/8521654/183374421-5bea8b1e-55de-46ed-8095-66584129021f.png)|
|3. Enter a user name and password (group not required) |![image](https://user-images.githubusercontent.com/8521654/183374613-87de3001-c794-4a7b-949a-8d94e3f2e411.png)|
|4. Click _Save_ and repeat for other users|![image](https://user-images.githubusercontent.com/8521654/183374747-9d693bc6-6c85-443a-9d4a-a3cabfd5c58b.png)||

## Give Users Permissions to create harmonised views

In this section you set the permissions of users so that they can create a harmonised view of the raw data:

|||
|---|---|
|1. Go to the project page, _tables_ section|![5-1-2-1](https://cloud.githubusercontent.com/assets/8521654/19856391/24725dd6-9f71-11e6-8047-44736723d3ec.png)|
|2. On the “Permissions” tab, click “Add Permission” and select “Add user permission…”, |![image](https://user-images.githubusercontent.com/8521654/183378062-d3c359cc-491a-4f5a-8737-0daf1d8f83a2.png)|
|3. In the name field, type the name of the first user,|![image](https://user-images.githubusercontent.com/8521654/183378341-50974050-2ff8-4d6c-b64f-c0b40c08a3cd.png)|
|5. Change the permission to “Add table” and save. **IMPORTANT** Please repeat this process for each user who will be working on harmonisation|![image](https://user-images.githubusercontent.com/8521654/183378543-e0089506-63e5-4dca-9656-b5ebc560b3e4.png)||

## Give Users Permissions to Edit Data Dictionary and View Summaries

In this section you set the permissions of users who will write the harmonisation code. The users must be able to edit the data dictionary **and** view summaries both for the raw data table, and the harmonised view created above:

|||
|---|---|
|1. Go to the project page, _tables_ section and click on the table you created previously when uploading your data,|![5-1-2-1](https://cloud.githubusercontent.com/assets/8521654/19856391/24725dd6-9f71-11e6-8047-44736723d3ec.png)|
|2. This should take you to the overview of the table,|![5-1-2-2](https://cloud.githubusercontent.com/assets/8521654/19856393/247428e6-9f71-11e6-9b9a-14f395c46c99.png)|
|3. On the “Permissions” tab, click “Add Permission” and select “Add user permission…”, |![5-1-2-3](https://cloud.githubusercontent.com/assets/8521654/19856392/247386f2-9f71-11e6-8069-e1e280ffe204.png)|
|4. In the name field, type the name of the first user,|![5-1-2-4](https://cloud.githubusercontent.com/assets/8521654/19856390/24724eae-9f71-11e6-80fb-d5b24e10bac4.png)|
|5. Change the default* permission to “Edit dictionary and view summaries” and save. **IMPORTANT** Please repeat this process for each user on the raw data table, *and* then on the harmonised view you created above|![5-1-2-5](https://cloud.githubusercontent.com/assets/8521654/21964095/a5866248-db3d-11e6-8107-1905c87b226b.png)||

*depending on the agreement with the study, a different permission may be required

## Set analysis permissions on harmonised data

In this section we set permissions for the usernames that will need to run analyses on the data. These DataSHIELD users will need to be given permission to connect via DataSHIELD:

1. Go to the “Administration” page, and click on “DataSHIELD” section,
2. Click “Add Permission”, and select “Add user permission”,
3. Type the name of a user in the name box,
4. Leave the default selection of “Use” and save.
5. Repeat for other users as required
