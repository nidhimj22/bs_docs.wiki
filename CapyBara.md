 Integrate CapyBara with BrowserStack
=========

Sample for running CapyBara tests on BrowserStack infrastructure.

###Prerequisites
- We are assuming that the reader of this wiki already has some experience with CapyBara and a [BrowserStack Automate account](https://www.browserstack.com/users/sign_up).
- We are using the [simple CapyBara Test](https://github.com/browserstack/automate-ruby-samples/tree/master/capybara) for this wiki.

###Get the Sample Example
You can download the sample example from the [BrowserStack Sample repository](https://github.com/browserstack/automate-ruby-samples/tree/master/capybara).

###Install the dependencies
```bash
bundle install
```

###Running CapyBara tests on BrowserStack
At this point, you have all tests ready and CapyBara installed. The only thing that’s left is configuring to run the tests on BrowserStack. 
We will change env.rb in features/support 

```
//features/support/env.rb
require 'selenium/webdriver'
require 'capybara/cucumber'

url = "http://#{ENV['BS_USERNAME']}:#{ENV['BS_AUTHKEY']}@hub.browserstack.com/wd/hub"

Capybara.register_driver :browserstack do |app|
  	capabilities = Selenium::WebDriver::Remote::Capabilities.new
	
	if ENV['BS_AUTOMATE_OS']
		capabilities['os'] = ENV['BS_AUTOMATE_OS']
		capabilities['os_version'] = ENV['BS_AUTOMATE_OS_VERSION']
	else
		capabilities['platform'] = ENV['SELENIUM_PLATFORM'] || 'ANY'
	end

	capabilities['browser'] = ENV['SELENIUM_BROWSER'] || 'chrome'
	capabilities['browser_version'] = ENV['SELENIUM_VERSION'] if ENV['SELENIUM_VERSION']


  	capabilities['browserstack.debug'] = 'true'
  	capabilities['project'] = ENV['BS_AUTOMATE_PROJECT'] if ENV['BS_AUTOMATE_PROJECT']
  	capabilities['build'] = ENV['BS_AUTOMATE_BUILD'] if ENV['BS_AUTOMATE_BUILD']      

    Capybara::Selenium::Driver.new(app,
                                 :browser => :remote, :url => url,
                                 :desired_capabilities => capabilities)      
end


Capybara.default_driver = :browserstack
Capybara.app_host = "http://www.google.com"
Capybara.run_server = false
```

With everything ready for testing, run your tests.
```bash
cucumber BS_USERNAME=<username> BS_AUTHKEY=<access-key> SELENIUM_PLATFORM=<platform> SELENIUM_BROWSER=<browser-name>
```
or
```bash
cucumber BS_USERNAME=<username> BS_AUTHKEY=<access-key> BS_AUTOMATE_OS=<os> BS_AUTOMATE_OS_VERSION=<os-version> SELENIUM_BROWSER=<browser-name>
```

Examples:
```bash
cucumber BS_USERNAME=<username> BS_AUTHKEY=<access-key> SELENIUM_PLATFORM=WINDOWS SELENIUM_BROWSER=chrome
```
or
```bash
cucumber BS_USERNAME=<username> BS_AUTHKEY=<access-key> BS_AUTOMATE_OS="OS X" BS_AUTOMATE_OS_VERSION="Mountain Lion" SELENIUM_BROWSER="chrome"
```


###Further Reading
- You can read further about [CapyBara](http://jnicklas.github.io/capybara/) in this [sample](https://github.com/browserstack/automate-ruby-samples/tree/master/capybara).
- Read [BrowserStack documentation](https://www.browserstack.com/automate) for popular languages to make testing with BrowserStack simpler.

Happy Testing!