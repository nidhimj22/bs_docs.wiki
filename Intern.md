 Integrate Intern with BrowserStack
=========

This wiki provides information and helpful tweaks to run your Intern tests on the BrowserStack selenium cloud infrastructure.

### Configuring
The test runner is responsible for setting up and executing tests against all the environments specified in our configuration, as well as acting as the server for driving functional tests. Using the runner works basically the same as running `intern-client`, except that since we are using BrowserStack we also need to provide our BrowserStack credentials:

```bash
BROWSERSTACK_USERNAME=<your username> BROWSERSTACK_ACCESS_KEY=<your access key> ./node_modules/.bin/intern-runner config=tests/intern
```

You can also specify your username and access key on the `tunnelOptions` object in your Intern configuration, using the `username` and `accessKey` keys, if you don’t want to put them on the command line:

```js
	// ...
	tunnelOptions: {
		username: '<your username>',
		accessKey: '<your access key>'
	},
	// ...
```

However, keep in mind that putting this information in the configuration exposes your username and access key to others.

#### Note
If you are in the process of writing tests and don’t want to create an entirely new configuration file, but just want to override a specific configuration option, you can specify it on the command-line. For example, to use the `Console` and `LcovHtml` reporters without putting them in the configuration, simply run Intern like this:

```bash
BROWSERSTACK_USERNAME=<your username> BROWSERSTACK_ACCESS_KEY=<your access key> ./node_modules/.bin/intern-runner config=tests/intern reporters=Console reporters=LcovHtml
```

###Further Reading
- [Intern](https://theintern.github.io/)
- [Intern Tutorial](https://github.com/theintern/intern-tutorial/tree/completed-tutorial).
- [BrowserStack documentation](https://www.browserstack.com/automate/languages) for all popular languages.

Happy Testing!