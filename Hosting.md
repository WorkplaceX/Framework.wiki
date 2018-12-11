# Hosting

WorkplaceX is ready to be hosted on Azure "App Services" or on premise on IIS server.

For on premise hosting prerequistes see:
* https://docs.microsoft.com/en-us/aspnet/core/publishing/iis?tabs=aspnetcore2x
* https://github.com/azure/iisnode/wiki/iisnode-releases (Install iisnode. This enables use of nodejs on IIS.)

## Windows User Name
To query "Windows User Login Name" in a company network, on premise IIS has to be configured like this:
* Add "Windows Authentication"
* Enable "Windows Authentication". If not shown restart IIS
* Make sure "Anonymous Authentication" is enabled. Necessary for node. Throws HTTP Error 401 (Unauthorized)

Get "Windows User Login Name" like this:

```CSharp
string userName = new HttpContextAccessor().HttpContext.User.Identity.Name;
```
IIS throws by default a null reference exception. Add the following line to Startup.cs

```CSharp
services.AddSingleton<IHttpContextAccessor, HttpContextAccessor>();
```

Now new HttpContextAccessor(); should work!

![IISSetup](https://raw.githubusercontent.com/WorkplaceX/Framework/master/Doc/IISInstall.png)

![IISConfig](https://raw.githubusercontent.com/WorkplaceX/Framework/master/Doc/IISConfig.jpg)

![IISAppPool](https://raw.githubusercontent.com/WorkplaceX/Framework/master/Doc/IISAppPool.png)

![IISConfigDist](https://raw.githubusercontent.com/WorkplaceX/Framework/master/Doc/IISConfigDist.png)

# IIS Express
When running in Visual Studio configure IIS Express like this:

![IISExpressConfig](https://raw.githubusercontent.com/WorkplaceX/Framework/master/Doc/IISExpressConfig.png)
