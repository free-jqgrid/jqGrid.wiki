### Introduction

Content delivery network (CDNs) can improve the loading time of JavaScript files and to increase the probability that the client *already have* the files in the web browser cache. Free jqGrid are already placed on public CDNs. We recommend to use the described below origins in all cases if the clients have access to Internet.

#### Access from cdnjs

To access free jqGrid 4.13.6 (or the old versions 4.13.5, 4.13.4, 4.13.3, 4.13.2, 4.13.1, 4.13.0, 4.12.1, 4.12.0, 4.11.1, 4.11.0, 4.10.0, 4.9.2, 4.9.1, 4.9 and 4.8) from [cdnjs](https://cdnjs.com/libraries/free-jqgrid) one can use the following URLs
```html
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.13.6/css/ui.jqgrid.min.css">
<script src="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.13.6/js/i18n/grid.locale-de.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.13.6/js/jquery.jqgrid.min.js"></script>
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
<link rel="stylesheet"
    href="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.13.6/css/ui.jqgrid.min.css"
    integrity="sha384-CqtBD/r5XiTLDzzdbg7extTbeSgommjlZLXH8Rnb1rQ0/PEA8XuLA6lxOMuMQrKU"
    crossorigin="anonymous">
<script src="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.13.6/js/jquery.jqgrid.min.js"
    integrity="sha384-xUKt1/eYqS8nczeHblJ4U+prmT/zUWtjNu5HfoAlh0nVbOLxXoxaytwmSA3T47/y"
    crossorigin="anonymous"></script>
```
Non-minimizes files:
```html
<link rel="stylesheet"
    href="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.13.6/css/ui.jqgrid.css"
    integrity="sha384-WdANg6d6IRNU6R9XZspNOphomT7o4/DtJJN8Kb8ebB8Sz1m7A5/jIVUmpxDV6TlC"
    crossorigin="anonymous">
<script src="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.13.6/js/jquery.jqgrid.src.js"
    integrity="sha384-fnZqKR01X5nx/dvDwvyGqkVdQujmvtXD1SQ7WWNtFe+g/7d9cfPP706ziNrr6R+n"
    crossorigin="anonymous"></script>
```
Some other files from plugins folder:
```html
<script src="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.13.6/plugins/grid.odata.min.js"
    integrity="sha384-qhtfPPAV/lQmpDMjclug7sw1YQwR3UtPviuSLdzZZClxJfNMWVDDcB3iCtOgcRnt"
    crossorigin="anonymous"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.13.6/plugins/jquery.contextmenu.min.js"
    integrity="sha384-kBPtOJzB9dl0f+vkgQKR1f6BsxtYmCS8fFvhdukidPoVrEU0YgXyW+S4BF2Gj/KB"
    crossorigin="anonymous"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.13.6/plugins/jquery.contextmenu-ui.min.js"
    integrity="sha384-WP38Ww6YTDeOylwBl7zOQ4N923M7K8cznX7fqryJ790b8i6C2VNV9tQcMn1g/VIT"
    crossorigin="anonymous"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.13.6/plugins/jquery.createcontexmenufromnavigatorbuttons.min.js"
    integrity="sha384-uzALYjkF0dGWHC1UusZpa10qAfNaLcA8Se+OYfWg0MPZdjm31zvIzbEQy8WPcInx"
    crossorigin="anonymous"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.13.6/plugins/jquery.jqgrid.showhidecolumnmenu.min.js"
    integrity="sha384-TsotAS/zbPJP3OClvVJprSq3Vc8KL6Cq1MkbKy790M+j9Z8eBbsb2+GOhCoDGNop"
    crossorigin="anonymous"></script>
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.13.6/plugins/ui.multiselect.min.css"
    integrity="sha384-ZiGiMTFP/JPxu5YXtclEjVDGZHbKOP2RBpOke65fQkSTg9yVHjpIBz3heEG6/7ja"
    crossorigin="anonymous">
<script src="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.13.6/plugins/ui.multiselect.min.js"
    integrity="sha384-wUQm7CiX6e0KABve3oqrZR9O5/lklMFMx6E5nZdHhQkzu63L+tlf+fE7QOwU2lbL"
    crossorigin="anonymous"></script>
```
You can use https://www.srihash.org/ to calculate `sha384` values and the corresponding `<link>` or `<script>` for any other free jqGrid file.


#### Access GitHib code from RawGit

It somebody wants to test the *latest* version of free jqGrid one can load it directly from GitHib using [RawGit](https://rawgit.com/) service:
```html
<link rel="stylesheet" href="https://rawgit.com/free-jqgrid/jqGrid/master/css/ui.jqgrid.css"/>
<script src="https://rawgit.com/free-jqgrid/jqGrid/master/js/i18n/grid.locale-de.js"></script>
<script src="https://rawgit.com/free-jqgrid/jqGrid/master/js/jquery.jqgrid.src.js"></script>
```
