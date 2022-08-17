# Overview

This section explains how to update the DataSHIELD packages that are available to users. This is for deployments using Coral, **not** docker-compose.

The following steps will be explained:

1. Examine the existing configuration
2. Edit the docker-compose.yml file and restart
3. Verify the configuration

Specifying a Custom DataSHIELD Version
By default, every time Coral starts, the latest available version of DataSHIELD will be installed.

If you wish to change this behaviour, you can modify the following environment variables in conf/stack.env:

DS_REF: the GitHub reference from which to automatically install a specific DataSHIELD version whenever Coral starts (overwriting any previously installed version). If not set (which is the default), the latest available DataSHIELD version will be installed.
Format: <github username>/<repository name>&ref=<commit/tag/branch name>
SKIP_DS skips the installation of DataSHIELD when set to true (default is false). If set to true, DS_REF will simply be ignored.

# Examine existing configuration

Log into Opal and use the following steps:
|||
|---|---|
|1. Go to the Administration/R section and note that a single R server is running,|![image](https://user-images.githubusercontent.com/8521654/184338654-2609bc28-7906-49fb-8079-b5e8ce177aeb.png)|
|2. Go to the Administration/DataSHIELD section and note that a single Profile called default is available to all users,|![image](https://user-images.githubusercontent.com/8521654/184338885-6b36777f-3221-4ff1-855f-d1fb3b8a7f24.png)|
|3. Examine the existing image name in your docker-compose.yml file,|![image](https://user-images.githubusercontent.com/8521654/184342047-79425f36-5181-4a88-86bd-426371b3a7da.png)|

# Edit the docker-compose.yml file
These steps are performed from the command line
|||
|---|---|
|1. Make a back up of your existing docker-compose.yml file|```cp docker-compose.yml docker-compose.yml.bak```|
|2. Stop your containers,|```sudo docker-compose stop```|
|3. Change the image name for the Rock server in your docker-compose file to the new image required,|![image](https://user-images.githubusercontent.com/8521654/184342265-8799c41f-2dac-4362-afea-91278231aff9.png)|
|4. Start your containers,|```sudo docker-compose up -d```|

# Verify the configuration
When the containers have restarted, log back into Opal to check that the configuration has changed.
|||
|---|---|
|1. Go to the Administration/R section and check that the R server is running,|![image](https://user-images.githubusercontent.com/8521654/184338654-2609bc28-7906-49fb-8079-b5e8ce177aeb.png)|
|2. Go to the Administration/DataSHIELD section and check that the package(s) (versions) have changed on the default Profile. Check also that the Profile is available to all users (green indicator),|![image](https://user-images.githubusercontent.com/8521654/184358752-fddd808f-290a-4a68-a5af-32038e3c8f89.png)|
