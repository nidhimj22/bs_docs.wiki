 Integrate Protractor with BrowserStack
=========

Sample for running Protractor tests on BrowserStack infrastructure.

###Prerequisites
- We are assuming that the reader of this wiki already has some experience with Protractor and a [BrowserStack Automate account](https://www.browserstack.com/users/sign_up).
- We are using the [simple Protractor Example](https://github.com/angular/protractor/tree/master/example) for this wiki. 

###Get the Sample Example
You can download the sample example from the [Protractor Github repository](https://github.com/angular/protractor/tree/master/example).

###Install the dependencies
```bash
npm install protractor
```

###Running Protractor tests on BrowserStack
At this point, you have all tests ready and Protractor installed. The only thing that’s left is configuring to run the tests on BrowserStack. We’ll use the test runner to do this efficiently. 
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

With everything ready for testing, run your tests.
```bash
protractor conf.js
```

###Further Reading
- You can read further about [Protractor](https://angular.github.io/protractor/) in this [tutorial](https://angular.github.io/protractor/#/tutorial).
- Read [BrowserStack documentation](https://www.browserstack.com/automate) for popular languages to make testing with BrowserStack simpler.

Happy Testing!