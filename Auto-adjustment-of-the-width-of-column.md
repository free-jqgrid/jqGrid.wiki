### Introduction

jqGrid 4.7 and earlier set column width based on the value of `width` property of `colModel` items. jqGrid don't contains any method which allows to adjust the width later to some another value. There are no way to calculate the width of the column based on the width of contents in the cells of the column and the width of the content in the column header.

Some time ago I suggested `setColWidth` method which I posted [here](https://github.com/OlegKi/jqGrid-plugins) and described in [the answer](http://stackoverflow.com/a/20030652/315935). The method together with `autoWidthColumns` was the base of the solution implemented in free jqGrid 4.8.

### Auto-adjustment in free jqGrid 4.8

The method `setColWidth` is now the part of free jqGrid 4.8. It provide the basis of changing the with of columns. The method `autoWidthColumns` was full new rewritten. New `autoResizable` property of `colModel` is introduced. One can use for example `cmTemplate: { autoResizable: true }` to set the property in all columns of `colModel`. It the property is defined the content of every cell and every column header will be wrapped in additional `<span class="ui-jqgrid-cell-wrapper"></span>` element. All predefined formatters and unformatters of jqGrid are modified to support the wrapping. The unformatters unwrap the `<span>` automatically. Thus one will don't need no modify the most existing code to include support of auto-resizing in grids.

The method `setColWidth` has tree parameters:
* `iCol` - integer index of column in `colModel` or the column name.
* `newWidth` - the number, which specify new value of the `width` of the column
* `adjustGridWidth` - Boolean, which specify whether the grid width needed be adjust on the difference of the width of the column.

New method `getAutoResizableWidth`, having `iCol` as the only parameters, allows to get the maximal width of the content of all cells in the specified column. The returned value take in consideration the column header too. The result of calculation depends of properties of `autoResizing` object which can be defined in column of `colModel` or as the parameter of jqGrid with the same name. The column should have `autoResizable: true` property.

The following properties can be defined in `autoResizing` of `colModel`:
* `minColWidth` - the number value which defined the minimal width allowed for the column
* `maxColWidth` - the number value which defined the maximal width allowed for the column
* `compact` - Boolean value. It specifies whether one should use "compact" calculation of width of the column header. The "compact" calculation means that the width of sorting icons will be added to the width of the text only if the grid is currently sorted by the column. The value of `widthOfVisiblePartOfSortIcon` property of `autoResizing` option of jqGrid will be used to get the width of the sorted icon. It's 12 in case of usage the default `iconSet: "jQueryUI"` option and 13 in case of usage `iconSet: "fontAwesome"`. 

The method `autoResizeColumn` have the only parameter `iCol` which in integer number of column which needed be resized. The method `autoResizeColumn` calls `getAutoResizableWidth` internally and then it changes the column width to new value by using `setColWidth` method. The column should have `autoResizable: true` property.