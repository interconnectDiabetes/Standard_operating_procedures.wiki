# Prerequisites

To perform the steps detailed below, you will need a functioning version of Opal.

# Overview

This page will explain how to install the additional DataSHIELD function to allow standardisation of variables (i.e. to mean 0, standard deviation 1) through the DataSHIELD options in the Administration dashboard. In order to do so you will need: 

- administrator rights on the opal web interface.

# Procedure

Please log into the Opal web interface using the administrator credentials.

Then go to the **Administration** tab on the upper right hand corner

![adga](https://cloud.githubusercontent.com/assets/3254542/22337814/c9365d9e-e3dd-11e6-838f-3f7f527c9a71.JPG)

Click on DataSHIELD link. This will take you to the DataSHIELD options for your opal instance. We want to install the additional datashield functionality there

![datashildbuttion](https://cloud.githubusercontent.com/assets/3254542/24656024/9cde9e56-1938-11e7-8c89-aef45d23479c.JPG)

Once inside the Adminstration/DataSHIELD page please click on the `Assign` button.

![image](https://user-images.githubusercontent.com/8521654/35389916-6503056c-01d1-11e8-8e61-9ba8ca2da4bc.png)

Then click the `+ Add Method` button.

![image](https://user-images.githubusercontent.com/8521654/35389958-9cd1b5ec-01d1-11e8-8c18-8127f8dd76fc.png)


In the pop-up, enter `scale` as the Name, and `base::scale` as the Function, and click Save.

![image](https://user-images.githubusercontent.com/8521654/35390503-9e740100-01d3-11e8-8273-151b6478a11a.png)

You have now successfully completed adding the function to Opal!

