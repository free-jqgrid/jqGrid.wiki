### Introduction

Content delivery network (CDNs) can improve the loading time of JavaScript files and to increase the probability that the client *already have* the files in the web browser cache. Free jqGrid are already placed on public CDNs. We recommend to use the described below origins in all cases if the clients have access to Internet.

#### Access from cdnjs

To access free jqGrid 4.13.1 (or the old versions 4.13.0, 4.12.1, 4.12.0, 4.11.1, 4.11.0, 4.10.0, 4.9.2, 4.9.1, 4.9 and 4.8) from [cdnjs](https://cdnjs.com/libraries/free-jqgrid) one can use the following URLs
```html
<link rel="stylesheet" href="//cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.13.1/css/ui.jqgrid.min.css">
<script src="//cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.13.1/js/i18n/grid.locale-de.min.js"></script>
<script src="//cdnjs.cloudflare.com/ajax/libs/free-jqgrid/4.13.1/js/jquery.jqgrid.min.js"></script>
```

#### Access from jsDelivr CDN

free jqGrid 4.13.0 (or the old versions 4.12.1, 4.12.0, 4.11.1, 4.11.0, 4.10.0, 4.9.2, 4.9.1, 4.9 and 4.8) is available from [jsDelivr CDN](http://www.jsdelivr.com/#!free-jqgrid). 
```html
<link rel="stylesheet" href="//cdn.jsdelivr.net/free-jqgrid/4.13.0/css/ui.jqgrid.min.css">
<script src="//cdn.jsdelivr.net/free-jqgrid/4.13.0/js/i18n/grid.locale-de.min.js"></script>
<script src="//cdn.jsdelivr.net/free-jqgrid/4.13.0/js/jquery.jqgrid.min.js"></script>
```
jsDelivr CDN provides some advanced features like the usage of [version aliasing](https://github.com/jsdelivr/jsdelivr#version-aliasing):
```html
<link rel="stylesheet" href="//cdn.jsdelivr.net/free-jqgrid/latest/css/ui.jqgrid.css">
<script src="//cdn.jsdelivr.net/free-jqgrid/latest/js/i18n/grid.locale-de.js"></script>
<script src="//cdn.jsdelivr.net/free-jqgrid/latest/js/jquery.jqgrid.min.js"></script>

```
or loading of multiple files at once:
```html
<script src="http://cdn.jsdelivr.net/g/free-jqgrid(js/i18n/grid.locale-de.js+js/jquery.jqgrid.min.js)"></script>
```
or
```html
<script src="http://cdn.jsdelivr.net/g/free-jqgrid(js/i18n/grid.locale-de.js+js/jquery.jqgrid.min.js+plugins/ui.multiselect.js)"></script>
```

#### Usage CDN with Integrity attribute

Subresource Integrity (SRI) is [W3C specification](https://www.w3.org/TR/SRI/) that allows to ensure that resources hosted on third-party servers have not been modified server-side by an attacker to include malicious content. The usage of SRI is recommended as a best-practice, whenever libraries are loaded from a third-party source. One can read more about SRI for example [here](https://developer.mozilla.org/en-US/docs/Web/Security/Subresource_Integrity) and [here](https://frederik-braun.com/using-subresource-integrity.html). Below are the URLs to `ui.jqgrid.min.css`, `ui.jqgrid.css`, `jquery.jqgrid.min.js` and `jquery.jqgrid.src.js` with `sha384` integrity attribute:

```html
<script src="https://cdn.jsdelivr.net/free-jqgrid/4.13.0/js/jquery.jqgrid.src.js"
        integrity="sha384-e8yHpV3A/IEOKggsthGGaG1pfiUUwkUZ7uA3Xe7cD3WM80ynK4owoHQDjPr/8t2G"
        crossorigin="anonymous"></script>
<script src="https://cdn.jsdelivr.net/free-jqgrid/4.13.0/js/jquery.jqgrid.min.js"
        integrity="sha384-6F9lXbmTKy40zuNQ4FoY2RRthUdqGgH2DULjJ8VPwMtUM3Fjc0l/58TNelRegzr4"
        crossorigin="anonymous"></script>
<link rel="stylesheet"
      href="https://cdn.jsdelivr.net/free-jqgrid/4.13.0/css/ui.jqgrid.min.css"
      integrity="sha384-cL65p0q0mFp1yAECOkpr+3fczD/x/QMOpyfCNdAl0OH3hnEp+cy+YBbEyHKIUzn6"
      crossorigin="anonymous">
<link rel="stylesheet"
      href="https://cdn.jsdelivr.net/free-jqgrid/4.13.0/css/ui.jqgrid.css"
      integrity="sha384-O2JxieVLl2TAR+mHKa2jNWqrxCwwqdP4R4PnkNeLlIjreylpIzqWSQ+yesa7INti"
      crossorigin="anonymous">
```
You can use https://www.srihash.org/ to calculate `sha384` values and the corresponding `<link>` or `<script>` for any other free jqGrid file.


#### Access GitHib code from RawGit

It somebody wants to test the *latest* version of free jqGrid one can load it directly from GitHib using [RawGit](http://rawgit.com/) service:
```html
<link rel="stylesheet" href="//rawgit.com/free-jqgrid/jqGrid/master/css/ui.jqgrid.css"/>
<script src="//rawgit.com/free-jqgrid/jqGrid/master/js/i18n/grid.locale-de.js"></script>
<script src="//rawgit.com/free-jqgrid/jqGrid/master/js/jquery.jqgrid.src.js"></script>
```
