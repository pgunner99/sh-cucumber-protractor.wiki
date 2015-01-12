# References

## Protractor

http://angular.github.io/protractor/#/locators

## Cucumber

http://www.relishapp.com/cucumber/cucumber-js/docs/command-line-interface
https://www.npmjs.com/package/protractor-cucumber
https://github.com/AndrewKeig/protractor-cucumber

## Selenium
http://www.seleniumhq.org/docs/05_selenium_rc.jsp

### Installing and Starting the Server

To install and start the standalone Selenium Server manually, use the webdriver-manager command line tool, which comes with Protractor.

1. Run the update command: $ webdriver-manager update This will install the server and ChromeDriver.

2. Run the start command: $ webdriver-manager start This will start the server. You will see a lot of output logs, starting with INFO. The last line will be 'Info - Started org.openqa.jetty.jetty.Server'.

3. Leave the server running while you conduct your test sessions.

4. In your config file, set seleniumAddress to the address of the running server. This defaults tohttp://localhost:4444/wd/hub.