Concurrent Selenium TestNG (COSENG) is a Java implementation supporting concurrent (parallel) TestNG and Selenium UI testing. COSENG supports Selenium GRID, local execution on Linux and Win10 and browsers Google Chrome, Mozilla Firefox, Windows Edge and Internet Explorer.

* Run Selenium/TestNG UI tests concurrently supporting TestNG parallel mode `<suite parallel="none|tests|classes|methods">`
* Run with **ONE** web driver that persists and is utilized across _all_ TestNG suite XML. Thus, a complex end to end test can be achieved with each successive suite picking up where the previous ended
* Access the web driver in TestNG/Selenium test classes as _**easily**_ as `WebDriver webDriver = getWebDriver();` and let COSENG manage the web driver life cycle
* Run tests exclusively or in any combination of local execution and Selenium GRID
* TestNG/Selenium test classes extend [CosengRunner](https://github.com/siostechcorp/coseng/blob/master/src/main/java/com/sios/stc/coseng/run/CosengRunner.java)
    - Example [Google.java](https://github.com/siostechcorp/coseng/blob/master/src/main/java/com/sios/stc/coseng/tests/demo/Google.java)
    - CosengRunner provides the appropriate web driver at the appropriate level of parallelization; so all that is needed to use the web driver for the test is `WebDriver webDriver = getWebDriver();`
    - CosengRunner also provides convenience methods to access other commonly used web driver derivatives such as Actions, WebDriverWait, JavascriptExecutor, Angular NgWebDriver
    - CosengRunner additionally wraps Selenium WebElement as an object. The convenience allows for `WebElement searchForm = newWebElement(By.id(ELEMENT_SEARCHFORM)); searchForm.find(); Assert.assertTrue(searchForm.isDisplayed());` along with `WebElements we = getWebElements(); we.findAll()`
    - Other conveniences with [WebDriverUtil](https://github.com/siostechcorp/coseng/blob/master/src/main/java/com/sios/stc/coseng/run/WebDriverUtil.java) via `WebDriverUtil = getWebDriverUtil()` include methods such as `saveScreenshot`, `currentUrlContains`, `currentUrlEquals`, `acceptInvalidSSLCertificate` (for supported browsers), `uploadFile` (both local and grid)
* Leverages TestNG HTML reporting and creates custom reports per test per browser