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
|5. Leave the default permission of “View dictionary and summaries” (depending on the agreement with the study, the permission “View dictionary and values” should be chosen instead), and save.|![5-1-2-5](https://cloud.githubusercontent.com/assets/8521654/19856389/247237ac-9f71-11e6-8887-b3c9eddb8d20.png)|

