This wiki provides information to integrate BrowserStack with [Travis](https://travis-ci.org/). 

###Configuring
There are some variables you need to set in [.travis.yml](http://about.travis-ci.org/docs/user/getting-started/#Step-three%3A-Add-.travis.yml-file-to-your-repository) - grid config, username, access key etc. 
BrowserStack recommends you encrypt variables like username and access key. Travis enables the user to encrypt any environment variable key-value pair, by using the command `encrypt`. This functionality allows you to keep the contents of the encrypted variable private. Both public and private environment variables are set in the `env` section, under `global`.

```
```
###Further Reading
- [Travis documentation](https://docs.travis-ci.com/user/customizing-the-build/)
- [BrowserStack documentation for Continous Integration](https://www.browserstack.com/automate/continuous-integration#ci-travis)

Happy Testing!