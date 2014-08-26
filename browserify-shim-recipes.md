## Examples of how to configure browserify-shim for certain libraries or advanced browserify features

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

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](http://doctoc.herokuapp.com/)*

- [jquery bundled](#jquery-bundled)
	- [`package.json`](#packagejson-1)
	- [Use it in your code](#use-it-in-your-code)
- [THREE as global](#three-as-global)
	- [`package.json`](#packagejson-2)
	- [`index.html`](#indexhtml)
	- [Use it in your code](#use-it-in-your-code-1)
- [Ember which depends on handlebars and jquery](#ember-which-depends-on-handlebars-and-jquery)
	- [`package.json`](#packagejson-3)
	- [Use it in your code](#use-it-in-your-code-2)
- [browserify-shim and external bundles](#browserify-shim-and-external-bundles)
	- [`package.json`](#packagejson-4)
	- [Use it in your code](#use-it-in-your-code-3)
	- [Bundling] (#bundling)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## jquery bundled

**Note:** the latest jquery can be installed from npm and needs no shimming

### `package.json`

```json
{
  "browser": {
    "jquery": "./js/vendor/jquery.js"
  },
  "browserify-shim": {
    "jquery": "$"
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


## browserify-shim and external bundles

### `package.json`

```json
{
 "browser": {
    "angular": "./vendor/angular/angular.js",
    "angular-resource": "./vendor/angular-resource/angular-resource.js"
},
"browserify-shim": {
    "angular": "angular",
    "angular-resource": {
      "exports": "angular.module('ngResource')",
      "depends": [
        "angular"
      ]
    }
  }
}
```

### Use it in your code

```js
module.exports = require('angular').module('app', [ require('angular-resource').name ]);
```

### Bundling

**Note:** we need to set the alias in the expose field while bundling the libs, and use the alias when we bundle the app specific code.

```js
browserify()
    .require(require.resolve('./vendor/angular/angular.js'), { expose: 'angular' })
    .require(require.resolve('./vendor/angular-resource/angular-resource.js'), { expose: 'angular-resource' })
    .bundle(function(err, libs) {
        fs.writeFile('./dist/libs.js', libs);
    });

browserify()
    .require(require.resolve('./app/main.js'))
    .external('angular')
    .external('angular-resource')
    .bundle(function(err, main) {
        fs.writeFile('./dist/main.js', main);
    });
```
