This wiki provides information to integrate BrowserStack with [Travis](https://travis-ci.org/). 

###Configuring
We will configure variables in [.travis.yml](http://about.travis-ci.org/docs/user/getting-started/#Step-three%3A-Add-.travis.yml-file-to-your-repository). 
BrowserStack recommends you encrypt variables like username and access key. Travis enables the user to encrypt any environment variable key-value pair, by using the command `encrypt`. This functionality allows you to keep the contents of the encrypted variable private. Both public and private environment variables are set in the `env` section, under `global`.

```
\\.travis.yml
env:
  global:
  - BS_AUTOMATE_PROJECT="$TRAVIS_REPO_SLUG"
  - BS_AUTOMATE_BUILD="Travis build No. $TRAVIS_BUILD_NUMBER for $TRAVIS_REPO_SLUG"
  - secure: "PcVAVdrUj1z7fztYklzExbkxCkwEgdKaaSt4eQNNuxdBvj8MwDAp7JvKasqAALBLJgcthj+jt+BU2l3LABPZyZPkl6A6FstoXvmK0fUAPr2k9InuiFX6UgybNKvhIQOyF++9bw0kCTZlkGn3KSw0vLZAx10/+XCb8mu7ghwylrI="
  - secure: "IO5ls6xcCpbgxEJFpKJhh5WT1FxwZOiwdhXs2OMElPCDAoMrQcooClvlSG6MWAY344F9p6jS3JFy0m8AZWw9IuJr5HeS36o5HS1Zf1+A/Awe8BDkyfHZTORZPU6VucFfLmZxgDXSFAmKxTaXUPhPQGXGbXuvT8KdkbqT43eA2HI="
  matrix:
  - SELENIUM_PLATFORM=WINDOWS SELENIUM_BROWSER=IE SELENIUM_VERSION=9
```
We will change the sample Node.js code to read these environment variables.
```
\\test.js
var capabilities = {
    browserName: 'Safari',
    browser_version: '8.0',
    os: 'OS X',
    os_version: 'Yosemite',
    resolution: '1024x768',
    build: process.env.BS_AUTOMATE_BUILD,
    project: process.env.BS_AUTOMATE_PROJECT,
    'browserstack.user': process.env.BROWSERSTACK_USERNAME,
    'browserstack.key': process.env.BROWSERSTACK_KEY
}
```
###Further Reading
- [Travis documentation](https://docs.travis-ci.com/user/customizing-the-build/)
- [BrowserStack documentation for Continous Integration](https://www.browserstack.com/automate/continuous-integration#ci-travis)

Happy Testing!