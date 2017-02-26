### Introduction

Content delivery network (CDNs) can improve the loading time of JavaScript files and to increase the probability that the client *already have* the files in the web browser cache. Free jqGrid are already placed on public CDNs. We recommend to use the described below origins in all cases if the clients have access to Internet.

#### Access from cdnjs

To access free jqGrid 4.14.0 (or the old versions 4.13.6, 4.13.5, 4.13.4, 4.13.3, 4.13.2, 4.13.1, 4.13.0, 4.12.1, 4.12.0, 4.11.1, 4.11.0, 4.10.0, 4.9.2, 4.9.1, 4.9 and 4.8) from [cdnjs](https://cdnjs.com/libraries/free-jqgrid) one can use the following URLs
```html
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.14.0/css/ui.jqgrid.min.css">
<script src="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.14.0/js/i18n/min/grid.locale-de.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.14.0/jquery.jqgrid.min.js"></script>
```

#### Access from jsDelivr CDN

free jqGrid 4.13.6 (or the old versions 4.13.5, 4.13.4, 4.13.3, 4.13.2, 4.13.1, 4.13.0, 4.12.1, 4.12.0, 4.11.1, 4.11.0, 4.10.0, 4.9.2, 4.9.1, 4.9 and 4.8) is available from [jsDelivr CDN](http://www.jsdelivr.com/#!free-jqgrid). 
```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/free-jqgrid/4.13.6/css/ui.jqgrid.min.css">
<script src="https://cdn.jsdelivr.net/free-jqgrid/4.13.6/js/i18n/grid.locale-de.min.js"></script>
<script src="https://cdn.jsdelivr.net/free-jqgrid/4.13.6/js/jquery.jqgrid.min.js"></script>
```
jsDelivr CDN provides some advanced features like the usage of [version aliasing](https://github.com/jsdelivr/jsdelivr#version-aliasing):
```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/free-jqgrid/latest/css/ui.jqgrid.css">
<script src="https://cdn.jsdelivr.net/free-jqgrid/latest/js/i18n/grid.locale-de.js"></script>
<script src="https://cdn.jsdelivr.net/free-jqgrid/latest/js/jquery.jqgrid.min.js"></script>

```
or loading of multiple files at once:
```html
<script src="https://cdn.jsdelivr.net/g/free-jqgrid@4.13.6(js/i18n/grid.locale-de.min.js+js/jquery.jqgrid.min.js)"></script>
```
or
```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/g/free-jqgrid@4.13.6(plugins/ui.multiselect.min.css+css/ui.jqgrid.min.css)">
<script src="https://cdn.jsdelivr.net/g/free-jqgrid@4.13.6(plugins/ui.multiselect.min.js+js/i18n/grid.locale-de.min.js+js/jquery.jqgrid.min.js)"></script>
```

#### Usage CDN with Integrity attribute

Subresource Integrity (SRI) is [W3C specification](https://www.w3.org/TR/SRI/) that allows to ensure that resources hosted on third-party servers have not been modified server-side by an attacker to include malicious content. The usage of SRI is recommended as a best-practice, whenever libraries are loaded from a third-party source. One can read more about SRI for example [here](https://developer.mozilla.org/en-US/docs/Web/Security/Subresource_Integrity) and [here](https://frederik-braun.com/using-subresource-integrity.html). Below are the URLs to `ui.jqgrid.min.css`, `ui.jqgrid.css`, `jquery.jqgrid.min.js` and `jquery.jqgrid.src.js` with `sha384` integrity attribute:

```html
<link rel="stylesheet" crossorigin="anonymous
    href="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.14.0/css/ui.jqgrid.min.css"
    integrity="sha384-CBFfj5K1lM/ysApOnrpK2i8VXrNLGLuHDiNn3EMZM9J5kcajoEM5v+wN/o3p7qJq"">

<script crossorigin="anonymous"
    src="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.14.0/jquery.jqgrid.min.js"
    integrity="sha384-kG/d4nT82EeG5TQHwPyoheZPq2mvHB/Ce05ZWFvBPFRjrRN0BnEDSZUPG6qa6vKz"></script>
```
Non-minimizes files:
```html
<link rel="stylesheet" crossorigin="anonymous"
    href="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.14.0/css/ui.jqgrid.css"
    integrity="sha384-ylyxMr1rvN7QUfQGC2O+7zjHS8AziiAtZ92rx4JWJsL9g2jY+gzeesW5Py0w4QXn">
<script crossorigin="anonymous"
    src="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.14.0/jquery.jqgrid.src.js"
    integrity="sha384-SlFi6q58f2qJIt0kZAynAkg3aX4xGmRL68h1o9CXarFElebVyNbwBnyOpzb+Lh5X"></script>
```
Some other files from plugins folder:
```html
<script crossorigin="anonymous"
    src="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.14.0/plugins/min/grid.odata.js"
    integrity="sha384-4lW4GZALvKlvoILlu2sACd+scS5JOtiEvsUA6OW+CUSC3W7/NGFGrYIf0PmN3AeW"></script>
<script crossorigin="anonymous"
    src="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.14.0/plugins/min/jquery.contextmenu.js"
    integrity="sha384-0T43v6seslE34qgJSpBWXLPQEUShsMJDqL3EagO3aHd5LAn2hS/NAL0tihjk0PtP"></script>
<script crossorigin="anonymous"
    src="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.14.0/plugins/min/jquery.contextmenu-ui.js"
    integrity="sha384-7FBhrb3Dt2cWJWpxmp2YGcgUo3tiD0adiPSS6wZZvljO4Aai+EX0R27WE6wNs5Rl"></script>
<script crossorigin="anonymous"
    src="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.14.0/plugins/min/jquery.createcontexmenufromnavigatorbuttons.js"
    integrity="sha384-/W+bAB86vnl0PoHxbNUDhdDDtTFidwbW2Q+y9xy/7bWIj5M2Inmnhuw/Cp7ORfNr"></script>
<script crossorigin="anonymous"
    src="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.14.0/plugins/min/jquery.jqgrid.showhidecolumnmenu.js"
    integrity="sha384-x1BpWMlOptqcPWsTo0W8FTsX8zERxeMyu/Iw5Wg9gedE7gs/b6r7W8IwPoPzzpjc"></script>
<link rel="stylesheet" crossorigin="anonymous"
    href="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.14.0/plugins/css/ui.multiselect.min.css"
    integrity="sha384-L0SEf31uON9DP1ey3iXHu+7SdlOS/ZQ9dYhQzqPQw9Zb4+lvyXkgVItoHWsMNdbb">
<script crossorigin="anonymous"
    src="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.14.0/plugins/min/ui.multiselect.js"
    integrity="sha384-Gbh8kK6XpbWpE2xegQIfn/FvEqUu2/lpdHHJlTxK9qlQZijORTtWtivkD28dDm3m"></script>
```
You can use https://www.srihash.org/ to calculate `sha384` values and the corresponding `<link>` or `<script>` for any other free jqGrid file.


#### Access GitHib code from RawGit

It somebody wants to test the *latest* version of free jqGrid one can load it directly from GitHib using [RawGit](https://rawgit.com/) service:
```html
<link rel="stylesheet" href="https://rawgit.com/free-jqgrid/jqGrid/master/css/ui.jqgrid.css"/>
<script src="https://rawgit.com/free-jqgrid/jqGrid/master/js/i18n/grid.locale-de.js"></script>
<script src="https://rawgit.com/free-jqgrid/jqGrid/master/js/jquery.jqgrid.src.js"></script>
```
