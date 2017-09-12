The framework supports data grid master detail relations natively.

Override the virtual method MasterDetail(); on row class.

```CSharp
public partial class MyTable
{
    protected override void MasterDetail(App app, string gridNameMaster, Row rowMaster, ref bool isReload)
    {
        if (gridNameMaster == "Master")
        {
            isReload = true;
        }
    }
}
```