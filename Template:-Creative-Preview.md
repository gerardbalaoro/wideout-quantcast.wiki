This is a modified template for the creative preview / client review page.

### Features
- Better and modern structure
- Easy to implement
- Responsive style

### How to use

Before anything else, download
<a href="../raw/develop/templates/creativepreview/demo.html" target="_blank" download>the template</a>.

> If the link does not trigger a download, right-click the page and save as "demo.html"

Open the file in your preferred editor to add, remove, and update the creative list.
The only thing you need to modify are these parts of the code conveniently location
near the top of the file.

```html
<script type="text/javascript">
  // Name of default ad to load
  var AD_INIT = '300x600';
  // List of ads, set all properties
  var AD_LIST = [
    { name: '120x600', url: '120x600/120x600.html', height: 600, width: 120 },
    { name: '160x600', url: '160x600/160x600.html', height: 600, width: 160 },
    { name: '300x250', url: '300x250/300x250.html', height: 250, width: 300 },
    { name: '300x600', url: '300x600/300x600.html', height: 600, width: 300 },
    { name: '300x50', url: '300x50/300x50.html', height: 50, width: 300 },
    { name: '320x50', url: '320x50/320x50.html', height: 50, width: 320 },
    { name: '468x60', url: '468x60/468x60.html', height: 60, width: 468 },
    { name: '728x90', url: '728x90/728x90.html', height: 90, width: 728 },
    { name: '970x250', url: '970x250/970x250.html', height: 250, width: 970 }
  ];
```

To set the default creative to show on page load, change the value
of the `AD_INIT` variable.

```js
var AD_INIT = '300x250'
// will now show creative named "300x250" on page load
```

The `AD_LIST` variable is an array or a list of creatives.
Each creative should be an object the follows the structure below.

```js
{ name: 'NAME_OF_THE_CREATIVE', url: 'PATH_TO_CREATIVE_HTML', height: CREATIVE_HEIGHT, width: CREATIVE_WIDTH }
```

Adding and remove creatives can be done by adding or removing a line.
To edit an existing creative, simply update the values.
Remember that each creative must be separated by comma (`,`).