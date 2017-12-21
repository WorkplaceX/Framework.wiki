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
namespace Application
{
    public class PageMain : Page
    {
        protected override void InitJson(App app)
        {
            string userName = app.WebController.HttpContext.User.Identity.Name;
        }
    }
}
```

![IISSetup](https://raw.githubusercontent.com/WorkplaceX/Framework/master/Doc/IISInstall.png)

![IISConfig](https://raw.githubusercontent.com/WorkplaceX/Framework/master/Doc/IISConfig.jpg)

# IIS Express
When running in Visual Studio configure IIS Express like this:

![IISExpressConfig](https://raw.githubusercontent.com/WorkplaceX/Framework/master/Doc/IISExpressConfig.png)
