 Integrate Protractor with BrowserStack
=========

This wiki provides information and helpful tweaks to run your Protractor tests on the BrowserStack selenium cloud infrastructure.

###Configuring
The configuration file lets you change things like which browsers are used and how to connect to BrowserStack.
Change conf.js to the following:

```js
// conf.js
exports.config = {
  seleniumAddress: 'http://hub.browserstack.com/wd/hub',
  specs: ['example_spec.js'],

  capabilities: {
    browserName: 'Safari',
    browser_version: '8.0',
    os: 'OS X',
    os_version: 'Yosemite',
    resolution: '1024x768',

    build: 'Sample Protractor Tests',
    name: 'Sample Live Protractor Tests',

    'browserstack.user': 'your username',
    'browserstack.key': 'your access key'
  }
};
```

The `capabilities` object describes the browser and to be tested against. We have also added the username and password in the `capabilities` object. For a full list of options, see [BrowserStack's Capabilities documentation](http://www.browserstack.com/automate/capabilities).
You can also run tests on more than one browser at once. Change conf.js to:

```js
// conf.js
exports.config = {
  seleniumAddress: 'http://hub.browserstack.com/wd/hub',
  specs: ['example_spec.js'],


  multiCapabilities: [ {
    browserName: 'Safari',
    browser_version: '8.0',
    os: 'OS X',
    os_version: 'Yosemite',
    resolution: '1024x768',

    build: 'Sample Protractor Tests',
    name: 'Sample Live Protractor Tests',

    'browserstack.user': 'your username',
    'browserstack.key': 'your access key'
  },
  {
        browserName: 'Chrome',
        browser_version: '36.0',
        os: 'Windows',
        os_version: '8.1',
        resolution: '1024x768',

        build: 'Sample Protractor Tests',
        name: 'Sample Parallel Protractor tests',

        'browserstack.debug': 'true',
        'browserstack.user': 'your username',
        'browserstack.key': 'your access key'
    }]
};
```

###Further Reading
- [Protractor](https://angular.github.io/protractor/) 
- [Protractor Tutorial](https://angular.github.io/protractor/#/tutorial).
- [BrowserStack documentation for Automate](https://www.browserstack.com/automate)

Happy Testing!