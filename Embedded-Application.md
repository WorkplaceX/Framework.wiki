WorkplaceX business applications can run as stand alone applications or embedded for example in a company web page.

Add the following minimal code to your page:

```html
<html>
    <head>
      <link rel="stylesheet" href="http://demo.workplacex.com/styles.css?embedded">
      <link rel="stylesheet" href="http://demo.workplacex.com/stylesApplication.css?embedded" />
    </head>
    <body>
        <h1>This is the demo application</h1>
        <div data-app=""></div>
        <script>var browserJson = {"RequestUrl":"http://demo.workplacex.com/"};</script>
        <script src="http://demo.workplacex.com/inline.bundle.js"></script>
        <script src="http://demo.workplacex.com/polyfills.bundle.js"></script>
        <script src="http://demo.workplacex.com/vendor.bundle.js"></script>
        <script src="http://demo.workplacex.com/main.bundle.js"></script>
    </body>
</html>
```
The div tag with "data-app" attribute is the location where the application is rendered.
