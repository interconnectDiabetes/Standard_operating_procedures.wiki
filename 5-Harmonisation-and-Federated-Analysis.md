This section describes the steps that are necessary to implement harmonisation algorithms on the raw data to produce a harmonised dataset. This is the dataset that will be used for the federated analysis.

# HARMONISATION

Harmonisation requires the consortium agree on algorithms that, when applied to each dataset, will result in a common set of variables across all studies in the consortium. These algorithms are then coded in JavaScript on the server. Since writing the code in JavaScript is specialist knowledge, this can initially be done by the InterConnect team. To do this they will need a username that has sufficient permissions to set up the algorithms without being able to see the individual level data (higher privileges can be granted by the study).

## Set up Harmonisation User

The credentials for the Harmonisation user are added as follows:

1. Go to the “Administration” page, and click on “Users and Groups” section,
2. Click “Add User”, and select “Add user with password”,
3. Give the user the name: ```Harmonisation```,
4. Choose a password,
5. Inform the InterConnect technical support ([InterConnectSupport@mrc-epid.cam.ac.uk](mailto:InterConnectSupport@mrc-epid.cam.ac.uk)) of the password (password can be changed by the user afterwards).

## Give Harmonisation User Permissions

The Harmonisation user must be able to see the data dictionary and summaries of the study- specific table:

|||
|---|---|
|1. Go to the project page, _tables_ section and click on the table you created previously,|![5-1-2-1](https://cloud.githubusercontent.com/assets/8521654/19856391/24725dd6-9f71-11e6-8047-44736723d3ec.png)|
|2. This should take you to the overview of the table,|![5-1-2-2](https://cloud.githubusercontent.com/assets/8521654/19856393/247428e6-9f71-11e6-9b9a-14f395c46c99.png)|
|3. On the “Permissions” tab, click “Add Permission” and select “Add user permission…”, |![5-1-2-3](https://cloud.githubusercontent.com/assets/8521654/19856392/247386f2-9f71-11e6-8069-e1e280ffe204.png)|
|4. In the name field, type ```Harmonisation```,|![5-1-2-4](https://cloud.githubusercontent.com/assets/8521654/19856390/24724eae-9f71-11e6-80fb-d5b24e10bac4.png)|
|5. Leave the default* permission of “View dictionary and summaries” and save.|![5-1-2-5](https://cloud.githubusercontent.com/assets/8521654/19856389/247237ac-9f71-11e6-8887-b3c9eddb8d20.png)|

*depending on the agreement with the study, the permission “View dictionary and values” should be chosen instead

Then the Harmonisation user should be granted the permission to create a view in this project:

|||
|---|---|
|1. Go to the project page, _tables_ section,|![5-1-2-6](https://cloud.githubusercontent.com/assets/8521654/19856603/1a7e8056-9f72-11e6-91c9-63f9290e2d0d.png))|
|2. On the “Permissions” tab, click “Add Permission” and select “Add user permission”,|![5-1-2-7](https://cloud.githubusercontent.com/assets/8521654/19856604/1a7fe590-9f72-11e6-97e2-3763019c2d7c.png))|
|3. In the name field, type ```Harmonisation```, |![5-1-2-8](https://cloud.githubusercontent.com/assets/8521654/19856605/1a81de0e-9f72-11e6-830e-9c8f7707d091.png)|
|4. Leave the default permission of “Add table”, and save.|![5-1-2-9](https://cloud.githubusercontent.com/assets/8521654/19856602/1a655482-9f72-11e6-8219-ad1806231137.png)|

The view that will be added by the ```Harmonisation``` user will transform the variables of the study-specific table into the harmonised variables (without compromising the individual level data).

## Add a DataSHIELD User

This section only needs to be completed if a new user is required:

1. Go to the “Administration” page, and click on “Users and Groups” section,
2. Click “Add User”, and select “Add user with certificate”,
3. Give the user the name supplied by the InterConnect technical support,
4. Paste the certificate for that user (supplied by the InterConnect technical support) and save.

DataSHIELD users will need to be given permission to connect via DataSHIELD:

1. Go to the “Administration” page, and click on “DataSHIELD” section,
2. Click “Add Permission”, and select “Add user permission”,
3. Type the name chosen above in the name box,
4. Leave the default selection of “Use” and save.
## Give DataSHIELD users permission to analyse data

Now it is necessary to set up the permissions for the DataSHIELD user on the project (similar to when running the tests in Section 3):

1. Go to the project page, tables section,
2. Go the the harmonised table page,
3. On the “Permissions” tab, click “Add Permission” and select “Add user permission”,
4. Enter the name of the user,
5. Leave the default permission of “View dictionary and summaries”, and save.
