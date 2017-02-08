This section describes the steps that are necessary to implement harmonisation algorithms on the raw data to produce a harmonised dataset. This is the dataset that will be used for the federated analysis.

# HARMONISATION

Harmonisation requires the consortium agree on algorithms that, when applied to each dataset, will result in a common set of variables across all studies in the consortium. These algorithms are then coded in JavaScript on the server. Since writing the code in JavaScript is specialist knowledge, this can initially be done by the InterConnect team. To do this they will need a username that has sufficient permissions to set up the algorithms without being able to see the individual level data (higher privileges can be granted by the study). Please contact the InterConnect technical team to arrange which usernames should be used.

## Give Harmonisation User Permissions

The Harmonisation user must be able to see the data dictionary and summaries of the study- specific table:

|||
|---|---|
|1. Go to the project page, _tables_ section and click on the table you created previously,|![5-1-2-1](https://cloud.githubusercontent.com/assets/8521654/19856391/24725dd6-9f71-11e6-8047-44736723d3ec.png)|
|2. This should take you to the overview of the table,|![5-1-2-2](https://cloud.githubusercontent.com/assets/8521654/19856393/247428e6-9f71-11e6-9b9a-14f395c46c99.png)|
|3. On the “Permissions” tab, click “Add Permission” and select “Add user permission…”, |![5-1-2-3](https://cloud.githubusercontent.com/assets/8521654/19856392/247386f2-9f71-11e6-8069-e1e280ffe204.png)|
|4. In the name field, type ```Harmonisation```,|![5-1-2-4](https://cloud.githubusercontent.com/assets/8521654/19856390/24724eae-9f71-11e6-80fb-d5b24e10bac4.png)|
|5. Change the default* permission to “Edit dictionary and view summaries” and save.|![5-1-2-5](https://cloud.githubusercontent.com/assets/8521654/21964095/a5866248-db3d-11e6-8107-1905c87b226b.png)|

*depending on the agreement with the study, a different permission may be required

Then the Harmonisation user should be granted the permission to create a view in this project:

|||
|---|---|
|1. Go to the project page, _tables_ section,|![5-1-2-6](https://cloud.githubusercontent.com/assets/8521654/19856603/1a7e8056-9f72-11e6-91c9-63f9290e2d0d.png))|
|2. On the “Permissions” tab, click “Add Permission” and select “Add user permission”,|![5-1-2-7](https://cloud.githubusercontent.com/assets/8521654/19856604/1a7fe590-9f72-11e6-97e2-3763019c2d7c.png))|
|3. In the name field, type the name of the user(s) that was agreed with the InterConnect team, |![5-1-2-8](https://cloud.githubusercontent.com/assets/8521654/19856605/1a81de0e-9f72-11e6-830e-9c8f7707d091.png)|
|4. Leave the default permission of “Add table”, and save.|![5-1-2-9](https://cloud.githubusercontent.com/assets/8521654/19856602/1a655482-9f72-11e6-8219-ad1806231137.png)|

The view that will be added by the harmonisation user will transform the variables of the study-specific table into the harmonised variables (without compromising the individual level data).

## DataSHIELD Users

Contact InterConnect technical support to obtain the usernames that will need to be given permission to run analyses on the data.

DataSHIELD users will need to be given permission to connect via DataSHIELD:

1. Go to the “Administration” page, and click on “DataSHIELD” section,
2. Click “Add Permission”, and select “Add user permission”,
3. Type the name of a user in the name box,
4. Leave the default selection of “Use” and save.
5. Repeat for other users as required

## Give DataSHIELD users permission to analyse data

Now it is necessary to set up the permissions for the DataSHIELD user on the project (similar to when running the tests in Section 3):

1. Go to the project page, tables section,
2. Go the the harmonised table page,
3. On the “Permissions” tab, click “Add Permission” and select “Add user permission”,
4. Enter the name of the user,
5. Leave the default permission of “View dictionary and summaries”, and save.
6. Repeat as required.
