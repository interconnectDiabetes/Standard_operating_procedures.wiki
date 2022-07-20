DataSHIELD requires a stack of software to run. These components are:

A data warehouse application (Opal*) and associated database (MySQL or mongoDB) to host the data and orchestrate access
An R analysis application (Rock) to host the R analysis sessions

While these components can be installed via managed packages such as .deb and RPM, we do not recommend this approach. Institutional variations in software and hardware environments make it challenging to maintain these set ups. Instead, we recommend using one of two approaches that are built on Docker. Docker allows deployment of pre-configured software containers that can run in different environments in a consistent way and can be easily swapped out to help with upgrades. 

As an open source software stack, there are several options available for deploying these components. 

*Note that another application, Armadillo, offers similar functionality. We have more experience with Opal.

# HARDWARE REQUIREMENTS
Although it is possible to install Opal, R and the database applications on different machines, this documentation assumes that these different software will be installed on the same host. As a consequence the hardware requirements must satisfy the combination of these three applications.

| Component  | Requirement |
| ------------- | ------------- |
| CPU  | Recent server-grade or high-end consumer-grade processor  |
| Memory (RAM)  | 8GB required, >= 16GB recommended  |
| Disk space| 10GB of free disk space required*|

_* The required disk space varies in function of the number of participants (and variables) in the datasets. For most studies it is recommended to have 50GB unless this is prohibitively expensive._