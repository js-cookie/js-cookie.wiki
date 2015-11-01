Reference version: [2.0.3](https://github.com/js-cookie/js-cookie/tree/v2.0.3)

It is pretty easy to integrate js-cookie with [Angular](https://angularjs.org/) 1.x by creating a simple [Factory](https://docs.angularjs.org/guide/providers#factory-recipe).

```javascript
var appModule = angular.module('app', []);

appModule.factory('cookies', function() {
  return Cookies.noConflict();
});
```

You just need to load [js.cookie.js](https://cdnjs.cloudflare.com/ajax/libs/js-cookie/2.0.3/js.cookie.js) ([minified version](https://cdnjs.cloudflare.com/ajax/libs/js-cookie/2.0.3/js.cookie.min.js)) before your `angular.js` file for this to work.

The `.noConflict()` method is used only in browser environments that load `Cookies` as a global variable, [see the docs here](https://github.com/js-cookie/js-cookie/tree/v2.0.3#namespace-conflicts). It is not necessary in [UMD or AMD](http://davidbcalhoun.com/2014/what-is-amd-commonjs-and-umd/) environments, thus we don't expose the `.noConflict()` method there.

Due to the nature of the ["converter"](https://github.com/js-cookie/js-cookie/tree/v2.0.3#converter) API, it is also possible to easily create specific instances for each server-side encoding type.

Let's take for example PHP, that by default convert spaces (` `) to pluses (`+`) in the server. To be able to read it, we have to decode it properly using a Factory that creates a new `phpCookie` instance:

```javascript
appModule.factory('phpCookies', function() {
  return Cookies
    .noConflict()
    .withConverter(function(value, name) {
      return value
            // Decode the plus sign to spaces
            .replace(/\+/g, ' ')
            // Decode all characters according to the "encodeURIComponent" spec
            .replace(/(%[0-9A-Z]{2})+/g, decodeURIComponent);
    });
});
```

The usage would be something like this:

```javascript
appModule.service('customDataStore', ['phpCookies', function(phpCookies) {
  this.storeData = function(data) {
    phpCookies.set('data', data);
  };
  this.containsStoredData = function() {
    return phpCookies.get('data');
  }
}]);
appModule.controller('customController', function(customDataStore) {
  console.log(customDataStore.containsStoredData('name')); // => false
  customDataStore.storeData('name');
  console.log(customDataStore.containsStoredData('name')); // => true
});
```