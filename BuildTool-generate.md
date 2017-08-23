Run generate command to write C# classes.

```cmd
cd BuildTool
dotnet run -- generate
```

For every table and every column a class is generated in the file "Database.Generate.cs". These classes contain application relevant methods to override. Override such methods in the file "Database.cs"

Example of an SQL table:

```sql
CREATE TABLE HelloWorld
(
	Id INT PRIMARY KEY IDENTITY,
  	Text NVARCHAR(256),
	Number FLOAT
)
```	
Example generated code in "Database.Generate.cs"

```csharp
namespace Database.dbo
{
    using Framework.DataAccessLayer;
    using System;

    [SqlTable("dbo", "HelloWorld")]
    public partial class HelloWorld : Row
    {
        [SqlColumn("Id", typeof(HelloWorld_Id))]
        public int Id { get; set; }

        [SqlColumn("Text", typeof(HelloWorld_Text))]
        public string Text { get; set; }

        [SqlColumn("Number", typeof(HelloWorld_Number))]
        public double? Number { get; set; }
    }

    public partial class HelloWorld_Id : Cell<HelloWorld> { }

    public partial class HelloWorld_Text : Cell<HelloWorld> { }

    public partial class HelloWorld_Number : Cell<HelloWorld> { }
}
```

Example of overriding methods for tables and columns:

```csharp
namespace Database.dbo
{
    public partial class HelloWorld
    {
        protected override void IsReadOnly(ref bool result)
        {
            result = true;
        }
    }

    public partial class HelloWorld_Text
    {
        protected override void ColumnText(ref string result)
        {
            result = "Description";
        }

        protected override void CellIsReadOnly(ref bool result)
        {
            result = true;
        }
    }
}
```

Generated table classes are used for Entity Framework poco classes. For an intuitive programming experience (meaning as close as possible to SQL development) and best performance, no C# object relations are generated. Further views and tables are treated the same.

Example of C# class view showing generated classes for table and columns:

![Class View](https://raw.githubusercontent.com/WorkplaceX/Framework/master/Doc/Class.png)