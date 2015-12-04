This wiki provides information and helpful tweaks to run your Ruby tests on the BrowserStack selenium cloud infrastructure.

## Configuring
To run your test on BrowserStack, refer to [BrowserStack documentation](https://browserstack.com/automate/ruby)


## Getting the Session ID 
To get the session ID of a session 
```
@driver.session_id
```

<!---
## Disabling Browser Cookies
```
TODO
```
--->

## Running behind proxy 
Run your tests from behind your local proxy
```
@driver.proxy = Selenium::Proxy.new(:http => "proxy.org:8080")
```

###Further Reading
- [BrowserStack documentation for Automate](https://browserstack.com/automate/ruby) 
- [Selenium WebDriver](http://www.seleniumhq.org/docs/03_webdriver.jsp)

Happy Testing!
## Get Session ID 
