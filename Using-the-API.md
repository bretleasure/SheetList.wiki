There are two ways to use the API for this addin. You can either use the `SheetListAutomation` class or use the Extension Methods

# `SheetListAutomation`

The `GetSheetListAddin()` extension method for `Inventor.Aplication` can be used to get the instance of `SheetListAutomation`.

`SheetListAutomation` includes the following methods that can be used:

| Method Name | Description                                     |
| - |-------------------------------------------------|
| CreateSheetList(`Sheet`, `Point2d`) | Creates a sheetlist using the default settings  |
| CreateSheetList(`Sheet`, `Point2d`, `SheetListSettings`) | Creates a sheetlist using the provided settings |

# Extension Methods
Extension methods on the `Sheet` type can also be used. Using these extension methods does not require getting an instance of `SheetListAutomation`.

| Method Name | Description |
| - | - |
| CreateSheetList(`Point2d`) | Creates a sheetlist using the default settings |
| CreateSheetList(`Point2d`, `SheetListSettings`) | Creates a sheetlist using the provided settings |

# C#
```csharp
var dwgDoc = (DrawingDocument)inventorApp.Documents.Open(@"C:\Work\MyDrawing.idw");

//Using the SheetListAutomation method

var sheetListAddin = inventorApp.GetSheetListAddin();

sheetListAddin.CreateSheetList(dwgDoc.ActiveSheet);

//Using the Extension Methods

dwgDoc.ActiveSheet.CreateSheetList();
```

# iLogic
```vb
AddReference "SheetList"
Imports SheetList

Dim dwgDoc As DrawingDocument
dwgDoc = ThisDoc.Document

'Using the SheetListAutomation Method

Dim sheetListAddin As SheetListAutomation
sheetListAddin = ThisApplication.GetSheetListAddin()

sheetListAddin.CreateSheetList(dwgDoc.ActiveSheet)

'Using the Extension Methods

dwgDoc.ActiveSheet.CreateSheetList()
```