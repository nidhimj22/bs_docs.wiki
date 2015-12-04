This wiki provides information and helpful tweaks to run your Galen tests on the BrowserStack selenium cloud infrastructure.

### Configuring
We only need to change the Selenium grid in Galen to run Galen tests on BrowserStack. We will change the settings in the .test file. 
```
\\ sample.test
@@ set 
    user            <your username>
    key             <your access key>
    gridLogin       ${user}:${key}
    gridUrl         http://${gridLogin}@hub.browserstack.com/wd/hub
    website         http://testapp.galenframework.com

@@ table browsers
    | browserName   | gridArgs                                                               |
    | Safari on Mac | --browser "safari" --version 6   --dc.platform "OS X 10.8"             |
    | Opera         | --browser "opera" --version 12   --dc.platform "Linux"                 |
    | Firefox       | --browser "firefox" --version 34 --dc.platform "Linux"                 |
    | Chrome        | --browser "chrome" --version 39 --dc.platform "Linux"                  |
    | IE 11         | --browser "internet explorer" --version 11 --dc.platform "Windows 8.1" |

@@ parameterized using browsers
Home page on ${browserName} browser
    selenium grid ${gridUrl} --page ${website} ${gridArgs}
        check homepage.spec
```

###Further Reading
- [Galen](http://galenframework.com/)
- [Galen Tutorial](http://galenframework.com/docs/tutorial-first-project/)
- [Sample Code for Galen-BrowserStack integration](https://github.com/NishantPanchal92/Galen-BrowserStack)
- [BrowserStack documentation for Automate](https://www.browserstack.com/automate/languages) 

Happy Testing!