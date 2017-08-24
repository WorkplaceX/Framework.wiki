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
