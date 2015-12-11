This wiki provides information and helpful tweaks to run your C# tests on the BrowserStack selenium cloud infrastructure.

## Configuring
To run your test on BrowserStack, refer to [BrowserStack documentation](https://browserstack.com/automate/c-sharp)


## Getting the Session ID 
To get the session ID of a session 
```
var sessionIdProperty = typeof(RemoteWebDriver).GetProperty("SessionId", BindingFlags.Instance | BindingFlags.NonPublic);

SessionId sessionId = sessionIdProperty.GetValue(driver, null) as SessionId;

Console.WriteLine(sessionId.ToString()); 
```

<!---
## Disabling Browser Cookies
```
TODO
```

## Running behind proxy 
Run your tests from behind your local proxy
```
TODO
```
--->

## Keep Alive 
To use the keep alive header for connection between client and BrowserStack Selenium Hub. 
Use this [patch](https://gist.github.com/akhillb/41911f69315d75dd1c1c) for your tests.

## Rest API 
You can also use the BrowserStack Automate REST API.
Use this [snippet](https://gist.github.com/akhillb/41911f69315d75dd1c1c) to use the REST API.  
 
## Local Testing Binary 
Use this [snippet](https://gist.github.com/ashwingonsalves/222cf35344a93e074433) to use BrowserStack local binary.  

###Further Reading
- [BrowserStack documentation for Automate](https://browserstack.com/automate/c-sharp) 
- [Selenium WebDriver](http://www.seleniumhq.org/docs/03_webdriver.jsp)

Happy Testing!
