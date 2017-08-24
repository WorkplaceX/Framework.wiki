Call runSql command:

```cmd
cd BuildTool
dotnet run -- runSqlCreate
```

Runs all scripts in "SqlCreate" folders. It adds framework related tables which are prefixed with "Framework".

![Sql Framework](https://raw.githubusercontent.com/WorkplaceX/Framework/master/Doc/SqlFramework.png)

The reverse function runs all scripts in "SqlDrop" folders and removes the tables from the database again.

```cmd
cd BuildTool
dotnet run -- runSqlCreate --drop
```

## Meta Data
Additionally a list of in C# code defined classes is written to the database. This meta data is used for example for configuration in sql view "FrameworkConfigColumnView".

Following tables are populated with data:

FrameworkApplication (List of application instances)
FrameworkApplicationType (List of all in C# code declared database columns)
FrameworkTable (List of all in C# code declared database tables)
FrameworkColumn (List of all in C# code declared database columns)