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
Run your tests from behind your local proxy. 
Use the [patch](https://gist.github.com/sankha93/c343ec86f66dc6586c58) for your tests.  


## Keep Alive 
To use the keep alive header for connection between client and BrowserStack Selenium Hub. 
 
Use the [patch](https://gist.github.com/akhillb/41911f69315d75dd1c1c) for your tests.

## Rest API 
You can also use the BrowserStack Automate REST API.

Use the [snippet](https://gist.github.com/akhillb/41911f69315d75dd1c1c) to use the REST API.  
 
###Further Reading
- [BrowserStack documentation for Automate](https://browserstack.com/automate/python) 
- [Selenium WebDriver](http://www.seleniumhq.org/docs/03_webdriver.jsp)

Happy Testing!
