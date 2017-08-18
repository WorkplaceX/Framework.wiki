Use the BuildTool to set the database connection string like this:

```
cd BuildTool
dotnet run -- connection "Data Source=localhost; Initial Catalog=Application; Integrated Security=True;"
dotnet run -- connection --check
```

The command "connection --check" checks the database connection.