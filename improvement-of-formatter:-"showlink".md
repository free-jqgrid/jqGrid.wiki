jqGrid contains predefined `formatter: "showlink"` which allow to construct `<a>` element based on the input value of the cell and some additional options specified in `formatoptions`. It's `baseLinkUrl`, `showAction`, `addParam`, `target`, `idName` options. Old versions of jqGrid (till 4.7) allows to construct the `<a>` element in the following form (see [here](https://github.com/tonytomov/jqGrid/blob/v4.7.0/js/jquery.fmatter.js#L157-L160)):
````JavaScript
 "<a " + (op.target ? "target=" + op.target : "") +
    ' href="' + (op.baseLinkUrl + op.showAction + '?' +
        op.idName + '=' + opts.rowId + op.addParam) + '">' +
    cellval + "</a>"
````
One can see some problems in the construct. I include just some examples of the existing problem:

1. the value of `href` is *static*. One can't place rowid, for example, *inside* of URL to access RESTfull services.
2. Symbols `?` and `=` will be *always* added.
3. there are no way to encode the inserted values by calling of `encodeURIComponent` function for example. So one can have problems with rowids which have special characters.
4. The value `cellval` will be displayed to the user as it be. One have no way to construct the URL for example and to place inside of `<a>...</a>` some another next.
5. One can't use the values from *another columns* to construct the URL or the text displayed in the anchor.

Because of the restrictions one have to use frequently custom formatters to generate the link instead of usage `formatter: "showlink"`.

New version of `formatter: "showlink"` support of course all old options `formatoptions` properties, but the properties can be *functions*. All the functions get have object parameter which contains information which can be helpful to construct the results. It's
* `cellValue` - the cell value 
* `rowid` - the rowid
* `rowData` - object which contains information *all* columns of the row. It's the same object which one have as parameter of custom formatter.
* `options` - object which contains `formatoptions`. One can for example include some *custom* properties in `formatoptions` (which can be different for different columns, for example). One can use the options inside of your implementations.

Additionally one can specify `null` as the value of `idName` option. If `idName` is `null` and `addParam` are empty  string, `null` or `false` then `?` and any symbols after `?` (like `=`) will be added. It allows to construct pure URL without any URL parameters.

One more small feature: the `idName` and rowid will be inserted in the URL *encoded* using `encodeURIComponent`.

Additional options of `formatoptions`:
* `hrefDefaultValue` with default value "#". It will be inserted as the value of `href` if both `baseLinkUrl` and `showAction` are empty.
* `rowId` function which can be used to build `id` value other as the rowid. The rowid must be unique, so one build 
in some situations rowid based on some native ids of different tables of the database, by usage `"_"` for example between the ids. The function `rowId` can get the required part of from the rowid which one want to use as id parameter in the URL.