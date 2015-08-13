1. Install the local notifications plugin `cordova plugin add de.appplant.cordova.plugin.local-notification`
* `bower install ngCordova --save`
* In `index.html`, require the minified ngCordova files
```<!-- cordova script (this will be a 404 during development) -->
    <script src="lib/ngCordova/dist/ng-cordova.min.js"></script>
    <script src="cordova.js"></script>```
* Inject ngCordova dependency into `angular.module` in `app.js` file
`angular.module('starter', ['ionic', 'starter.controllers', 'starter.services', 'ngCordova'])`
* (Not a typo repeat) Inject ngCordova dependency into `angular.module` in `controllers.js` file
`angular.module('starter.controllers', ['ngCordova'])`
* Inject `$cordovaLocalNotification` into `KnomiCtrl`
`.controller('KnomiCtrl', function($scope, $cordovaLocalNotification) {})`
* Make a button, assign `ng-click="notify()"` to it
* Write this function into the controller
```$scope.notify = function() {
    console.log('working')
    var now = new Date().getTime();
    var timeInSeconds = 7
    _X_sec_from_now = new Date(now + timeInSeconds *1000);
    $cordovaLocalNotification.schedule({
      id: 1,
      title: "Title",
      text: "This is a notification",
      at: _X_sec_from_now,
    });
  };```