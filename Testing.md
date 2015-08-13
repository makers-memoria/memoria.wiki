# Protractor
## Links
[ionic - protractor](http://learn.ionicframework.com/formulas/Protractor/)

## Setup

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