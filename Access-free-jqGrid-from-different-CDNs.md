### Introduction

Content delivery network (CDNs) can improve the loading time of JavaScript files and to increase the probability that the client *already have* the files in the web browser cache. Free jqGrid are already placed on public CDNs. We recommend to use the described below origins in all cases if the clients have access to Internet.

#### Access from cdnjs

To access free jqGrid 4.15.3 (or the old versions from 4.8 till 4.15.2) from [cdnjs](https://cdnjs.com/libraries/free-jqgrid) one can use the following URLs
```html
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.15.3/css/ui.jqgrid.min.css">
<script src="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.15.3/i18n/min/grid.locale-de.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.15.3/jquery.jqgrid.min.js"></script>
```

#### Access from jsDelivr CDN

free jqGrid 4.15.3 (or the old versions from 4.8 till 4.15.2) is available from [jsDelivr CDN](http://www.jsdelivr.com/#!free-jqgrid). 
```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/free-jqgrid@4.15.3/css/ui.jqgrid.min.css">
<script src="https://cdn.jsdelivr.net/npm/free-jqgrid@4.15.3/js/i18n/min/grid.locale-de.js"></script>
<script src="https://cdn.jsdelivr.net/npm/free-jqgrid@4.15.3/js/jquery.jqgrid.min.js"></script>
```
jsDelivr CDN provides some advanced features like the usage of [version aliasing](https://github.com/jsdelivr/jsdelivr#version-aliasing):
```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/free-jqgrid@latest/css/ui.jqgrid.min.css">
<script src="https://cdn.jsdelivr.net/npm/free-jqgrid@latest/js/i18n/min/grid.locale-de.js"></script>
<script src="https://cdn.jsdelivr.net/npm/free-jqgrid@latest/js/jquery.jqgrid.min.js"></script>

```
or loading of multiple files at once:
```html
<script src="https://cdn.jsdelivr.net/combine/npm/free-jqgrid@4.15.3/js/i18n/min/grid.locale-de.js,npm/free-jqgrid@4.15.3/js/jquery.jqgrid.min.js"></script>
```
See [here](https://github.com/jsdelivr/jsdelivr#combine-multiple-files) additional information about combining multiple files.

#### Usage CDN with Integrity attribute

Subresource Integrity (SRI) is [W3C specification](https://www.w3.org/TR/SRI/) that allows to ensure that resources hosted on third-party servers have not been modified server-side by an attacker to include malicious content. The usage of SRI is recommended as a best-practice, whenever libraries are loaded from a third-party source. One can read more about SRI for example [here](https://developer.mozilla.org/en-US/docs/Web/Security/Subresource_Integrity) and [here](https://frederik-braun.com/using-subresource-integrity.html). Below are the URLs to `ui.jqgrid.min.css`, `ui.jqgrid.css`, `jquery.jqgrid.min.js` and `jquery.jqgrid.src.js` with `sha384` integrity attribute:

```html
<link rel="stylesheet" crossorigin="anonymous"
    href="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.15.3/css/ui.jqgrid.min.css"
    integrity="sha384-xUwxdvMWWFYokyOBXYuTJfTNkNaBgx038pE9GmKk7OR477ojDLPZq0XnW/ue3hyp">

<script crossorigin="anonymous"
    src="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.15.3/jquery.jqgrid.min.js"
    integrity="sha384-ap6WR1NCUfzUvB1l2vxgphCX9jr3p8Wd9389w/ajZ8b8+yZ8KFKaBo+420Dni1HG"></script>
```
Non-minimizes files:
```html
<link rel="stylesheet" crossorigin="anonymous"
    href="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.15.3/css/ui.jqgrid.css"
    integrity="sha384-xfO98igM9rjxL1Qq0oA3cOIrtw/SYY5txjMxv81rbJYPJeTZBgnY4YvGsQqmzKhW">
<script crossorigin="anonymous"
    src="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.15.3/jquery.jqgrid.src.js"
    integrity="sha384-uJDHhn4qpvLq70hkGHgIZu5Be/3rhR+V7z6rNxbXlRe26HtlNfn3QzO3abVrgidR"></script>
```
Some other files from plugins folder:
```html
<script crossorigin="anonymous"
    src="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.15.3/plugins/min/grid.odata.js"
    integrity="sha384-HWp2OH46GPciwbzRt28RbwiHm8JShT7aH3NdXVYTzMyW5eWAdxgHsrbEy+wimPn2"></script>
<script crossorigin="anonymous"
    src="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.15.3/plugins/min/jquery.contextmenu.js"
    integrity="sha384-ZPb6s8CtEHDudrY28PO+MM31fldxI+z0BBmQcSdgRDiu26qjqlV0NeAgUP2IiEWn"></script>
<script crossorigin="anonymous"
    src="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.15.3/plugins/min/jquery.contextmenu-ui.js"
    integrity="sha384-pI83xwLMVzLu1S2LBEnef7CzLcULFtLnbOyjS3pO8nW98CLAxBjwmWGvF0w01Nn5"></script>
<script crossorigin="anonymous"
    src="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.15.3/plugins/min/jquery.createcontexmenufromnavigatorbuttons.js"
    integrity="sha384-ZZb1uyT/7qc0dVHu5NlwA4qRLoGhsk14oi8csPV3+stoBveSvzmwMb+E5wNpVf+C"></script>
<script crossorigin="anonymous"
    src="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.15.3/plugins/min/jquery.jqgrid.showhidecolumnmenu.js"
    integrity="sha384-hI3NkE4l67WTc2iaRkfMu52oJwu70dfjvKH8muhx7MPb4K/1OEmk9UN3jGSjslcE"></script>
<link rel="stylesheet" crossorigin="anonymous"
    href="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.15.3/plugins/css/ui.multiselect.min.css"
    integrity="sha384-L0SEf31uON9DP1ey3iXHu+7SdlOS/ZQ9dYhQzqPQw9Zb4+lvyXkgVItoHWsMNdbb">
<script crossorigin="anonymous"
    src="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.15.3/plugins/min/ui.multiselect.js"
    integrity="sha384-hA/GooIghT7g7OlKT9XT16m6VIlFUkxYktZOya30GKfSJYJ+AYFnXuZFwEbuIHD2"></script>
```
You can use https://www.srihash.org/ to calculate `sha384` values and the corresponding `<link>` or `<script>` for any other free jqGrid file.


#### Access GitHib code from RawGit

It somebody wants to test the *latest* version of free jqGrid one can load it directly from GitHib using [RawGit](https://rawgit.com/) service:
```html
<link rel="stylesheet" href="https://rawgit.com/free-jqgrid/jqGrid/master/css/ui.jqgrid.css"/>
<script src="https://rawgit.com/free-jqgrid/jqGrid/master/js/i18n/grid.locale-de.js"></script>
<script src="https://rawgit.com/free-jqgrid/jqGrid/master/js/jquery.jqgrid.src.js"></script>
```
