This wiki provides information and helpful tweaks to run your Java tests on the BrowserStack selenium cloud infrastructure.

## Configuring
To run your test on BrowserStack, refer to [BrowserStack documentation](https://browserstack.com/automate/java)


## Getting the Session ID 
To get the session ID of a session 
```
driver.getSessionId()
```


## Disabling Browser Cookies
You can disable browser cookies using below code


#### Chrome
```
WebDriver driver;

ChromeOptions options = new ChromeOptions();  
Map<String, Object> prefs = new HashMap<String, Object>();   
prefs.put("profile.default_content_settings.cookies", 2);  
options.setExperimentalOption("prefs", prefs);

driver = new ChromeDriver(options);
```
#### Firefox
```
FirefoxProfile profile = new ProfilesIni().getProfile("default");
profile.setPreference("network.cookie.cookieBehavior", 2);

driver = new FirefoxDriver(profile);
```
<!---
#### IE
Editing the registry does the trick
```
String command = "REG ADD \"HKCU\\Software\\Microsoft\\Windows\\CurrentVersion\\Internet Settings\\Zones\\      \" /v 1A10 /t REG_DWORD /d 0X3 /f";
Runtime.getRuntime().exec(command);
```
--->

<!---
## Running behind proxy 
Run your tests from behind your local proxy
```
TODO
```
-->
## ChromeOptions 

You can add ChromeOptions capabilities while using the Chrome. 

Example to always accept notifications in Chrome

```
 desiredCapabilities caps = new DesiredCapabilities();
 caps.setCapability("browser", "Chrome");
 caps.setCapability("browser_version", "46");  
 ChromeOptions options = new ChromeOptions();
 Map<String, Object> prefs = new HashMap<String, Object>();
 Map<String, Object> profile = new HashMap<String, Object>();
 Map<String, Object> contentSettings = new HashMap<String, Object>();
 contentSettings.put("notifications", 1);
 profile.put("managed_default_content_settings", contentSettings);
 prefs.put("profile", profile);
 options.setExperimentalOption("prefs", prefs);
 caps.setCapability(ChromeOptions.CAPABILITY, options);
 WebDriver driver = new RemoteWebDriver(new URL(URL), caps);   
```

## Rest API 
You can also use the BrowserStack Automate REST API.
Use this [snippet](https://gist.github.com/akhillb/41911f69315d75dd1c1c) to use the REST API.  

## Local Testing Binary 
Use this [snippet](https://gist.github.com/ashwingonsalves/222cf35344a93e074433) to use BrowserStack local binary.  

###Further Reading
- [BrowserStack documentation for Automate](https://browserstack.com/automate/java) 
- [Selenium WebDriver](http://www.seleniumhq.org/docs/03_webdriver.jsp)

Happy Testing!