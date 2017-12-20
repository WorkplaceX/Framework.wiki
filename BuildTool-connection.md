## Database Connection String
Use BuildTool to set database connection string like this:

```
cd BuildTool
dotnet run -- connection "Data Source=localhost; Initial Catalog=Application; Integrated Security=True;"
dotnet run -- connection --check
```

The command "connection --check" checks the database connection.

## File Location
Connection string is stored in the file "ConnectionManagerServer.json". It looks like this:

```json
{
  "ConnectionStringApplication": "",
  "ConnectionStringFramework": ""
}
```

WorkplaceX uses two connection strings.

* ConnectionStringApplication (Database with business data)
* ConnectionStringFramework (Database with Framework configuration tables)

The two connection strings can point to the same database.

If you want to introduce WorkplaceX in your company or demo it, ask your database administrator to get a readonly login to the production database. This goes into "ConnectionStringApplication". Use a second login with read and write access for "ConnectionStringFramework". This second login would typically point to a new, empty database. WorkplaceX creates on this database tables with "dbo.Framework" prefix.