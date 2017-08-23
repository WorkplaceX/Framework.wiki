BuildTool is a command line interface (CLI) which contains all commands to build, generate and publish a WorkplaceX application.

Typically it consist of:
* BuildTool.csproj (Code for business logic. Located for example in a companies private repository)
* Framework.BuildTool.csproj (WorkplaceX provided base class library. Public open source repository)

Open help like this:
```cmd
cd BuildTool
dotnet run -- --help
```

Run BuildTool from Visual Studio. Commands often used can be called with a short cut as number.

![BuildTool](https://github.com/WorkplaceX/Framework/blob/master/Doc/BuildTool.png)