# Database Connection String

## Set Connection String
Use the BuildTool to set the database connection string like this:

```
cd BuildTool
dotnet run -- connection "Data Source=localhost; Initial Catalog=Application; Integrated Security=True;"
dotnet run -- connection --check
```

The command "connection --check" checks the database connection.

## Connection String Location
Connection string is stored in the file "ConnectionManager.json". It looks like this:

```json
{
  "ConnectionStringDev": "",
  "ConnectionStringTest": "",
  "ConnectionStringProd": "",
  "ConnectionStringSwitch": "ConnectionStringDev"
}
```

Multiple database connection strings can be defined. Json field "ConnectionStringSwitch" defines which one database connection to use.