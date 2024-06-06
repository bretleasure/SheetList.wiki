### Extension Methods
Extension methods have been added to the `Sheet` and `DrawingDocument` types to create and update a Sheet List.

#### `Sheet`

| Method Name | Description |
| - | - |
| CreateSheetList(`Point2d`) | Creates a sheetlist using the default settings |
| CreateSheetList(`Point2d`, `SheetListSettings`) | Creates a sheet list using the provided settings |

#### `DrawingDocument`

| Method Name | Description |
| - | - |
| UpdateSheetList(`SheetListSettings`) | Updates an existing sheet list using the provided settings

### C#
```csharp
var dwgDoc = (DrawingDocument)inventorApp.Documents.Open(@"C:\Work\MyDrawing.idw");

dwgDoc.ActiveSheet.CreateSheetList();
```

### iLogic
```vb
AddReference "SheetList"
Imports SheetList

Dim dwgDoc As DrawingDocument
dwgDoc = ThisDoc.Document

dwgDoc.ActiveSheet.CreateSheetList()
```