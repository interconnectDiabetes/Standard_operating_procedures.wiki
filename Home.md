
![ic logo](https://cloud.githubusercontent.com/assets/8521654/19856931/8ab6a6cc-9f73-11e6-967a-852d7eb42425.jpg) ![eu flag](https://cloud.githubusercontent.com/assets/8521654/19856930/8a9bf6e2-9f73-11e6-8013-74b7de0b3521.jpg)



|TECHNICAL SUPPORT|
|----|
|Please contact [InterConnectSupport@mrc-epid.cam.ac.uk](mailto:InterConnectSupport@mrc-epid.cam.ac.uk) if you have any queries relating to this guide, need further guidance, or would like to provide any feedback. We also have a Slack channel, please get in touch to join|

This wiki explains in detail the standard operating procedure for installing and configuring the software that are needed to conduct privacy enhancing federated analysis as part of InterConnect.

Outline

1. Brief overview of how federated analysis works and what are the steps to get there
2. Description of the options for deployment
3. Examples of configurations
4. Uploading data
5. Setting up users and permissions





Opal will be used as the core data warehouse in your installation. Opal provides all the necessary tools to import, transform and describe data. Note that Opal is not a database: Opal needs to connect to a database application to store its data.

R provides a software environment for statistical computing and graphics. R will be used as a server: Opal will connect to this server to control remote accesses, push data to be analysed and retrieve results.
The instructions given assume that Opal, R and the database servers will be deployed on Ubuntu 14.04 or 16.04 LTS. These applications can also be installed on other Debian-like Linux distributions (Debian 7 for instance). Packages for Fedora-like Linux distributions (Fedora, CentOS 6 or 7) are also available: alternative installation instructions for these systems are provided as reference to the relevant installation guides.

Most of the following instructions and related information are taken from [Opal Server Administrator Guide](https://wiki.obiba.org/display/OPALDOC/Opal+Server+Administrator+Guide). Please refer to this online documentation for updated information.
