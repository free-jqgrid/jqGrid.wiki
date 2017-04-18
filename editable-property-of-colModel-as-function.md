To allow editing in jqGrid one have to specify `editable` property in columns of `colModel`, where we want to allow the editing. The allowed values of the `editable` property in jqGrid till 4.7 are `true` or `false` (default value). Sometime one have scenarios where one need to allow editing depend on some other conditions. The new feature of free jqGrid 4.8 provides the corresponding solution supporting callback functions as the value of `editable` property.

For example one want allow to make changes in the order till the order is processed and the goods are sent. Let us we have grid with the columns `sent` and the column `ship_via` which allow to specify via which post the goods will be sent. If the value of `sent` column are boolean and we have **local** data then the definition of `editable` property in free jqGrid 4.8 can be
````JavaScript
    {
        name: "ship_via",
        editable: function (options) {
            var item = $(this).jqGrid("getLocalRow", options.rowid);
            return !item.closed;
        },
        edittype: "select",
        editoptions: { value: "FE:FedEx;TN:TNT;DH:DHL", defaultValue: "DH" }
    }
````
If we have not local data, then one can use `getRowData` or `getCell` instead of `getLocalRow`.

The `options` parameter of `editable` contains the following properties:
* `rowid` the rowid of the current row which will be validated whether editing is permitted. The value can be "_empty" in case of Add form.
* `iRow` - the index of the row. It can be `false` in case of Add form.
* `mode` - it can be `"cell"` in case of cell editing, `"addForm"` or `"editForm"` in case of form editing and `"add"` or `"edit"` in case of inline editing.

The callback function `editable` can returns more possible values as `true` and `false` in case of form editing (Add/Edit dialog). All editable columns will be inserted in the form, but `hidden: true` columns will be inserted *hidden*. As the result jqGrid will don't allow the user to edit the values, but the values will be sent to the server on submit of the form. To force the scenario dynamically `èditable` function should return `"hidden"` string. Because string values returned from `editable` callback have sense only in case of form editing, it's recommended to test `mode` property of the `options` for `"addForm"` or `"editForm"` values. The following string values are supported as return value:
* `"hidden"` - it includes hidden row with the information about the column in the Add/Edit form. The information will be sent to the server on submit of the form, but the information will be hidden and the user will be unable to edit it.
* `"disabled"` - the row with the data about the column dill be displayed disabled and readonly. Using the value one can for example show `id` information in Edit form, but not allow to edit the data and to display standard editable field in Add form.
* `"readonly"` - special value which set `readonly` property to `true`. One can use the value with an input text field.

Edit:

this article describes like "readonly" value cannot be used in inline edit. Actually "readonly" can be used in inline edit also: it works as excpeted in all edit modes by making the column read only.
There is no need to check edit mode to make column read only.