## File locations index.html
File index.html can be found at the following locations
* **Submodule/Framework/Server/wwwroot/index.html** (Origin)
* **Submodule/Framework.UniversalExpress/Universal/src/index.html** (Copied during BuildTool buildClient process. Used by Angular 4 Universal when running in Visual Studio development environment)
* **Server/Universal/src/index.html** (Copied during BuildTool buildClient process. Used by Angular 4 Universal when running in production on IIS server)
* **Submodule/Client/src/index.html** (Used for internal framework development only)

## Modify index.html for private git repository?
Typically it is not necessary to modify the index.html file. However it is possible to copy the file to
* **Server/Universal/src/index.html**
If existing, this file has higher priority and can be stored with modifications in private repository.