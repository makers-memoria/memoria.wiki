[Official Modal Docs](http://ionicframework.com/docs/api/service/$ionicModal/)

* Add `$ionicModal` as a dependency in the controller that's operating in the view with the modal

`.controller('KnomiCtrl', function($scope, ..., $ionicModal) {...})`
* The modal config is placed in the controller

```
$ionicModal.fromTemplateUrl('my-modal.html', {
    scope: $scope,
    animation: 'slide-in-up'
  }).then(function(modal) {
    $scope.modal = modal;
});
```
* The code for the modal itself goes into the view

```
<script id="my-modal.html" type="text/ng-template">
      <ion-modal-view>
        <ion-header-bar>
          <h1 class="title">You did it!</h1>
        </ion-header-bar>

        <ion-content>
          <div class="knomiContainer">
          <p>YOU SO CLEVER!</p>
            <div class="knomileveltwo"></div>
            <button id="okay" class="button" ng-click="closeModal()">Okay</button>
          </div>
        </ion-content>

      </ion-modal-view>
</script>
```
* These are the functions for the modals that go into the controller probably under the config
```
  $scope.openModal = function() {
    console.log('modal')
    $scope.modal.show();
  };

  $scope.closeModal = function() {
    $scope.modal.hide();
  };

  $scope.$on('$destroy', function() {
    $scope.modal.remove();
  });

  $scope.$on('modal.hidden', function() {
    // things to do on hide of modal
  });

  $scope.$on('modal.removed', function() {
    // things to do on removing of modal
  })
```