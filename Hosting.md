# Hosting

WorkplaceX is ready to be hosted on Azure "App Services" or on premise on IIS server.

For on premise hosting prerequistes see:
* https://docs.microsoft.com/en-us/aspnet/core/publishing/iis?tabs=aspnetcore2x
* https://github.com/azure/iisnode/wiki/iisnode-releases (Install iisnode. This enables use of nodejs on IIS.)

## User Identiy
To query "user login name" in a company network, on premise IIS has to be configured like this:
* Add "Windows Authentication"
* Enable "Windows Authentication". If not shown restart IIS
* Make sure "Anonymous Authentication" is enabled. Necessary for node. Throws HTTP Error 401 (Unauthorized)

![IISSetup](https://github.com/WorkplaceX/Framework/blob/master/Doc/IISSetup.png)

![IISConfig](https://github.com/WorkplaceX/Framework/blob/master/Doc/IISConfigSetup.png)