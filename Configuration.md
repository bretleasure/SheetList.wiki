If using the addin in the Inventor UI, settings can be set by clicking the Configure button in the Sheet List Ribbon Panel. If using the addin API, customizations are made by passing in `SheetListSettings` into the `CreateSheetList` methods.

# Configuring the Addin using the Configure Window

## Customizing Columns

Columns can be customized in the Sheet List Columns section of the Configure window. In this table there are 4 columns.

* Source - The source for where the property value will come from
    * Sheet Properties
    * Drawing Document iProperties
    * Sheet Document iProperties
* Property - The name of the property
* Column Name - The value that will be shown as the column heading if headings are visible in the Sheet List table
* Width (cm) - The column width in centimeters

![Configure Window](https://github.com/bretleasure/SheetList/blob/9536f4c301b700078fbd8fa91352017d8c7e8101/img/Configure%20Window.png)


### Adding / Removing Property Columns

Columns can be changed by clicking the `Choose Columns` button above the table. This will open up a new Columns Builder window.

This window has three main sections:

1. Property Source Drop down menu
2. Properties - this will display all of the available properties from the Property Source
3. Selected Properties - this contains the properties that have been selected to be included in the Sheet List table

> [!IMPORTANT]
> To use properties from the Sheet Document. The active sheet of the drawing MUST contain a view of the model that includes the desired property. 

To add a property to the table, select it in the Properties box and click the `Add >>` button. It will then show in the Selected Properties box. The `<< Remove` button can be used to remove properties from being included in the table.

Properties can be reordered, if needed, by using the up and down arrow buttons on the right side of the window.

![Columns Builder Window](https://github.com/bretleasure/SheetList/blob/9536f4c301b700078fbd8fa91352017d8c7e8101/img/Column%20Builder%20Window.png)

# Configuring the Addin using the API

> [!IMPORTANT]
> The API methods will not use the same settings that are set using the addin's configure window.

## `SheetListSettings`

| Setting | Type | Description |
| - | --- | --- |
| Title | string | Title of the Sheet List Table |
| ShowTitle | `boolean` | Whether the Title is shown on the Table |
| Direction | `TableDirectionEnum` | Direction of the Table (Top Down / Bottom up) |
| HeadingPlacement | `HeadingPlacementEnum` | Placement of the column headings |
| WrapLeft | `boolean` | Wrap table to the left |
| EnableAutoWrap | `boolean` | Enables auto wrapping of the table base on MaxRows and NumberOfSections |
| MaxRows | `int` | Maximum number of rows before the table is wrapped |
| NumberOfSections | `int` | The number of vertical sections the table should wrap to |
| Anchor | `TableAnchor` | Whether the table is anchored on the top or bottom |
| ColumnPropertyData | `List<PropertyColumn>` | Collection of Property data that defines the Columns to be included in the table |

### `PropertyColumn`

| Property | Type | Description |
| - | --- | --- |
| Source | `PropertySource` | The source for where the property value comes from (`Sheet`, `Drawing`, or `SheetDocument`). `SheetDocument` refers to the referenced document of the first placed view on the Sheet |
| PropertyName | `string` | The name of the property from the source. This value needs to match the Inventor API's internal name for the property. [Inventor.InternalNames](https://github.com/bretleasure/Inventor.InternalNames) can be referenced in you project to make finding the internal names for all of the properties easier |
| ColumnName | `string` | The name that will be displayed as the column heading, if column headings are visible |
| ColumnWidth | `double` | The width of the column in centimeters |
| DisplayValue | `string` | Used only for the Addin's UI. This is the value that shows in the Selected Properties Column of the Column Builder window when a property is selected to be in the table |
