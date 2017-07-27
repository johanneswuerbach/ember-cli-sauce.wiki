This is an example set up for testing your app in Safari, MS Edge, IE 11, IE 10, and IE 9. It uses Travis as CI provider.

1. Install ember-cli-sauce:
~~~bash
$ ember install ember-cli-sauce
~~~

2. Set up which browsers to test in testem.js:

~~~js
/* eslint-env node */
module.exports = {
  test_page: 'tests/index.html?hidepassed',
  disable_watching: true,

  // how many tests launchers to run in parallel. The free open source account on Sauce Labs supports
  // five parallel sessions. So I set this to 6 so that the local PhantomJS can run at the same time
  parallel: 6,

  // specify names of browsers to test (must be defined in the list below)
  launch_in_ci: [
    "SL_Safari_Current",
    "SL_MS_Edge",
    "SL_IE_11",
    "SL_IE_10",
    "SL_IE_9",
    "PhantomJS"
  ],

  launch_in_dev: [
    'PhantomJS'
  ],

  // define your launchers here. You can add new ones via the CLI. Instructions can be found
  // by typing 'ember sauce --help'. Below are a few examples
  "launchers": {

    // Latest version of Safari browser
    SL_Safari_Current: {
      "command": "ember sauce:launch -b safari -v latest --visibility public --no-connect --url <url>",
      "protocol": "tap"
    },

    // Latest version of Microsoft Edge
    SL_MS_Edge: {
      "command": "ember sauce:launch -b microsoftedge -v latest --visibility public --no-connect -u '<url>'",
      "protocol": "tap"
    },

    // IE 11
    SL_IE_11: {
      "command": "ember sauce:launch -b 'internet explorer' -v 11 --visibility public --no-connect -u '<url>'",
      "protocol": "tap"
    },

    // IE 10
    SL_IE_10: {
      "command": "ember sauce:launch -b 'internet explorer' -v 10 --visibility public --no-connect -u '<url>'",
      "protocol": "tap"
    },

    // IE 9
    SL_IE_9: {
      "command": "ember sauce:launch -b 'internet explorer' -v 9 --visibility public --no-connect -u '<url>'",
      "protocol": "tap"
    },

    // Latest version of Chrome
    SL_Chrome_Current: {
      "command": "ember sauce:launch -- -p 'Windows 10' -b chrome -v latest --no-connect -u '<url>'",
      "protocol": "tap"
    },

    // Latest version of Firefox
    SL_Firefox_Current: {
      "command": "ember sauce:launch -- -p 'Windows 10' -b firefox -v latest --no-connect -u '<url>'",
      "protocol": "tap"
    },
  },
};

~~~

3. Follow the instructions for setting up Sauce Labs with Travis: https://docs.travis-ci.com/user/sauce-connect/. Your .travis.yml should end up looking something like this:

~~~yaml
language: node_js
node_js:
  - "6"

sudo: false

cache:
  directories:
    - $HOME/.npm

before_install:
  - npm config set spin false
  - npm install -g phantomjs-prebuilt
  - phantomjs --version

install:
  - npm install

script:
  - ember test --test-port 7000 # must use port 7000, otherwise tests on IE and Safari will fail

# The following lines will tell Travis to establish a connection to Sauce Labs, so that your
# browser tests can run.
addons:
  sauce_connect:
    username: "<your-username>"
  jwt:
    secure: "The secure string output by `travis encrypt SAUCE_ACCESS_KEY=Your Sauce Labs access key`"
~~~

Note that the last line requires you to run `travis encrypt SAUCE_ACCESS_KEY=your-key` in the command line. You need to have Travis CLI installed to run this command. You can find installation instructions for the Travis CLI here: https://github.com/travis-ci/travis.rb#installation