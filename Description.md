* coseng - root of project
* coseng/json - example JSON COSENG test configurations
* coseng/src/main/java/resources/suite - contains the TestNG Suite XML definitions (Whether executed from the JAR or the IDE all TestNG Suite files reside here)
* coseng/src/main/java/com/sios/stc/coseng/test - is the collection of Java Selenium/TestNG tests that you'll create. (See existing files for examples)

The following items, in general, should not need to be modified:
* coseng/pom.xml - contains the project information and dependencies
* coseng/src/main/java/com/sios/stc/coseng/run/Test.java class contains the main()
* coseng/src/main/java/com/sios/stc/coseng/run/Concurrent.java fires the TestNG tests in parallel
* coseng/src/main/java/com/sios/stc/coseng/util - contains elements to read the configuration files, select the Selenium WebDrivers, start local chromedriver or iedriver
