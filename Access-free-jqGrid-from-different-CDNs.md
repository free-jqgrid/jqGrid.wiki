### Introduction

Content delivery network (CDNs) can improve the loading time of JavaScript files and to increase the probability that the client *already have* the files in the web browser cache. Free jqGrid are already placed on public CDNs. We recommend to use the described below origins in all cases if the clients have access to Internet.

#### Access from cdnjs

To access free jqGrid 4.15.0 (or the old versions from 4.8 till 4.14.1) from [cdnjs](https://cdnjs.com/libraries/free-jqgrid) one can use the following URLs
```html
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.15.0/css/ui.jqgrid.min.css">
<script src="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.15.0/i18n/min/grid.locale-de.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.15.0/jquery.jqgrid.min.js"></script>
```

#### Access from jsDelivr CDN

free jqGrid 4.15.0 (or the old versions from 4.8 till 4.14.1) is available from [jsDelivr CDN](http://www.jsdelivr.com/#!free-jqgrid). 
```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/free-jqgrid@4.15.0/css/ui.jqgrid.min.css">
<script src="https://cdn.jsdelivr.net/npm/free-jqgrid@4.15.0/js/i18n/min/grid.locale-de.js"></script>
<script src="https://cdn.jsdelivr.net/npm/free-jqgrid@4.14.14.15.0/js/jquery.jqgrid.min.js"></script>
```
jsDelivr CDN provides some advanced features like the usage of [version aliasing](https://github.com/jsdelivr/jsdelivr#version-aliasing):
```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/free-jqgrid@latest/css/ui.jqgrid.min.css">
<script src="https://cdn.jsdelivr.net/npm/free-jqgrid@latest/js/i18n/min/grid.locale-de.js"></script>
<script src="https://cdn.jsdelivr.net/npm/free-jqgrid@latest/js/jquery.jqgrid.min.js"></script>

```
or loading of multiple files at once:
```html
<script src="https://cdn.jsdelivr.net/combine/npm/free-jqgrid@4.15.0/js/i18n/min/grid.locale-de.js,npm/free-jqgrid@4.15.0/js/jquery.jqgrid.min.js"></script>
```
See [here](https://github.com/jsdelivr/jsdelivr#combine-multiple-files) additional information about combining multiple files.

#### Usage CDN with Integrity attribute

Subresource Integrity (SRI) is [W3C specification](https://www.w3.org/TR/SRI/) that allows to ensure that resources hosted on third-party servers have not been modified server-side by an attacker to include malicious content. The usage of SRI is recommended as a best-practice, whenever libraries are loaded from a third-party source. One can read more about SRI for example [here](https://developer.mozilla.org/en-US/docs/Web/Security/Subresource_Integrity) and [here](https://frederik-braun.com/using-subresource-integrity.html). Below are the URLs to `ui.jqgrid.min.css`, `ui.jqgrid.css`, `jquery.jqgrid.min.js` and `jquery.jqgrid.src.js` with `sha384` integrity attribute:

```html
<link rel="stylesheet" crossorigin="anonymous"
    href="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.15.0/css/ui.jqgrid.min.css"
    integrity="sha384-FSdixYcR3EEuz8aEbzdSGQ5hU+Wszmd7Rdgh0tzzgou8457PdvEFYwNWG0Fre9hm">

<script crossorigin="anonymous"
    src="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.15.0/jquery.jqgrid.min.js"
    integrity="sha384-28IYhde3MgfwYZVainq2+0vjTewqUS0KyERqnDXsVVXfQ6JvJ7qv4EKcVnST0KuS"></script>
```
Non-minimizes files:
```html
<link rel="stylesheet" crossorigin="anonymous"
    href="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.15.0/css/ui.jqgrid.css"
    integrity="sha384-szYwWc2cTAjnd0+1C3/Tj1+Z2pYVWm6NLVcPUH+dLB3NXhBtVS4n5DG0piwluMQR">
<script crossorigin="anonymous"
    src="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.15.0/jquery.jqgrid.src.js"
    integrity="sha384-v/LpW/1qgMwwo8qHCNflqutTDCJBBMEKQHF2qW+yOgYmZsScy9luW5P5cJyfvfu3"></script>
```
Some other files from plugins folder:
```html
<script crossorigin="anonymous"
    src="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.14.1/plugins/min/grid.odata.js"
    integrity="sha384-V66RZ6CNFWHFDBn0x+vEP/qu9nnUZlbyTl2x8nizbRx8v/hTIoHgOhCXWoVAABlE"></script>
<script crossorigin="anonymous"
    src="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.14.1/plugins/min/jquery.contextmenu.js"
    integrity="sha384-BZ7u8hBKezMB5+JSobvpwM906TTT1qMsuAnUUpmeWs4xenfSzp/AnBzoqbRlDPjD"></script>
<script crossorigin="anonymous"
    src="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.14.1/plugins/min/jquery.contextmenu-ui.js"
    integrity="sha384-YWgn4fs4kTKeeT+4JIpYe18nihg8/rDxOXSdSuKQ0c2uhKS/DmAUv10Rw/OMcdvh"></script>
<script crossorigin="anonymous"
    src="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.14.1/plugins/min/jquery.createcontexmenufromnavigatorbuttons.js"
    integrity="sha384-H4jvFcwKTv7GScq9y6TiOFVxapS7GNxjRtzyTc9R4vKhRudn6q35GA/1+A6LN6Z+"></script>
<script crossorigin="anonymous"
    src="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.14.1/plugins/min/jquery.jqgrid.showhidecolumnmenu.js"
    integrity="sha384-je+Wp6I4y+VN2h5anS4QcaeCkyhrJOrWxehkX4V0G28lqnUTZ10RKirjAOHdtr2S"></script>
<link rel="stylesheet" crossorigin="anonymous"
    href="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.14.1/plugins/css/ui.multiselect.min.css"
    integrity="sha384-L0SEf31uON9DP1ey3iXHu+7SdlOS/ZQ9dYhQzqPQw9Zb4+lvyXkgVItoHWsMNdbb">
<script crossorigin="anonymous"
    src="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.14.1/plugins/min/ui.multiselect.js"
    integrity="sha384-w1edV5oIxglPz+1sqJ9TaQd+BkBK2KyhxDVKYloxhZMdO7+W+t2VyPv3ylKTToxi"></script>
```
You can use https://www.srihash.org/ to calculate `sha384` values and the corresponding `<link>` or `<script>` for any other free jqGrid file.


#### Access GitHib code from RawGit

It somebody wants to test the *latest* version of free jqGrid one can load it directly from GitHib using [RawGit](https://rawgit.com/) service:
```html
<link rel="stylesheet" href="https://rawgit.com/free-jqgrid/jqGrid/master/css/ui.jqgrid.css"/>
<script src="https://rawgit.com/free-jqgrid/jqGrid/master/js/i18n/grid.locale-de.js"></script>
<script src="https://rawgit.com/free-jqgrid/jqGrid/master/js/jquery.jqgrid.src.js"></script>
```
