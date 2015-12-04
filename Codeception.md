This wiki provides information and helpful tweaks to run your Codeception tests on the BrowserStack selenium cloud infrastructure.

### Configuring
Changing the configuration in acceptance.suite.yml will run multiple tests on BrowserStack. 

```
\\ acceptance.suite.yml
class_name: AcceptanceTester
modules:
    enabled:
        - WebDriver
        - \Helper\Acceptance
    config:
        WebDriver:
            url: '<your username>:<your access key>@hub.browserstack.com/wd/hub'
            browser: 'firefox'

env:
    phantom:
         modules:
            config:
                WebDriver:
                    browser: 'phantomjs'

    chrome:
         modules:
            config:
                WebDriver:
                    browser: 'chrome'

    firefox:
        # nothing changed
```
###Further Reading
- [Codeception](http://codeception.com/)
- [Codeception Documentation](http://codeception.com/docs/01-Introduction#.VmFhceN97qM)
- [BrowserStack documentation for Automate](https://www.browserstack.com/automate/languages) 

Happy Testing!