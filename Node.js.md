This wiki provides information and helpful tweaks to run your Node.js tests on the BrowserStack selenium cloud infrastructure.

## Configuring
To run your test on BrowserStack, refer to [BrowserStack documentation](https://www.browserstack.com/automate/node)

## Getting the Session ID 
To get the session ID of a session 
```
 driver.session_.then(function(sessionData) {
    console.log(sessionData.id_);
});
```

<!---
## Disabling Browser Cookies
You can disable browser cookies using below code
```
TODO
```
--->

## Running behind proxy 
Run your tests from behind your local proxy
```
var driver = new webdriver.Builder().
  usingServer('http://hub.browserstack.com/wd/hub').
  withCapabilities(capabilities).
  usingWebDriverProxy("proxy.org:8080").
  build();
```
## Keep Alive 
To use the keep alive header for connection between client and BrowserStack Selenium Hub.
 
Use this [patch](https://gist.github.com/akhillb/dcfd8ffe1ed6722be2b6) for your tests.

## Rest API 
You can also use the BrowserStack Automate REST API.
Use this [snippet](https://gist.github.com/akhillb/41911f69315d75dd1c1c) to use the REST API.  
 
## Local Testing Binary 
Use this [snippet](https://gist.github.com/ashwingonsalves/222cf35344a93e074433) to use BrowserStack local binary.  

###Further Reading
- [BrowserStack documentation for Automate](https://www.browserstack.com/automate/node) 
- [Selenium WebDriver](http://www.seleniumhq.org/docs/03_webdriver.jsp)

Happy Testing!