Welcome to the **free jqGrid** wiki!

It contains currently short description of new features introduced by free jqGrid 4.8.

### Overview of the main changes:
* Auto-adjustment of the width of columns based on the content of data in the column and the column headers. See [here](https://github.com/free-jqgrid/jqGrid/wiki/Auto-adjustment-of-the-width-of-column) for more details.
* Redesign of the structure of Navigator Bar of the pagers. Allow wrapping of icons in multiple lines and allow to place texts under the navigator icons. See [here](https://github.com/free-jqgrid/jqGrid/wiki/Redesign-of-the-structure-of-Navigator-Bar-of-the-pagers) for more details.
* Support of scalable Font Awesome icons as an alternative to jQuery UI 16x16px icons. New option `iconSet` allows to redefine the full set of icons used in jqGrid. Two sets are included out of the box: `iconSet: "jQueryUI"` (default because of compatibility with old jqGrid versions) and `iconSet: "fontAwesome"`. jqGrid allows to define custom `iconSet` and to use it in the same way like predefined `"jQueryUI"` and `"fontAwesome"`. See [here](https://github.com/free-jqgrid/jqGrid/wiki/Using-Font-Awesome-in-free-jqGrid-4.8) for more details.
* Support of grids with multiple locale on the same page. The files `grid.locale-XX.js` from `i18n` folder defines now the set of localization values under `$.jgrid.locales`. The new `locale` option of jqGrid allows to specify the locale of the grid. In can be any value defined in locale files `grid.locale-XX.js` included on the page. The locale defined in the last included `grid.locale-XX.js` is default. See [here](https://github.com/free-jqgrid/jqGrid/wiki/Support-of-multiple-locales-on-the-same-page) for more details.
* Many small improvements in the usage of jqGrid. For example including of `grid.locale-en.js` is now optional. Creating empty `<div id="pager"></div>` is optional. One can use `pager` option with `true` value. In the case jqGrid generate itself the `<div>` with unique id. One can create jqGrid with small number of options. Default values for many option will be set dynamically based on the options specified during creating. We tried still to hold maximal compatibility with the previous versions of jqGrid.
* The options of many internal methods of jqGrid used by editing and searching can now be specified as jqGrid options. So one have one place where one can specify an editing option like `keys: true` option of inline editing and the option will be used in any kind of using of corresponding methods (`formatter: "actions"`, `inlineNav` or direct call of `editRow` or `addRow`). See [here](https://github.com/free-jqgrid/jqGrid/wiki/New-style-of-usage-options-of-internal-methods) for more details.
* new callbacks and jQuery events are supported now. 
* CSS of jqGrid is changed to be easy to combine with `bootstrap.css` and other. The only known compatibility problem and the workaround is described [here](https://github.com/free-jqgrid/jqGrid/wiki/Compatibility-issues#user-content-compatibility-with-bootstrap-3x).

### Some other important changes:

* [custom filtering/searching operations](https://github.com/free-jqgrid/jqGrid/wiki/Custom-filtering-searching-Operation)
* [improvement of `formatter: "showlink"`](https://github.com/free-jqgrid/jqGrid/wiki/improvement-of-formatter:-%22showlink%22)
* [the `editable` property of `colModel` defined as function](https://github.com/free-jqgrid/jqGrid/wiki/editable-property-of-colModel-as-function)
* [The usage of `jsonmap` with local data](https://github.com/free-jqgrid/jqGrid/wiki/The-usage-of-jsonmap-with-local-data)
* New `convertOnSave` and `saveLocally` callback which can be defined in `colModel` to simplify [editing of local data](https://github.com/free-jqgrid/jqGrid/wiki/Editing-of-local-data). The callbacks together with `jsonmap` allows to implement custom binding of `colModel` to local data from `data` option of jqGrid.