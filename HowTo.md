* Clone project [git clone https://github.com/siostechcorp/coseng.git]
* Import into IDE of choice
* Configure the run environment to use com.sios.stc.coseng.run.Test for main()
* Configure the run arguments to accept a JSON test configuration. eg. json/linux.json
* Create a new test in com.sios.stc.cosent.test.YourTest.java (See User.java or others for examples)
* YourTest.java must extend Base
* Add to YourTest to existing TestNG suite (or create a new suite and edit your JSON test configuration to include the new suite)
* Run the tests!

* Suite files are referenced in coseng/src/main/resources/suite (See Bing.xml, Google.xml, Smoke.xml or TestNG Suite documentation for examples)
* Depending on your needs Selenium GRID Server must be configured for GRID testing. One or more of either Chrome and Firefox on Linux; Internet Explorer, Firefox and Chrome on Windows
* Assumes Java1.7+ (OpenJDK-7 on Linux) installed
* Assure Selenium Chrome driver is installed; Firefox has a self-contained WebDriver (If on Windows assure IE driver is also installed)
