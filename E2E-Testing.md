> If you already have a [SauceLabs](https://saucelabs.com), maybe you would take a look to [Testing with SauceLabs](./Testing-with-SauceLabs) section.

## Setup local environment

### Requirements

#### With Homebrew
* [Homebrew](https://brew.sh/)
* [Selenium](http://www.seleniumhq.org/)
    ```
        $ brew install selenium-server-standalone
    ```
* A browser (Chrome or Firefox)
* A Selenium Web Driver for the browser (example for Chrome Selenium Web Driver):
    ```
        $ brew install chromedriver
    ```

#### With docker
* [Docker](https://www.docker.com/community-edition#download)
* [Selenium Images](https://github.com/SeleniumHQ/docker-selenium/)

### Write a test

RNA is using the Nightwatch implementation of Mocha, so tests will look like:

> **`test/e2e/app.js`**
```js
/* eslint-env mocha */

describe('App', () => {
    it('should render home page', (client) => {
        client
            .url(browser.launchUrl)
            .expect.element('h1').text.to.equal('Hello world!');
    });
});
```

### Run the test

* Start the application server
```
$ rna start
```
* Start the selenium server  
  * installed selenium server
   ```
   $ selenium-server -port 4444
   ```
  * docker version for mac os run chrome image: selenium/standalone-chrome (selenium/standalone-firefox also available)
   ```
   $ docker run -p 4444:4444 --add-host host-webserver:192.168.65.2 selenium/standalone-chrome
   ```
       then refer to host-webserver:port as to your app's local webserver in your tests
   * or for docker under other OSs 
   ```
   $ docker run --network=host selenium/standalone-chrome
   ```
       then refer to localhost:port as to your app's local webserver in your tests
* GoGoGo
```
rna e2e test/e2e/app.js --url http://localhost:3000 --selenium.port 4444 --browser chrome
```
