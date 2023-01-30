# Overview

This section explains how to update the DataSHIELD packages that are available to users. This is for deployments using Coral, **not** docker-compose. Some of the steps are also relevant for legacy deployments where the components are installed directly onto the server.

The following steps will be explained:

1. Examine the existing configuration
2. Changing the version of *dsBase* in Coral
3. Changing/adding other DataSHIELD packages
4. Updating *dsBase* - legacy

# Examine existing configuration

Log into Opal and use the following steps:
|||
|---|-------|
|1. Go to the Administration/R section and note that a single R server is running,|![image](https://user-images.githubusercontent.com/8521654/184338654-2609bc28-7906-49fb-8079-b5e8ce177aeb.png)|
|2. Go to the Administration/DataSHIELD section and note that a single Profile called default is available to all users,|![image](https://user-images.githubusercontent.com/8521654/184338885-6b36777f-3221-4ff1-855f-d1fb3b8a7f24.png)|

# Changing the version of *dsBase* in Coral
By default, every time Coral starts, the latest available version of DataSHIELD will be installed.

If you wish to change this behaviour, you can modify the following environment variables in `conf/stack.env`:

* `DS_REF`: the GitHub reference from which to automatically install a specific DataSHIELD version whenever Coral starts (overwriting any previously installed version). If not set (which is the default), the latest available DataSHIELD version will be installed.
Format: `<github username>/<repository name>&ref=<commit/tag/branch name>`

* `SKIP_DS`: skips the installation of DataSHIELD when set to `true` (default is `false`). If set to `true`, `DS_REF` will simply be ignored.

# Changing/adding other DataSHIELD packages
Some additional packages may be required to complete the analysis. These steps can be used to install them.
|||
|---|-------|
|1. Go to the Administration/DataSHIELD section,|![image](https://user-images.githubusercontent.com/8521654/184338885-6b36777f-3221-4ff1-855f-d1fb3b8a7f24.png)|
|2. Click "Add DataSHIELD package", choose "Install a specific DataSHIELD package" and select CRAN or Github, depending on where the package is located.|![image](https://user-images.githubusercontent.com/8521654/185087850-caf8b77a-f84f-484f-8427-79f0919f2827.png)|
|3. Fill in the details, for example for the dsSurvival package on Github the details would be neelsoumya, dsSurvival and v2.1.1|![image](https://user-images.githubusercontent.com/8521654/185088497-1c30d3fc-9e56-4017-ad94-c2d9fea85ba0.png)|
|4. Click Install. The package will now appear in the list|![image](https://user-images.githubusercontent.com/8521654/185089227-acac152e-44bc-4bbb-8c29-62b3e75e1805.png)|

# Updating *dsBase* - legacy
For systems where the software is installed directly, these are the steps to update *dsBase*.
|||
|---|-------|
|1. Go to the Administration/DataSHIELD section,|![image](https://user-images.githubusercontent.com/8521654/184338885-6b36777f-3221-4ff1-855f-d1fb3b8a7f24.png)|
|2. Click "Add DataSHIELD package", choose "Install base (all) DataSHIELD package(s)"|![image](https://user-images.githubusercontent.com/8521654/185090214-782cf2f5-5132-4a15-9c4d-cf93fc25314d.png)|
|3. Click Install. The package will be updated in the list|![image](https://user-images.githubusercontent.com/8521654/185089227-acac152e-44bc-4bbb-8c29-62b3e75e1805.png)|