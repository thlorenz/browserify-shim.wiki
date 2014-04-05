## Examples of how to configure browserify-shim for certain libraries

## Setup browserify-shim

All recipes below assume that you installed and registered browserify-shim with browserify like so:

### `package.json`

```json
{
  "browserify": {
    "transform": [ "browserify-shim" ]
  },
  "dependencies": {
    "browserify-shim": "~3.2.0"
  }
}
```
## jquery bundled

**Note:** the latest jquery can be installed from npm and needs no shimming

### `package.json`

```json
{
  "browser": {
    "jquery": "./js/vendor/jquery.js"
  },
  "browserify-shim": {
    "jquery": "$",
  }
}
```

### Use it in your code

```js
var $ = require('jquery');
```

## THREE as global

### `package.json`

```json
{
 "browserify-shim": {
    "three": "global:THREE"
  }
}
```

### `index.html`

```html
<head>
  <meta charset=utf-8 />
  <script type="text/javascript" src="http://cdnjs.cloudflare.com/ajax/libs/three.js/r61/three.min.js"></script>
</head>
```

### Use it in your code

```js
var THREE = require('three');
```

## Ember which depends on handlebars and jquery

**Note:** the latest jquery and handlebars can be installed from npm and need no shimming

### `package.json`

```json
{
 "browser": {
    "jquery": "./vendor/jquery/jquery.js",
    "handlebars": "./vendor/handlebars/handlebars.js",
    "ember": "./vendor/ember/ember.js"
},
"browserify-shim": {
    "jquery": "$",
    "handlebars": "Handlebars",
    "ember": {
      "exports": "Ember",
      "depends": [
        "jquery:jQuery",
        "handlebars:Handlebars"
      ]
    }
  }
}
```

### Use it in your code

```js
var Ember = require('ember');
```