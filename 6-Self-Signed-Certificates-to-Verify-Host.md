# Sending Self Signed Public Certificate to the InterConnect Team

**If you are comfortable with obtaining a SSL certificate issued by a CA, then this is the best option. Alternatively please follow the instructions below**

SSL certificates are data files that digitally bind a cryptographic key to an organisation's details. InterConnect uses these digital certificates to ensure that analysts and users are really connecting to the servers they want to connect to and not a server impersonating the owner/organisation.

Certificates are usually issued by a third party CA or *Certificate Authority* such as Comodo, GlobalSign, etc. which runs a vetting service to ensure that applicants for the certificate really are who they say they are. However it is possible to issue a self signed certificate using in Opal.

## Downloading the 