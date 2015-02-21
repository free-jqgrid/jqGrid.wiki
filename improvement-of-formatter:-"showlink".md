jqGrid contains predefined `formatter: "showlink"` which allow to construct `<a>` element based on the input value of the cell and some additional options specified in `formatoptions`. It's `baseLinkUrl`, `showAction`, `addParam`, `target`, `idName` options. Old versions of jqGrid (till 4.7) allows to construct the `<a>` element in the following form (see [here](https://github.com/tonytomov/jqGrid/blob/v4.7.0/js/jquery.fmatter.js#L157-L160)):
````JavaScript
 "<a " + (op.target ? "target=" + op.target : "") +
    ' href="' + (op.baseLinkUrl + op.showAction + '?' + op.idName + '=' + opts.rowId + op.addParam) + '">' +
    cellval + "</a>"
````
