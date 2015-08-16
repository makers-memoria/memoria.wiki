## Run after cloning
1. npm install
2. npm install -g gulp

# Protractor
## Links
* [ionic - protractor](http://learn.ionicframework.com/formulas/Protractor/)
* [cheatsheet](https://spagettikoodi.wordpress.com/2015/01/14/angular-testing-cheat-sheet/)
* [ngCordovaMocks for Testing](http://justinrodenbostel.com/2015/02/04/getting-started-with-ionic-ngcordova/)
* [Protractor Locators](http://angular.github.io/protractor/#/locators)
* [Protractor Docs](http://angular.github.io/protractor/#/api?view=ProtractorBy)

## Initial Setup

* `npm install -g protractor` or just `npm install`
* `webdriver-manager update`
* `mkdir test`
* `touch test/protractor.config.js`
* `mkdir test/e2e`
* `touch test/e2e/testFile.spec.js`

## Config
protractor.config.js

## Running Tests
1. `ionic serve` and `webdriver-manager start` must be running in the background
2.  `protractor test/protractor.config.js` to run a test

# Karma
## Links
[karma set-up](http://mcgivery.com/unit-testing-ionic-app/)

## Setup
* `npm install`
if you want anything globally do these:
* `npm install -g karma-cli`
* `npm install karma`
* `npm install -g gulp`
* `npm install -g phantomjs`
* `npm install -g karma-phantomjs-launcher`
* `npm install -g cordova`

## config
* `cd test`
* `karma init my.conf.js` - just keep pressing enter
* gulpfile.js
* karma init my.conf.js

## Running tests
* `gulp test` - to run the test