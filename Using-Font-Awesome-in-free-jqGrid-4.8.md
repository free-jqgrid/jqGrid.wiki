### Introduction.

jqGrid contains many places where different jQuery UI icons will be used. The icons have the size 16x16px and are implemented as PNG files. As the result the icons looks not nice after scaling on modern devices having large DPI size.

### The state of the problem in jqGrid 4.7 and earlier version

The code of jqGrid 4.7 and earlier contains the names of the most of the icons fixed codded in the code. It makes relatively complex to replace the icons to non-jQuery UI icons. See `jQuery.jqGrid.fontAwesome4.css` and `jQuery.jqGrid.fontAwesome4.js` [the plugin](https://github.com/OlegKi/jqGrid-plugins) and [the answer](http://stackoverflow.com/a/13865495/315935) and [this one](http://stackoverflow.com/a/20165553/315935) which I posted on the stackoverflow. The plugin solution have many restrictions.

### The solution of the problem implemented in free jqGrid 4.8

Many parts of the code of jqGrid was changed to remove fix codding of classes names of jQuery UI icons. Now there are configuration under `$.jgrid.icons` where two sets of icons are defined: `$.jgrid.icons.jQueryUI` and `$.jgrid.icons.fontAwesome`. Both objects `$.jgrid.icons.jQueryUI` and `$.jgrid.icons.fontAwesome` contains **identical structure**. jqGrid has new parameter `iconSet` which default value is `"jQueryUI"`. So jqGrid get the names of used icons from the branch `$.jgrid.icons.jQueryUI`.

#### To use Font Awesome in free jqGrid 4.8 one needs

1) Include the CSS file with the fonts

I recommend to use URL from some CDN, for example from netdna.bootstrapcdn.com:
````HTML
<link rel="stylesheet" href="//netdna.bootstrapcdn.com/font-awesome/4.3.0/css/font-awesome.min.css">
````
Alternatively one can download standalone version of all requeied files from [here](http://fontawesome.io/) and include in your project. See [the documentation](http://fontawesome.io/get-started/) for more details.

2) add `iconSet: "fontAwesome"` option to the grid.

The usage of Font Awesome is recommended way for usage of free jqGrid. The default value of `iconSet` is `"jQueryUI"` instead of `"fontAwesome"` only because one require to include Font Awesome to be able to use `iconSet: "fontAwesome"` option. **Only because of the compatibility reasons we use `"jQueryUI"` as default value of `iconSet`, but we recommend to include `font-awesome.min.css` in your project and to use `iconSet: "fontAwesome"` option.**