This section describes the steps that are necessary to implement harmonisation algorithms on the raw data to produce a harmonised dataset. This is the dataset that will be used for the federated analysis.

# HARMONISATION

Harmonisation requires the consortium agree on algorithms that, when applied to each dataset, will result in a common set of variables across all studies in the consortium. These algorithms are then coded in JavaScript on the server. Since writing the code in JavaScript is specialist knowledge, this can initially be done by the InterConnect team. To do this they will need a username that has sufficient permissions to set up the algorithms without being able to see the individual level data (higher privileges can be granted by the study). Please contact the InterConnect technical team to arrange which usernames should be used.

## Create view to hold the harmonised data

Now a view of the data must be created, where the study-specific variables will be transformed into the harmonised variables (without compromising the individual level data). Permission to edit the dictionary and view the summaries is given to harmonisation users, and permission to view summaries is given to DataSHIELD users. Note that some users may be both harmonisation and DataSHIELD users.

|||
|---|---|
|1. Go to the project page, _tables_ section,|![5-1-2-6](https://cloud.githubusercontent.com/assets/8521654/19856603/1a7e8056-9f72-11e6-91c9-63f9290e2d0d.png)|
|2. Click the Add Table button and choose “Add view…”,|![image](https://cloud.githubusercontent.com/assets/8521654/22739615/3fcd9910-ee04-11e6-8d57-8eeecbe89ba3.png)|
|3. In the name field, type a name for the view (you could append '_harm' to your previous table name), |![image](https://cloud.githubusercontent.com/assets/8521654/22739670/8438bd00-ee04-11e6-91d9-5a8f118ce8a5.png)|
|4. Start typing the name of the data table you created in section 4. An autocomplete dropdown should appear and you can click on your table. Then click "Save" and the view will be created|![image](https://cloud.githubusercontent.com/assets/8521654/22739733/dc26ddbc-ee04-11e6-9d45-526701bde1e2.png)|

## Give Harmonisation Users Permissions

The Harmonisation users must be able to edit the data dictionary and view summaries both for the raw data table created in section 4, and the harmonised view created above:

|||
|---|---|
|1. Go to the project page, _tables_ section and click on the table you created previously,|![5-1-2-1](https://cloud.githubusercontent.com/assets/8521654/19856391/24725dd6-9f71-11e6-8047-44736723d3ec.png)|
|2. This should take you to the overview of the table,|![5-1-2-2](https://cloud.githubusercontent.com/assets/8521654/19856393/247428e6-9f71-11e6-9b9a-14f395c46c99.png)|
|3. On the “Permissions” tab, click “Add Permission” and select “Add user permission…”, |![5-1-2-3](https://cloud.githubusercontent.com/assets/8521654/19856392/247386f2-9f71-11e6-8069-e1e280ffe204.png)|
|4. In the name field, type ```Harmonisation```,|![5-1-2-4](https://cloud.githubusercontent.com/assets/8521654/19856390/24724eae-9f71-11e6-80fb-d5b24e10bac4.png)|
|5. Change the default* permission to “Edit dictionary and view summaries” and save.|![5-1-2-5](https://cloud.githubusercontent.com/assets/8521654/21964095/a5866248-db3d-11e6-8107-1905c87b226b.png)|
|6. Repeat this process on the harmonised view you created above||

*depending on the agreement with the study, a different permission may be required

## Set analysis permissions on harmonised data

Contact InterConnect technical support to obtain the usernames that will need to be given permission to run analyses on the data. These DataSHIELD users will need to be given permission to connect via DataSHIELD:

1. Go to the “Administration” page, and click on “DataSHIELD” section,
2. Click “Add Permission”, and select “Add user permission”,
3. Type the name of a user in the name box,
4. Leave the default selection of “Use” and save.
5. Repeat for other users as required

## Give DataSHIELD users permission to analyse data

Now it is necessary to set up the permissions for the DataSHIELD users on the project (similar to when running the tests in Section 3):

1. Go to the project page, tables section,
2. Go the harmonised view page that you created above,
3. On the “Permissions” tab, click “Add Permission” and select “Add user permission”,
4. Enter the name of the user,
5. Leave the default permission of “View dictionary and summaries”, and save.
6. Repeat as required.
