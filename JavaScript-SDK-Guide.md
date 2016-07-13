# Dependencies

City SDK has a few dependencies. In order to use City SDK in the browser, the dependencies must be loaded before City SDK is loaded.

1. [jQuery](https://jquery.com/) (v2.2.4)
2. [Terraformer](https://github.com/Esri/Terraformer) (v1.0.5)
3. [ArcGIS Parser](https://github.com/Esri/terraformer-arcgis-parser) (v1.0.4)
4. [ES6 Promise Polyfill](https://github.com/then/promise) (v7.1.1)

If you're using [Bower](https://bower.io/) or [NPM](https://www.npmjs.com/) to install City SDK, the dependencies will also be installed automatically. So there's no need to run `bower install` or `npm install` for each dependency.

### Simple Browser Use

If you just want to use script tags, load the files in the following order.

```html
<!DOCTYPE html>
<script src="https://ajax.googleapis.com/ajax/libs/jquery/2.2.4/jquery.min.js"></script>
<script src="https://cdn-geoweb.s3.amazonaws.com/terraformer/1.0.5/terraformer.min.js"></script>
<script src="https://cdn-geoweb.s3.amazonaws.com/terraformer-arcgis-parser/1.0.4/terraformer-arcgis-parser.min.js"></script>
<script src="https://www.promisejs.org/polyfills/promise-6.1.0.js"></script>
<script src="https://s3.amazonaws.com/citysdk/releases/0.2.0/citysdk.js"></script>
```

### Using with Require.js

If you're using Require.js, you need to declare the paths for each dependency so that Require knows to load them. Add a `shim` for City SDK so that all its dependencies are loaded first.

```javascript
// main.js
require.config({
  paths: {
    citysdk: 'path/to/citysdk',
    jquery: 'path/to/jquery',
    terraformer: 'path/to/terraformer',
    arcgisParser: 'path/to/arcgisParser',
    promise: 'path/to/promise'
  },

  shim: {
    citysdk: ['jquery', 'arcgisParser', 'promise'],
    arcgisParser: ['terraformer']
  }
});

require(['citysdk'], function(CitySdk) {
  let request = {
    variables: ['income', 'population'],
    level: 'state',
    state: 'MD',
    sublevel: true,
    apikey: '<your api key here>'
  }

  CitySdk.request(request).then((response) => {
    console.log(response);
  });
});
```

### Using with Browserify

```javascript
const CitySdk = require('citysdk');

let request = {
  variables: ['income', 'population'],
  level: 'state',
  state: 'MD',
  sublevel: true,
  apikey: '<your api key here>'
}

CitySdk.request(request).then((response) => {
 console.log(response);
});
```