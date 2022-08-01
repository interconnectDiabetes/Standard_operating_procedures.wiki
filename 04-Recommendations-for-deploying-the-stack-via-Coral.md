## Introduction to Coral

Coral has been developed by our colleagues at INESC TEC. Detailed instructions for downloading and configuring Coral can be found [here](https://coral.inesctec.pt/deployment/). Note that Coral includes the whole suite of OBiBa applications for data curation and authentication, but for the purposes of InterConnect we only use Opal and its associated components:

![Coral](https://user-images.githubusercontent.com/8521654/180216899-0482f801-c52b-4a6f-ba9b-7ff33f1d7efc.png)



## Should I use an SSL certificate?
We recommend the use of an SSL certificate to fully protect access to your server. There are detailed instructions on how to set this up if you already have a certificate, and an option to generate one using Let's Encrypt if you don't, found in the Coral installation instructions. Note that to generate a certificate using Let's Encrypt you need to have a hostname and domain for your server (i.e. not just an IP address).

## Do I need to set up email for Coral?
We are not using Agate or Mica so the email set up is not required

## Do I need a custom DataSHIELD version?
Yes, please use `datashield/dsBase&ref=6.2.0` to avoid unexpected updates. This is set using `DS_REF` environment variable in `conf/stack.env`

## Can I change or reset the passwords?
It is **not** possible to restore the databases if the passwords are lost. Once the passwords are provided (and stored as Docker secrets), it is the responsibility of the user to also manually store them somewhere else safe.

## How are updates performed?
Due to institutional variation, you should follow your own policy for updating the Operating System.
New versions of Coral contain upgrade instructions, and we will contact you via email or Slack when Coral needs to be updated.

## How are back ups made?
You should back up the `/var/lib/docker/volumes/` folders using your preferred method.