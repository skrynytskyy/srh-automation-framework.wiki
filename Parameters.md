### Parameter Keyword

You can get parameter with **Parameter** keyword:
 
```java
  Parameter.get("paramName");
```
 
You can specify parameter as TestNG parameter or as environment variable. Environment variable has higher priority. If there is TestNG parameter and environment variable with the same name - value from environment variable will be used. 
 
  
 TestNG Parameters can be specified as Annotation, in IDE running profile, in suite xml file etc. Read [TestNG Doccumentation](http://testng.org/doc/index.html) for more information
 
 E.g. in suite file:
 
```xml
  <parameter name="searchTerm" value="parameterValue"/>
```
 
 
 
 To specify environment variable you should add **"srhauto."** prefix. For example:
 
```
  mvn test -Dsrhauto.searchTerm
```
 
 then you can get it by:
 
```java
  Parameter.get("searchTerm");
```


### Framework reserved parameters 
 
There are few reserved parameters which is used to configure Framework behavior. You can use them as is in your suite xml file
 
```xml
   <parameter name="browser" value="chrome"/>
```
 
or in the command line:

```
   mvn test -Dsrhauto.browser="chrome"
```
 
 
 
|Parameter      |Possible Values        |Purpose        |
|---------------|-----------------------|---------------|
|browser        |chrome, internet explorer, ie, firefox, htmlunit, phantomjs, opera, marionette|Specifies in which browsers your tests should run on. The values is the same as Selenide's *Configuration.browser* parameter. Pay attention to Internet Explorer. In newer versions of Selenide it's should be ie.|
|browserVersion |eg. "52.1"|Specifies version of browsers your tests should run on. The values is the same as Selenide's *Configuration.browserVersion* parameter. Please note that this value basically for Selenium Grid | 
|remote         |eg. http://localhost:4444/wd/hub |Specifies path to Selenium Grid Hub. The values is the same as Selenide's *Configuration.remote* parameter. If this paramter is specified - tests will run on Selenium Grid. If not specified - tests will run on your local machine (browser and and their webdrivers should be configured) |
|globalVariables|eg. *webdriver.chrome.driver=c:/work/webdrivers/chromedriver.exe; webdriver.gecko.driver=c:/work/webdrivers/geckodriver-0.11.1.exe*|Helpful parameter to specify global variables. This is basically for using in suite xml file, because you already have a way to specify environment variable through the command line (e.g. -Dwebdriver.chrome.driver="c:/work/webdrivers/chromedriver.exe;"). (Also you can specify environment variable with java: *System.setProperty("webdriver.chrome.driver", "c:/work/webdrivers/chromedriver.exe");*)| 
|reportLogLevel |all, debug, info, warn, error, off|Specifies messages level for Extent Report|
|fileLogLevel   |all, debug, info, warn, error, off|Specifies messages level for log files\console output|
|trace          |true, false|Disables\enables tracing functionality of Selenide actions, verifications|
|variableNames  |true, false|Disables\enables showing variable names in tracing messages instead of selectors|
|traceSelectors |true, false|if variableNames = true - shows also selectors|
|screenshotOnFail |true, false|Whether to make screenshots on test failures and errors. True by default|
|screenshotOnPass |true, false|Whether to make screenshots on successful and started but skipped tests. False by default|
|nestedMethodTests|true, false|Different modes of displaying class test-methods in extent report. If 'true' - test-methods are showed as class children. If 'false' - all tests are displayed at left. Not nested tests... (True by default)|
|logDirectory     |String     |Defines folder where all generated logs, screenshots, reports will be saved. Default value = "target/logs"|

### Framework components' parameters
 
Also please take into account that Framework components have their own parameters and many of them also could be specified as environment variables. For example Selenide:
  
```
   mvn test -Dbrowser-size=1024x768
```
  
If you want to specify any framework component's parameter in suite xml file you can use **globalVariables**  parameter. E.g.:
 
```xml
     <parameter name="globalVariables"  value=
             "webdriver.chrome.driver=c:/work/webdrivers/chromedriver.exe;
             selenide.browser-size=1024x768"
     />
```
 
For more information on component's parameters read their documentation.

### Listeners as parameters

Some framework component libraries have listeners to control their behavior. For example Selenide has some listeners which is used as "parameters". 

E.g. folowing parameter will specify whether new Webdriver instance (new browser) should be created for each test (browser will be closed after each test) or for class (all class test methods will run in the same browser):
 
```xml
    <listeners>
        <listener class-name="com.codeborne.selenide.testng.BrowserPerClass" />
        <!--<listener class-name="com.codeborne.selenide.testng.BrowserPerTest" />-->
    </listeners>
```

or, another example - listener is specified in TestNG annotation. This is also Selenide parameter which tells Selenide to use soft assertions:

```java
@Listeners(SoftAsserts.class)
public class Test4 {
 ...
}
```




