## Configuring a Web Server for IIS Based Dot NET Production Deployment

This repo we will describes how to configure an Internet Information Services (IIS) web server to support web publishing and deployment using the IIS Web Deploy Handler. This section will guide you through installing the required products and components on the web server. Before starting, it's good to run Windows Update to ensure that your server is fully up to date.

## Follow step-by-step instructions:

Make sure to follow every step one by one otherwise you will get an error. So be careful to apply all of the instructions which is provided in this document. if you follow the process, you will be able to successfully deploy Dot NET Application to IIS Server.

* [Add A record](https://github.com/exceltechltd/TUSO_Helpdesk/wiki/Add-A-record)
* [Download Required Tools](https://github.com/exceltechltd/TUSO_Helpdesk/wiki/Download-Tools)
* [Install IIS and All the Required IIS Components](https://github.com/exceltechltd/TUSO_Helpdesk/wiki/Install-IIS-and-All-the-Required-IIS-Components)
* [Configure Host Name](https://github.com/exceltechltd/TUSO_Helpdesk/wiki/Configure-Host-Name)
* [Configure Database Connection](https://github.com/exceltechltd/TUSO_Helpdesk/wiki/Configure-Database-Connection)
* [Publish Your Application From Visual Studio](https://github.com/exceltechltd/TUSO_Helpdesk/wiki/Publish-Your-Application)
* [Deploy Application in Server](https://github.com/exceltechltd/TUSO_Helpdesk/wiki/Deploy-Application-in-Server)
* [Install SSL Certificate on IIS Server](https://github.com/exceltechltd/TUSO_Helpdesk/wiki/Install-SSL-Certificate-on-IIS-Server)
* [Browse Your Application](https://github.com/exceltechltd/TUSO_Helpdesk/wiki/Browse-Your-Application)

# Troubleshooting

* [Development Mode Error](https://github.com/excelbd/SC-IIS-Production-Deploy/wiki/Development-Mode)
* [Site Not Found Error](https://github.com/excelbd/SC-IIS-Production-Deploy/wiki/Site-Not-Found)
* [Web Config Error/Edit Issue](https://github.com/excelbd/SC-IIS-Production-Deploy/wiki/Configure-Error)

# Site Name Update

* Update Your Existing Domain, Follow the instruction from [here](https://github.com/excelbd/SC-IIS-Production-Deploy/wiki/Add-A-record)
* Install SSL Certificate for New Domain, Follow the instruction from [here](https://github.com/excelbd/SC-IIS-Production-Deploy/wiki/Install-SSL-Certificate-on-IIS-Server)
* Remove HTTP Binding & Run the Application, Follow the instruction from [here](https://github.com/excelbd/SC-IIS-Production-Deploy/wiki/Browse-Your-Application#remove-http-binding)