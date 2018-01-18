## Setup local environment

### Requirements

* [Homebrew](https://brew.sh/)
* [Selenium](http://www.seleniumhq.org/)

        $ brew install selenium-server-standalone

* A browser (Chrome or Firefox)

### Write a test

RNA is using the Nightwatch implementation of Mocha, so tests will look like:

> **`test/e2e/app.js`**
```js
/* eslint-env mocha */

describe('App', () => {
    it('should render home page', (browser) => {
        browser
            .url(browser.launchUrl)
            .waitForElementVisible('h1', 1000)
            .assert.containsText('h1', 'Hello world!');
    });
});
```

### Run the test

* Start the application server
```
$ rna serve public/ --port 8080
```
* Start the selenium server
```
$ selenium-server -port 4444
```
* GoGoGo
```
$ rna e2e test/e2e/app.js --url http://localhost:8080 --selenium.port 4444 --browser chrome
```
