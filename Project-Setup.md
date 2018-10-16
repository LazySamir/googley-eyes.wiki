JS unit testing: the Jasmine testing library was added to the project for all unit testing of javascript code. We did this primarily because we've all had some familiarity with this. Unlike in previous uses of Jasmine however we have installed a Node-based version of Jasmine. This means that instead of having a specrunner.html file we can run all our tests from the node environment through our console (type 'npm test' to get the test results). By having the node version of Jasmine it allows us to integrate with Travis CI.

Travis CI: a .travis.yml file was added to the root of the project. This specifies the language our project is written in and is the file Travis reads first. Travis will build our project (looking at our dependencies and also our test specs) and determine if the build is successful. Now, every time we push to github our build will be checked by Travis automatically for us.

Code coverage: the Istanbul npm package will provide us code coverage information. In the package.json file Istanbul is instructed to cover every tests we run. It shows the same kind of information we get from SimpleCov in Ruby projects. Note that we see Istanbul's code coverage results in the command line after running the tests, it also creates a coverage folder with more detailed information but i've gitignored this for now.

Linter: eslint! To run eslint just type 'eslint [filepath/filename]'

Selenium feature testing: To enable feature testing, Selenium and webdriverio were installed, by executing the following commands:
 - Selenium: `npm install selenium-standalone --save-dev`
 - webdriverio: `npm install webdriverio --save-dev`

After installation various files were updated:
 - package.json: changes including an entry within 'scripts': "test-feature": "node node_modules/webdriverio/bin/wdio ./spec/features/config/jasmine.conf.js"

A list of devDependancies, including: babel-register, wdio-allure-reporter, wdio-jasmine-framework, wdio-json-reporter, wdio-junit-reporter, wdio-selenium-standalone-service, wdio-spec-reporter & webdriverio.
 - travis.yml: including the node.js version ("10.10.0")
 - jasmine.conf.js: modified the path/s to the 'specs:' & 'reporterOptions:'

Feature tests can be executed by executing the command: `npm run test-feature` 

Don't forget to 'npm install' after pulling the updated branch to your machine - the dependencies above will be needed on our local machines!