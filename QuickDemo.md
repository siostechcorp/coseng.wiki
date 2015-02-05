* Assumes Firefox and Chrome browsers (either Linux or Windows)
* Assumes Java1.7+ installed
* Assure Selenium Chrome driver is installed; Firefox has a self-contained WebDriver (If on Windows assure IE driver is also installed)
* Clone project [git clone https://github.com/siostechcorp/coseng.git]
* cd coseng
* LINUX: cp json/linux-simple.json /tmp/. (Edit all localParam to reflect your setup)
* WINDOWS: cp json/windows-simple.json C:\Windows\Temp\. (Edit all localParam to reflect your setup)
* mvn package
* cd coseng/target
* LINUX: java -jar com.sios.stc.coseng-1.0-jar-with-dependencies.jar /tmp/linux-simple.json
* WINDOWS: java -jar com.sios.stc.coseng-1.0-jar-with-dependencies.jar C:\Windows\Temp\windows-simple.json