# BuildTool generate command

```cmd
cd BuildTool
dotnet run -- generate
```

For every table and every column a class is generated in the file "Database.Generate.cs". These classes contain methods to override. Override such methods in the file "Database.cs"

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
