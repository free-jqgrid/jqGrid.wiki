### Introduction. The state of the problem in jqGrid 4.7

The code of jqPivot included in free jqGrid 4.8 was almost identical to the code from jqGrid 4.7. It was only some small bug fixes implemented. The bugs reported later after publishing of free jqGrid 4.8 were much more difficult to fix.

The implementation of old jqPivot had many principal problems which could be difficult to solve. The code consists mostly from two parts. In the first part one scans the input data and creates the internal tree structure with some properties holding the input information and the results of calculations of the aggregates which will be the input data of jqGrid. In the second part one generates jqGrid columns (`colModel`), the grouping header information. The second part are implemented as recursive function. In both parts one uses enumeration by properties of objects. The order of enumeration is very important for some parts, but it could be in general different for different web browsers.

One more important problem of old implementation of jqPivot was the usage of column names based on the properties of input data. The problem is that there are almost no restrictions on the properties of JavaScript and so on the properties of input data. On the other side the column names of `colModel` will be used to build ids of resulting HTML elements, which produces an important problem. The old code cut only spaces from the input data, but only spaces. It produced another problems. Moreover one used in some other, more complicates cases, the column names which had *the space at the end* of the name. I don't want to describe all problems in the old code. One of the main problems was the debugging problem of the old code. It was very difficult to debug recursive part of the code to locale the reported bug. Some other simple changes in the code have changed just the order of enumerating properties in some loops and it break the code.

At the end I decided to rewrite the whole code just trying to hold the main compatibility. The main goal was to organize the code in some clear separated parts. In the first part of new code I creates just sorted index of unique X and Y values (see `xDimension` and `yDimension` option) of input data. The indexes consists mostly from the unique set of X and Y vectors found in the input data and the references (indexes) of the vectors in the source data. Then the code creates the column (`colModel`) and column headers. Finally it will be made the calculation of the aggregated values. Such code organizations simplifies debugging and allows to implement new advanced options relatively easy without any side effects.

### The options of new implementation of jqPivot in free jqGrid 4.9

The base structure of the options of `jqPivot` is exactly like before:
```JavaScript
$("#grid").jqGrid("jqPivot", data, pivotOptions, gridOptions, ajaxOptions);
```
The changes exists only in `pivotOptions`.

#### New options of jqPivot described on an example
To describe there I will first remind what `jqPivot` do. We starts with an typical example of the usage. Let us we have statistic data of selling of different goods/products and we need to analyse the data. We have large set of data: which goods/products, when were sold, to which category the good/product belongs, the price, the number of sold items of goods, the date of selling and many other things. We want to produce the grid with selling statistic grouped by year, mouth and week name. We use for example the texts "first", "second", "third" and "fourth" for the week name inside of the month. The results should looks close to the picture below:

![pivot example1](http://www.ok-soft-gmbh.com/jqGrid/OK/jqPivot0.png)

To build such grid we need *dynamically* build `colModel` of jqGrid based on the input data. Let us we have the input data as array of items with the following properties for example
```JavaScript
{
    "CategoryName": "Baby",
    "ProductName": "Baby Oil",
    "Price": "193.81",
    "Quantity": "1",
    "sellmonth": "7",
    "sellyear": "2011",
    "week": "first"
}
```
It could be many items of data having `CategoryName: "Baby"`, but we want to group all the data together in one row of the output grid. Such option, which build the rows of resulting grid will be named as `xDimension`.
```JavaScript
xDimension: [
    { dataName: "CategoryName", label: "Category Name" }
]
```
The items of `xDimension` defines not only the rows in the resulting grids, but the fist columns too. One have to define at least one item in `xDimension`, but it's possible to define multiple `xDimension`. jqGrid will use grouping by the second item of `xDimension` automatically. One can have additionally add grouping. So that one can collapse the items to see overview and to expand group to see details:

![p2](http://ok-soft-gmbh.com/jqGrid/OK/jqPivot2.png)
![p1](http://ok-soft-gmbh.com/jqGrid/OK/jqPivot1.png)

We will use below the following input data
```JavaScript
[
    { "CategoryName": "Baby", "Price": "193.81", "sellmonth": "7",  "sellyear": "2011", "week": "first", ... },
    { "CategoryName": "Mom",  "Price": "93.81",  "sellmonth": "12", "sellyear": "2011", "week": "first", ... },
    { "CategoryName": "none", "Price": "93.81",  "sellmonth": "12", "sellyear": "2011", "week": "second", ... },
    { "CategoryName": "none", "Price": "93.81",  "sellmonth": "12", "sellyear": "2011", "week": "third", ... },
    { "CategoryName": "none", "Price": "105.37", "sellmonth": "12", "sellyear": "2011", "week": "third", ... },
    { "CategoryName": "none", "Price": "93.81",  "sellmonth": "12", "sellyear": "2015", "week": "second", ... }
]
```
and will display the pivot

![pivot example1](http://www.ok-soft-gmbh.com/jqGrid/OK/jqPivot0.png)

The input data contains many different unique combinations of the y-vector (year, mouth, week name). All different values of the y-vector defines columns of the grid:
```JavaScript
[
    {"sellyear": "2011", "sellmonth": "7",  "week": "first", ...}
    {"sellyear": "2011", "sellmonth": "12", "week": "first", ...}
    {"sellyear": "2011", "sellmonth": "12", "week": "second", ...}
    {"sellyear": "2011", "sellmonth": "12", "week": "third", ...}
    {"sellyear": "2015", "sellmonth": "12", "week": "second", ...}
]
```
and many different unique "Category Name" values which builds x-vector:
```JavaScript
[
    { "CategoryName": "Baby", ... },
    { "CategoryName": "Mom",  ... },
    { "CategoryName": "none", ... },
]
```
The following basis jqPivot options can be used
```JavaScript
xDimension: [
    { dataName: "CategoryName", label: "Category Name"}
],
yDimension: [
    { dataName: "sellyear", sorttype: "integer" },
    { dataName: "sellmonth", sorttype: "number" },
    { dataName: "week"}
],
aggregates: [
    { member: "Price", aggregator: "sum"}
]
```
The `label` in items of `xDimension` defines the header of the first column of the resulting grid. The `sorttype` is important because for the correct grouping one need to sort the input data by `yDimension`.

After the grouping by `xDimension` and `yDimension` one can still have more as one items which corresponds the same criteria. The following input data provide an example of such case
```JavaScript
[
    ...
    { "CategoryName": "none", "Price": "93.81",  "sellmonth": "12", "sellyear": "2011", "week": "third", ... },
    { "CategoryName": "none", "Price": "105.37", "sellmonth": "12", "sellyear": "2011", "week": "third", ... },
    ...
]
```
So one calculate some *aggregate function* over the grouped items. We displays in the resulting grid the `Price` and one need calculate the *sum* of values of the the `Price` properties of input data. The `aggregates` option informs jqGrid about the required settings
```JavaScript
aggregates: [
    { member: "Price", aggregator: "sum" }
]
```
One can specify multiple `aggregates` items. For example
```JavaScript
aggregates: [
    { member: "Price", aggregator: "sum" },
    { member: "Price", aggregator: "count" }
]
```
or to calculate the same aggregates `"sum"` over different input items. More full above data used as the input contains `Quantity` property which shows the number of items sold: 
```JavaScript
{
    "CategoryName": "Baby",
    "ProductName": "Baby Oil",
    "Price": "193.81",
    "Quantity": "1",
    "sellmonth": "7",
    "sellyear": "2011",
    "week": "first"
}
```
Such value gives us better information if the above information gives already the summary of the week sells. So we can use
```JavaScript
aggregates: [
    { member: "Price",   aggregator: "sum", label: "Price" },
    { member: "Quantity", aggregator: "sum", label: "Quantity" }
]
```
to have the results like below

![p3](http://www.ok-soft-gmbh.com/jqGrid/OK/jqPivot3.png)

One sees additional total summary information on the grid in the footer row of the grid and in the last column. The corresponding information is marked in blue and yellow on the picture below:

![p3](http://www.ok-soft-gmbh.com/jqGrid/OK/jqPivot3_.png)

The footer option on the following options
```JavaScript
footerTotals: true,
footerAggregator: "sum",
xDimension: [
    { dataName: "CategoryName", label: "Category Name", footerText: "Total:" }
]
```
The `footerTotals: true` option specify that the footer row need be created. The `footerAggregator: "sum"` means that the sum over all values from the corresponding column need be calculated. The `label` specifies the text of the header of the first column and the `footerText` specifies the text of the footer. The previous version of the grid used `colTotals` instead of `footerTotals`. We test for the value too because of compatibility reasons, but we recommend to use new `footer...` options because there have less misunderstandable names.

To create the last column in the grid with the totals over the value of every row one need to add the options like the following
```JavaScript
totalHeader: "Grand Total",
totalText: "<span style='font-style: italic'>{0} {1}</span>"
```
which creates the last column. The `totalText` option contains the template with `{0}` and `{1}` which will be replaced to `aggregates[i].aggregator` and `aggregates[i].member`. It's also new feature in the new version of jqPivot.

### Advanced options of jqPivot
New version of jqPivot allows to use templates (strings with `{0}`, `{1}`, `{2}`, ...) and callback functions in `label` property of `xDimension` and in `totalText`. One can defines `aggregator` as callback function too for calculation of custom aggregation values from the input data.

Additionally one can specify `totals`, `totalsText` and `totalHeader` inside of `yDimension` to calculate additional aggregates over the part of row data. For example one row of data can contains the information about multiple years (2011 and 2015 in the above example) and one can display additional columns with totals calculated over every of the year. We will describe the possibility below.
#### Usage `totalText` as callback functions
The above example
```JavaScript
totalHeader: "Grand Total",
totalText: "<span style='font-style: italic'>{0} {1}</span>"
```
can be rewritten using `totalText` defined as callback function alternatively:
```JavaScript
totalHeader: "Grand Total",
totalText: function (options) {
    return "<span style='font-style: italic'>" + options.aggregate.aggregator + " " +
        options.aggregate.member + "</span>";
}
```
The option parameter have currently tree properties `aggregate`, `iAggregate` and `pivotOptions`. One can rewrite the above callback function to use the properties `iAggregate` and `pivotOptions` instead of `aggregate`:
```JavaScript
totalHeader: "Grand Total",
totalText: function (options) {
    var aggregate = options.pivotOptions.aggregates[options.iAggregate];
    return "<span style='font-style: italic'>" + aggregate.aggregator + " " + aggregate.member + "</span>";

}
```
#### Usage `aggregator` as callback functions
The standard string values of `aggregator` supported by new jqPivot are: `"sum"`, `"count"`, `"avg"`, "min" and "max". The `"avg"` was not supported by old jqPivot. To allow the most flexible aggregate functions one can define it as the callback. For example one can define an element of `aggregates` as
```JavaScript
{
    member: "Price",
    label: "Custom Sum",
    aggregator: function (options) {
        return options.previousResult + options.value;
    }
}
```
The `options` contains all information which could be required: The `previousResult` and `value` are the based properties. Additionally one have access to all properties of the row: the `item` property. The `value` property contains the value of `fieldName` property. The property `items` contains all rows and the `iItem` the index of the row in the `items` array. So one can rewrite the above example as
```JavaScript
{
    member: "Price",
    label: "Custom Sum",
    aggregator: function (options) {
        return options.previousResult + parseFloat(options.item[options.fieldName]);
    }
}
```
The `options.item` is the same as `options.items[options.iItem]`.

One should remark that the usage of `aggregator` property defined as function required to change `totalText` function defined above to the following
```JavaScript
totalHeader: "Grand Total",
totalText: function (options) {
    if (typeof options.aggregate.aggregator === "string") {
        return "<span style='font-style: italic'>" + options.aggregate.aggregator + " " +
            options.aggregate.member + "</span>";
    }
    return "<span style='font-style: italic'>" + options.aggregate.label + " " +
        options.aggregate.member + "</span>";
}
```
The pivot from the following picture

![p4](http://www.ok-soft-gmbh.com/jqGrid/OK/jqPivot4.png)

uses the following full set of pivot options
```JavaScript
{
    footerTotals: true,
    footerAggregator: "sum",
    totals: true,
    totalHeader: "Grand Total",
    totalText: function (options) {
        if (typeof options.aggregate.aggregator === "string") {
            return "<span style='font-style: italic'>" + options.aggregate.aggregator + " " +
                options.aggregate.member + "</span>";
        }
        return "<span style='font-style: italic'>" + options.aggregate.label + " " +
            options.aggregate.member + "</span>";
    },
    xDimension: [
        { dataName: "CategoryName", label: "Category Name", footerText: "Total:" }
    ],
    yDimension: [
        { dataName: "sellyear",  sorttype: "integer" },
        { dataName: "sellmonth", sorttype: "integer" },
        { dataName: "week" }
    ],
    aggregates: [
        { member: "Price", aggregator: "sum" },
        { member: "Price", label: "Custom Sum",
            aggregator: function (options) {
                return options.previousResult + options.value;
            }
        }
    ]
}
```