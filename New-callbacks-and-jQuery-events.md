### Introduction

Starting with version 4.3.2 jqGrid supports [jQuery events](http://www.trirand.com/jqgridwiki/doku.php?id=wiki:events#list_of_triggered_events_new_in_v4.3.2) additionally to callbacks. In opposite to callbacks one can register more as one event handler, which is very important for writing jqGrid plugins or to use jqGrid in large project. One can register some event, like `jqGridSelectRow` to do some actions common for the whole project and one can still use `onSelectRow` callback or more `jqGridSelectRow` event handlers for individual action for specific grid. Moreover one can register events *before* the grid will be created. In other words all events on the basis `<table>` element will be hold during converting it to grid.

On the other side jqGrid still have many callback which has no corresponding jQuery events. For example Add/Edit dialogs support both callbacks and events, but View and Delete forms not.

### Design changes in callbacks and jQuery events in free jqGrid 4.8

All new callbacks and events of free jqGrid 4.8 fry to hold one new design goal. There have **one** parameter, which contains named properties. Such design:
* allows more easy to extend every callback with new additional information
* reduce warnings about "unused parameters"
* simplify the usage by including optional information about the execution context like column name or column index

We try to hold common names for the properties of the callbacks/events where
* `this` is like before the DOM of the grid
* `cm` is the element of `colModel`. The options exist if the callback/event have relation to specific column
* `name` or `cmName` is the same as `cm.name`
* `iCol` is the index of `cm` in `colModel`
* `iRow` is row index - 1-based index of row related for the callback/event
* `rowid` is the rowid
* `mode` the string which contains information about the searching/editing mode: `"add"`, `"edit"`, `"addForm"`,  `"editForm"` and so on
* `item` will be used in callbacks/events editing *local* editing. It represent the item from `data` array which have relation to the callback/event.
* `id` will be used in callbacks/events editing *local* editing. It contains `rowid` without `idPrefix`.
* `newValue`, `oldValue`, `newItem`, `oldItem` are the cell values and the items modified during local editing.

Not all properties will be set in all callbacks, but we try to hold the common name conversion of the properties.

Another common problem in old versions of jqGrid (till 4.7): the callbacks called after events could be not called if the event returns `false` or `"stop"`. It's common design problem described in details [here](http://www.trirand.com/blog/?page_id=393/bugs/calling-callback-after-jquery-event-which-return-a-value#p31346). The problem is fixed in jqGrid 4.7 only for `beforeSelectRow` callback and `jqGridBeforeSelectRow` event. Free jqGrid 3.8 provide common solution of the problem for all existing events/callbacks.

### New callbacks and jQuery events in free jqGrid 4.8

Free jqGrid creates common internal methods `$.jgrid.fullBoolFeedback`, `$.jgrid.feedback`, `$.jgrid.serializeFeedback` which will be permanently used in the code of free jqGrid to make unify way for making callbacks/events. Additional methods will be added in the future.

#### new TreeGrid events/callbacks

The following new callbacks/events are supported now in free jqGrid 3.8

* `treeGridBeforeExpandRow` callback, `jqGridTreeGridBeforeExpandRow` event. There will be called at the beginning of `expandRow` method.
* `treeGridAfterExpandRow` callback, `jqGridTreeGridAfterExpandRow` event. There will be called at the end of `expandRow` method.
* `treeGridBeforeCollapseRow` callback, `jqGridTreeGridBeforeCollapseRow` event. There will be called at the beginning of `collapseRow` method.
* `treeGridAfterCollapseRow` callback, `jqGridTreeGridAfterCollapseRow` event. There will be called at the end of `collapseRow` method.
* `treeGridBeforeExpandNode` callback, `jqGridTreeGridBeforeExpandNode` event. There will be called at the beginning of `expandNode` method.
* `treeGridAfterExpandNode` callback, `jqGridTreeGridAfterExpandNode` event. There will be called at the end of `expandNode` method.
* `treeGridBeforeCollapseNode` callback, `jqGridTreeGridBeforeCollapseNode` event. There will be called at the beginning of `collapseNode` method.
* `treeGridAfterCollapseNode` callback, `jqGridTreeGridAfterCollapseNode` event. There will be called at the end of `collapseNode` method.

TreeGrid hold the information about grid nodes locally in `data` array. All above callback get the only parameter in the callback/event (if one don't calculate the first Event parameter of every jQuery event). The parameter is object with two properties: `rowid` and `item`, there the `item` represent the element of `data` which corresponds the current row/node.

#### Changes/Enhancements of `onPaging` callback

#### new `selectFilled` callback and `jqGridSelectFilled` event



