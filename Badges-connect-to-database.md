# Badges

#### Tabs view

To get an icon badge (the red alert type ones), in `tabs.html` you need:

```html
<ion-tab title="Questions" badge="availableQuestions" badge-style="badge-assertive" icon-off="ion-ios-lightbulb-outline" icon-on="ion-ios-lightbulb" href="#/tab/questions">
    <ion-nav-view name="tab-questions"></ion-nav-view>
</ion-tab>
```

Where `availableQuestions` will be a variable set in your controller.

#### Application routing

You need to set a controller for the `tabs.html` in `app.js`"

```javascript
  // setup an abstract state for the tabs directive
    .state('tab', {
    url: '/tab',
    abstract: true,
    templateUrl: 'templates/tabs.html',
    controller: 'TabCtrl'
  })
```

#### Controller

In `controllers.js` add the `TabCtrl` and give it `$scope`:

```javascript
.controller('TabCtrl', function($scope) {

})
```

#### Firebase

In the controller we set a counter (`availableCount`), reference the database (`qRef`), iterate through every item (`snapshot.forEach()`) and pull out the `isAvailable` value, adding to the counter whenever it is `true` and finally set the result of the counter to our scoped variable in the badge attribute of our tab (`availableQuestions`)

```javascript
  var qRef =  new Firebase('https://studymemoria.firebaseio.com/MyStudies');

  qRef.on("value", function(snapshot) {
    var availableCount = 0;
    snapshot.forEach(function(question) {
      if (question.child('isAvailable').val()) {
        availableCount += 1
      }
    })
    $scope.availableQuestions = availableCount;
  });
```

