### Introduction

Content delivery network (CDNs) can improve the loading time of JavaScript files and to increase the probability that the client *already have* the files in the web browser cache. Free jqGrid are already placed on public CDNs. We recommend to use the described below origins in all cases if the clients have access to Internet.

#### Access from cdnjs

To access free jqGrid 4.13.4 (or the old versions 4.13.3, 4.13.2, 4.13.1, 4.13.0, 4.12.1, 4.12.0, 4.11.1, 4.11.0, 4.10.0, 4.9.2, 4.9.1, 4.9 and 4.8) from [cdnjs](https://cdnjs.com/libraries/free-jqgrid) one can use the following URLs
```html
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.13.4/css/ui.jqgrid.min.css">
<script src="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.13.4/js/i18n/grid.locale-de.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.13.4/js/jquery.jqgrid.min.js"></script>
```

#### Access from jsDelivr CDN

free jqGrid 4.13.4 (or the old versions 4.13.3, 4.13.2, 4.13.1, 4.13.0, 4.12.1, 4.12.0, 4.11.1, 4.11.0, 4.10.0, 4.9.2, 4.9.1, 4.9 and 4.8) is available from [jsDelivr CDN](http://www.jsdelivr.com/#!free-jqgrid). 
```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/free-jqgrid/4.13.4/css/ui.jqgrid.min.css">
<script src="https://cdn.jsdelivr.net/free-jqgrid/4.13.4/js/i18n/grid.locale-de.min.js"></script>
<script src="https://cdn.jsdelivr.net/free-jqgrid/4.13.4/js/jquery.jqgrid.min.js"></script>
```
jsDelivr CDN provides some advanced features like the usage of [version aliasing](https://github.com/jsdelivr/jsdelivr#version-aliasing):
```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/free-jqgrid/latest/css/ui.jqgrid.css">
<script src="https://cdn.jsdelivr.net/free-jqgrid/latest/js/i18n/grid.locale-de.js"></script>
<script src="https://cdn.jsdelivr.net/free-jqgrid/latest/js/jquery.jqgrid.min.js"></script>

```
or loading of multiple files at once:
```html
<script src="https://cdn.jsdelivr.net/g/free-jqgrid@4.13.4(js/i18n/grid.locale-de.min.js+js/jquery.jqgrid.min.js)"></script>
```
or
```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/g/free-jqgrid@4.13.3(plugins/ui.multiselect.min.css+css/ui.jqgrid.min.css)">
<script src="https://cdn.jsdelivr.net/g/free-jqgrid@4.13.4(plugins/ui.multiselect.min.js+js/i18n/grid.locale-de.min.js+js/jquery.jqgrid.min.js)"></script>
```

#### Usage CDN with Integrity attribute

Subresource Integrity (SRI) is [W3C specification](https://www.w3.org/TR/SRI/) that allows to ensure that resources hosted on third-party servers have not been modified server-side by an attacker to include malicious content. The usage of SRI is recommended as a best-practice, whenever libraries are loaded from a third-party source. One can read more about SRI for example [here](https://developer.mozilla.org/en-US/docs/Web/Security/Subresource_Integrity) and [here](https://frederik-braun.com/using-subresource-integrity.html). Below are the URLs to `ui.jqgrid.min.css`, `ui.jqgrid.css`, `jquery.jqgrid.min.js` and `jquery.jqgrid.src.js` with `sha384` integrity attribute:

```html
<link rel="stylesheet"
    href="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.13.4/css/ui.jqgrid.min.css"
    integrity="sha384-0EvQ5eNIJgWyWab3EDJ5KrXBw5m9YI8Yivsg4oSzfywJ7p4Mtt3TENRzkc+TF4y4"
    crossorigin="anonymous">
<script src="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.13.4/js/jquery.jqgrid.min.js"
    integrity="sha384-0k4qTU5Ro/vj5Lqz5F5IQwuNviTRd8tbdkcC2uuLR/8TaNIjiFIJhZf9X3nL2iMA"
    crossorigin="anonymous"></script>
```
Non-minimizes files:
```html
<link rel="stylesheet"
    href="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.13.4/css/ui.jqgrid.css"
    integrity="sha384-8FgbQ0oKUkr9O2f7fdtHOF6nmC4GlFt1J+UmUmegOMAXB2JmyhDM1LaXg9H7TDZt"
    crossorigin="anonymous">
<script src="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.13.4/js/jquery.jqgrid.src.js"
    integrity="sha384-RUZOfgd/2lSPKC2X3dWAvTIKhRA24XMvFlPkalbL9VCnN7b2X8Ein38cMLQaPkv9"
    crossorigin="anonymous"></script>
```
Some other files from plugins folder:
```html
<script src="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.13.4/plugins/grid.odata.min.js"
    integrity="sha384-9mTo+Y7EJohbBv55vQzTGgqOtQqHJc+waZ+FeyPFsqfAa3czXp1Z10kXNxnBOaVs"
    crossorigin="anonymous"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.13.4/plugins/jquery.contextmenu.min.js"
    integrity="sha384-M3b/Aptccj/UAeceUIss0Q7mlUa3yqfMGqDw9WGJ0ZtvMJMa4hSK3VIJiUxURbGV"
    crossorigin="anonymous"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.13.4/plugins/jquery.contextmenu-ui.min.js"
    integrity="sha384-UxmU+IYkgApBMJ00OSwzX/wRBWETFdW0bKjkBejqLhvMd/XDhyX0tG7ZumEs4OvW"
    crossorigin="anonymous"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.13.4/plugins/jquery.createcontexmenufromnavigatorbuttons.min.js"
    integrity="sha384-RTYXAprPhbGDQ2GMvZgpbeXj3GIJOMNGqqCL9Jici4ikvRSMZdTdXSra7r/yYhgK"
    crossorigin="anonymous"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.13.4/plugins/jquery.jqgrid.showhidecolumnmenu.min.js"
    integrity="sha384-qJS7ragI+XLf0hr8leDQrH0dVRrQeK1zrR9mZFO6vPwyedvlYcjKTRcSQ1Drp+rZ"
    crossorigin="anonymous"></script>
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.13.4/plugins/ui.multiselect.min.css"
    integrity="sha384-ZiGiMTFP/JPxu5YXtclEjVDGZHbKOP2RBpOke65fQkSTg9yVHjpIBz3heEG6/7ja"
    crossorigin="anonymous">
<script src="https://cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.13.4/plugins/ui.multiselect.min.js"
    integrity="sha384-NrAnGBGjwjZspUViA2F5wJAZyC03l65Oaz39yB5Y3YDclQeASNM5luBMgPfDJRKE"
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
