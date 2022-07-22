# Software stack options

DataSHIELD requires a stack of software to run. These components are:

A data warehouse application ([Opal](https://opaldoc.obiba.org/en/dev/index.html)*) and associated database (MySQL or mongoDB) to host the data and orchestrate access
An R analysis application ([Rock](https://rockdoc.obiba.org/en/latest/index.html)) to host the R analysis sessions

While these components can be installed via managed packages such as `.deb` and `RPM`, we do not recommend this approach. Institutional variations in software and hardware environments make it challenging to set up and maintain these installations. Instead, we recommend using one of two approaches that are built on Docker. Docker allows deployment of pre-configured software containers hosting each application that can run in different environments in a consistent way and can be easily swapped out to help with upgrades.

There are two options available for deploying these components via Docker:

  Description         |   |
:-------------------------|:-------------------------:
The first option uses [docker-compose](https://docs.docker.com/compose/) to orchestrate the relevant containers by specifying them in a `docker-compose.yml` file. The advantage of this is that it is a lightweight approach with flexibility to customise the configuration if required. The downside is that it requires some knowledge of how Docker works in order to amend and manage the configuration for upgrades and make sure that passwords etc are properly managed.  |  <img width="500" alt="docker" src="https://user-images.githubusercontent.com/8521654/180217552-4c970a24-1f8e-4936-af0b-12344b56dc5c.png">
The second option is a highly customised arrangement of Docker containers hosting the required applications, designed to meet the needs of an institution that wishes to not only allow federated analysis, but also curate and catalogue their data. This platform, known as [Coral](https://coral.inesctec.pt/deployment/), therefore has some components that are not needed for federated analysis. The advantages are that most of the Docker workings are hidden away, and upgrades should be easy. The disadvantages are that the components and their versions are fixed and newer versions are only provided in new versions of Coral.   |   <img width="2000" alt="coral" src="https://user-images.githubusercontent.com/8521654/180216899-0482f801-c52b-4a6f-ba9b-7ff33f1d7efc.png">



*_Note that another application, [Armadillo](https://github.com/molgenis/molgenis-service-armadillo), offers similar functionality to Opal. We have more experience with Opal._

# Hardware requirements
Regardless of which option is chosen, the hardware required is as follows

| Component  | Requirement |
| ------------- | ------------- |
| CPU  | Recent server-grade or high-end consumer-grade processor. >1 processors if possible  |
| Memory (RAM)  | 8GB required, >= 16GB recommended  |
| Disk space| 10GB of free disk space required*|

_* The required disk space varies in function of the number of participants (and variables) in the datasets. For most studies it is recommended to have 100GB unless this is prohibitively expensive._

# Firewall requirements
Each institution will have its own policy about firewall settings. Initially access will only be required for researchers based in Cambridge to perform the harmonisation and analysis. Therefore settings can be limited to permit access to a range of Cambridge IPs: `131.111.184.0/23` on a single port (443 or 8843 depending on the exact set up used). In the future, more users from other institutions may run these tasks. In that case the firewall will either need to be managed on a case by case basis, or it can be opened to the internet if your institution has suitable safeguards in place.