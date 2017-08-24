BuildTool runSqlTable command:

```cmd
cd BuildTool
dotnet run -- runSqlTable
```

List of in C# code defined classes is written to database. This meta data is used for example for configuration in sql view "FrameworkConfigColumnView".

Following tables are populated with data:
* **FrameworkApplication** (List of application instances)
* **FrameworkApplicationType** (List of all in C# code declared database columns)
* **FrameworkTable** (List of all in C# code declared database tables)
* **FrameworkColumn** (List of all in C# code declared database columns)
