If using the addin in the Inventor UI, settings can be set by clicking the Configure button in the Sheet List Ribbon Panel. If using the addin API, customizations are made by passing in `SheetListSettings` into the `CreateSheetList` methods.


> [!IMPORTANT]
> The API methods will not use the same settings that are set using the addin's configure window.


# `SheetListSettings`

| Setting | Type | Description |
| - | --- | --- |
| Title | string | Title of the Sheet List Table |
| ShowTitle | boolean | Whether the Title is shown on the Table |
| ColumnNames | string[] | Column names for the table |
| ColumnWidths | double[] | Column widths (in centimeters) for the table |
| Direction | TableDirectionEnum | Direction of the Table (Top Down / Bottom up) |
| HeadingPlacement | HeadingPlacementEnum | Placement of the column headings |
| WrapLeft | boolean | Wrap table to the left |
| EnableAutoWrap | boolean | Enables auto wrapping of the table base on MaxRows and NumberOfSections |
| MaxRows | int | Maximum number of rows before the table is wrapped |
| NumberOfSections | int | The number of vertical sections the table should wrap to |
| Anchor | TableAnchor | Whether the table is anchored on the top or bottom |