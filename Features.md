* Run Selenium/TestNG UI tests concurrently!
* Run tests exclusively or in any combination of local or via Selenium GRID.
* Concurrent tests are defined via JSON and composed of a set of individual tests.
* Individual tests are composed of one or more TestNG suites; being executed serially.
* The Java Selenium/TestNG tests are extended from Base.
* The Base class handles capture of the correct Selenium WebDriver for each test based on the JSON test configuration.
* Each test is saved as a TestNG report and uniquely identified by the browser, run location, platform, browser and time.
* Screenshots are available and when called are saved in the TestNG report output directory.
* Will accommodate IE*, IE9, IE10, IE11, FIREFOX, CHROME
* Will accommodate WINDOWS, LINUX
* Will execute on either Windows or Linux
* Can be imported as an Eclipse project to execute tests -OR- bundled into an executable JAR for portable test execution.