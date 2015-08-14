[ngDraggable Github](https://github.com/fatlinesofcode/ngDraggable)

# Setting Up

* `bower install ngDraggable --save`
* `bower install ngDraggable --save-dev`
* Require ngDraggable in `index.html`
`<script src="ngDraggable.js"></script>`
* Add `'ngDraggable'` dependency to angular.module in `app.js` and `controllers.js`
`angular.module('app', ['ngDraggable']);`
`angular.module('starter.controllers', ['ngDraggable'])`
* This is the draggable component
```
<div class="foodItem" ng-repeat="item in foods" ng-drag="true" ng-drag-data="item" ng-hide="visibilityControl">
  <img ng-src="{{item.location}}" />
</div>
```
* It may seem retarded, but ng-repeat for draggable items is absolutely necessary for dropping to work
* Remember to use ng-src and not just src or moustaches don't work
* This is the droppable component
```
<div class="starterKnomi" ng-drop="true" ng-drop-success="onDropComplete()"></div>
```
* This goes into the controller for expressions to run on drop success
```
$scope.onDropComplete = function() {
  $scope.visibilityControl = !$scope.visibilityControl;
    setTimeout(function () {
      $scope.$apply(function() {
        $scope.visibilityControl = !$scope.visibilityControl;
      });
    }, 1000);
  };
```
* This is the factory that provides food items, remember to include them in controllers
```
.factory('foodFactory', function(){
  var food = [{
    id: 0,
    name: 'Sandwich',
    location: './img/sammich.png'
  }, {
    id: 1,
    name: 'Rice',
    location: './img/rice.png'
  }, {
    id: 2,
    name: 'Taco',
    location: './img/taco.png'
  }];

  return {
    randomFood: function() {
      return food[Math.floor(Math.random() * food.length)]
    }
  }
})
```
