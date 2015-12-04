This wiki provides information and helpful tweaks to run your Java tests on the BrowserStack selenium cloud infrastructure.

## Configuring
To run your test on BrowserStack, refer to [BrowserStack documentation](https://browserstack.com/automate/languages)

## Getting the Session ID 
To get the session ID of a session 

` driver.getSessionId() `

## Running behind proxy 
Run your tests from behind your local proxy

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

## Making tests faster
Use our fast selenium patch to speed up your tests

## Running tests in parallel
Run your Java test in parallel to optimise performance

## Testing internal websites
Use our local binary to test your internal websites on BrowserStack
