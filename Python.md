This wiki provides information and helpful tweaks to run your Python tests on the BrowserStack selenium cloud infrastructure.

## Configuring
To run your test on BrowserStack, refer to [BrowserStack documentation](https://browserstack.com/automate/python)


## Getting the Session ID 
To get the session ID of a session 
```
driver.session_id
```

<!---
## Disabling Browser Cookies
```
TODO
```
--->

## Running behind proxy 
Run your tests from behind your local proxy. Just set the appropriate proxy environment variable (HTTP_PROXY if it is a HTTP proxy, HTTPS_PROXY if it is a HTTPS proxy, etc.) before running the tests.  


## Keep Alive 
To use the keep alive header for connection between client and BrowserStack Selenium Hub.
 
Use this [patch](https://gist.github.com/akhillb/41911f69315d75dd1c1c) for your tests.

## Rest API 
You can also use the BrowserStack Automate REST API.
Use this [snippet](https://gist.github.com/akhillb/41911f69315d75dd1c1c) to use the REST API.  

## Local Testing Binary 
Use this [snippet](https://gist.github.com/ashwingonsalves/222cf35344a93e074433) to use BrowserStack local binary.  

###Further Reading
- [BrowserStack documentation for Automate](https://browserstack.com/automate/python) 
- [Selenium WebDriver](http://www.seleniumhq.org/docs/03_webdriver.jsp)

Happy Testing!
