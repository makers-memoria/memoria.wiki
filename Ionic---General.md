# Links
* [Routing and Angular-ui router](https://github.com/angular-ui/ui-router/wiki/URL-Routing#stateparams-service)
* [Screen Image Sizing](https://css-tricks.com/snippets/css/media-queries-for-standard-devices/)

# Routing

   To get params from url:
    Require `$stateParams` in controller:
```javascript
.controller('questionAnswerCtrl', function($scope, $stateParams, QuestionFactory) {
#etc.
)}
```

   Then
```javascript
$stateParams.paramName
```

   Name of param as found in `app.js` (without the `:`):
```javascript
.state('tab.question-answer', {
    url: '/questions/:paramName',
    views: {
      'tab-questions': {
        templateUrl: 'templates/question-answer.html',
        controller: 'questionAnswerCtrl'
      
      }
    }
  })
})
```