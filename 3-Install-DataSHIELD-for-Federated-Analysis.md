DataSHIELD is the platform that allows federated analysis to be carried out on your data. This
section explains how to set up DataSHIELD on your server.

# INSTALL DATASHIELD PACKAGES

Each server in the network must be configured the same way so that same computation is done in each Opal for one client request. This is done by using the DataSHIELD-R packages repository.

To install these packages, follow these steps:

1. Go to the "Administration" page, and click on "DataSHIELD" section.
2. Click on "Add Package".
3. Leave the default option: “Install all DataSHIELD packages” and click "Install"
4. Restart the Opal service:

   ````sudo service opal restart````

5. The DataSHIELD packages should appear in the list and the Methods section should also be populated with entries.

# CREATE AN INTERCONNECT USER

Now we need to create a user account for an InterConnect user to be able to run a test analysis against your server:

1.  Go to the "Administration" page, and click on "Users and Groups" section.
2.  Click on "Add User".
3.  Select "Add user with certificate".
4.  Give the user the name ```InterConnect```
5.  Paste the following certificate into the box and click "Save" (copy the entire contents of the box below)

***

    -----BEGIN CERTIFICATE-----
    MIIChjCCAe+gAwIBAgIJAKuCGJpv/eZJMA0GCSqGSIb3DQEBCwUAMFwxCzAJBgNV
    BAYTAkdCMRMwEQYDVQQIDApTb21lLVN0YXRlMSEwHwYDVQQKDBhJbnRlcm5ldCBX
    aWRnaXRzIFB0eSBMdGQxFTATBgNVBAMMDEludGVyQ29ubmVjdDAeFw0xNTA3MDYw
    OTMxMzJaFw0xNjA3MDUwOTMxMzJaMFwxCzAJBgNVBAYTAkdCMRMwEQYDVQQIDApT
    b21lLVN0YXRlMSEwHwYDVQQKDBhJbnRlcm5ldCBXaWRnaXRzIFB0eSBMdGQxFTAT
    BgNVBAMMDEludGVyQ29ubmVjdDCBnzANBgkqhkiG9w0BAQEFAAOBjQAwgYkCgYEA
    s0sZZ7P3fbN6Za3ZvtE2FCpxfjHJ1CD2HubE66sxsXidy7L6UvnXi2hDi4EtbkMJ
    D1m4o3xwJxl1Vfu6RxPwHcjH4nqrYqMWl/Y+285X9/Oquh80ZgnP44qqtIdkzzY2
    pmPXaagG4UQUS9pWcpmJzP3ECyJ16X6vNdg5n98iS+MCAwEAAaNQME4wHQYDVR0O
    BBYEFLqDyLtdHxfZ/ZFqiXWeVoQZW5kPMB8GA1UdIwQYMBaAFLqDyLtdHxfZ/ZFq
    iXWeVoQZW5kPMAwGA1UdEwQFMAMBAf8wDQYJKoZIhvcNAQELBQADgYEAqDBTA4PL
    BXh8St4IENKkqp+U57lTMoFhbiyxifI/gF0jTjhjm8X3O3/TSKeLEKbAO5YyX7dc
    CVJqmZftbDZAjwNeyWCvU4mK2xoUcolQIGZrXfsegzHAyYH+ZRq0Ddru2e0vOBfJ
    u3FvoBt84oRaqLhlfZv7ZjivE0E9ZC8Vnms=
    -----END CERTIFICATE-----

# SET DATASHIELD PERMISSIONS

The InterConnect user must be given permission to access the server using DataSHIELD.

1. Go to the “Administration” page, and click on “DataSHIELD” section.
2. Scroll down the page and Click on “Add Permission”.
3. Select “Add user permission”.
4. Type ```InterConnect``` in the name field.
5. Leave the default selection of “Use” and click on “Save”.

# SET PROJECT PERMISSIONS

Now it is necessary to set up the permissions for the user on the ```LifeLines``` table in the test project.

|   |  |
| ---- | ----------------------------------------------- |
| 1. Go to the test project page, _tables_ section and click on the ```LifeLines``` table you created previously,|  ![pic](https://cloud.githubusercontent.com/assets/8521654/19807384/c2cb499a-9d17-11e6-8550-8202948c38fd.png) |
| 2. This should take you to the overview of the table,  |  ![pic](https://cloud.githubusercontent.com/assets/8521654/19807408/de5ecc7c-9d17-11e6-8206-53c333f6e439.png)|
| 3. On the “Permissions” tab, click “Add Permission” and select “Add user permission…”,  |  ![pic](https://cloud.githubusercontent.com/assets/8521654/19807834/d26a2d2e-9d19-11e6-868c-5b06efb57304.png) |
| 4. In the name field, type ```InterConnect```,  |  ![pic](https://cloud.githubusercontent.com/assets/8521654/19807862/ee5e14fa-9d19-11e6-8ec7-da868c807169.png) |
| 5.	Leave the default permission of “View dictionary and summaries” (depending on the agreement with the study, the permission “View dictionary and values” should be chosen instead), and save.  |  ![pic](https://cloud.githubusercontent.com/assets/8521654/19807879/05d5416c-9d1a-11e6-821b-7208e96ec5df.png) |

# TEST THE FUNCTIONALITY

Contact InterConnect technical support [InterConnectSupport@mrc-epid.cam.ac.uk](mailto:InterConnectSupport@mrc-epid.cam.ac.uk) who will check that they can run a summary analysis on the test dataset.