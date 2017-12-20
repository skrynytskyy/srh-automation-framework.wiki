### Log Keyword
For writing messages to Reports and to log files\console you can use **Log** keyword

```java
Log.info("Some log message");
```

### Levels
All methods for writing messages have their levels. Depending on which level is set it will be printed out or will not.

Possible levels (descending): ALL, DEBUG, INFO, WARN, ERROR, OFF

For example, if your global level is set to INFO then all messages with levels ALL and DEBUG - will be skipped and messages with INFO, WARN, ERROR and OFF will be printed.

There are two [Framework Parameters](Parameters): **reportLogLevel** and **fileLogLevel** to set global levels separately for Extent Report and log files\console.
Possible values: all, debug, info, warn, error, off

e.g. you can set them in suite xml file:

```xml
<parameter name="reportLogLevel"  value="debug"/>
<parameter name="fileLogLevel"  value="info"/>
```

Some methods have the second parameter to set level:

```java
Log.log("", Level.ERROR);
```

Also there are methods to set and get levels:

```java
Log.getReportsLogLevel();
Log.getFileLogLevel();

Log.setLogFilesLogLevel(Level.DEBUG);
Log.setReportsLogLevel(Level.ERROR);
```


### Methods

Here are some basic methods for Writing to Reports, logs and console.



```java
//Ordinary info message. Level = INFO
Log.info("Info message");
Log.log("Info message");

Ordinary info message but you can specify log level under which it will be displayed 
Log.log("", Level.ERROR);

//Warn message: will be displayed with the warning sign in Extent report, also test will be marked with Warning label. In Logs, it will be marked as WARNING. Level = WARN
Log.warn("Warn message");   
Log.pass("Pass Message");

//Debug Message: will be highlighted in Extent report and labeled with DEBUG label. In Logs, it will be marked as DEBUG. Level = DEBUG
Log.debug("Debug message");

//Trace Message: will be highlighted in Extent report and labeled with TRACE label. In Logs, it will be marked as DEBUG word. Level = ALL
Log.trace("Trace message")

//Error message: will be displayed with error sign in Extent report, also test will be marked with Error label. It does not influence a TestNG result. In Logs, it will be marked as ERROR. Level = ERROR
Log.error("Error message");

//Fail message: will be displayed with the fail sign in Extent report, also test will be As failed. It does not influence a TestNG result. In Logs, it will be marked as ERROR. Level = ERROR
Log.fail("Fail message");

//Inserts Code into Extent Report and logs. Level = INFO
Log.insertCode("<p>Paragraph</p>");
Log.insertCode("<p>Paragraph</p>", Level.WARN);
Log.insertCode("<p>Paragraph</p>", "Paragraph Element inner html:", Level.DEBUG);

//Inserts hyperlink into Extent Report and logs. Level = INFO
Log.insertLink("Link to Google home page","https://www.google.com");

//Inserts picture into Extent Report and logs(link only) by it's link address. Level = INFO
Log.insertPicture("Test picture ", "http://test.com/test_picture.jpg");
```

### Making screenshots

```java
//Making screenshot of whole page
Log.makeScreenshot();
Log.makeScreenshot("Screenshot with message");

//making screenshot of specific element
Log.makeScreenshotOfElement( $(".image>img") );
Log.makeScreenshotOfElement( $(".image>img"), "Screenshot of element with message");
```

If screenshot was taken successfully - the picture will be attached to report and link to file will be present in log\console.

### Log files and Reports location

#### Logs

All log files are stored in **target/logs** folder.

The main log file is located under **target** folder and is called **main.log**.
*Please note that in case of parallel execution log messages from different threads will be present in this log sorted by the time they appeared. In other words - there will be a mess. That's why separate log file is created for each test execution. They could be found in **target/separate** folder* 

#### Reports
Reports are stored in **target/extentreports** folder. Main Report is called **ExtentReport.html**. 

There are also additional reports for all *before* and *after* tests. They are called **before.html** and **after.html**. If there were no such tests these files will be absent.

#### Links to logs and other reports

In the last section Of main Extent Report there are links to all log files and other reports.

In every test there's also link to its separate log file.

#### Groups\Categories

You can assign your tests to TestNG groups. 
 
To assign test to the group - use TestNG Annotation:

```java
    @Test(groups = {"Regression", "Smoke"})
    public void test2(){
        assertThat(false).isTrue();
    }
```

Then in report, you can filter tests out by these groups (categories) or see results separately by group (category)

### Showing variable names instead of\along with selectors in reports and logs

There's a way to do that but currently, this functionality limited by showing only static variables names. And it works only if class, which contains this variable is derived from SRHPageObject (not necessarily directly). And only if it's called from this class. But it's better than nothing ;).

Also 'variableNames; parameter should be set to true (false by default)

```xml
 <parameter name="variableNames"  value="true"/>
```


```java

public class ESuitePage extends SRHageObject {

    public static String $loadingImage = "img[src*='ajaxloadingbar.gif']";
    
    public void clickOnImage(){
        $($loadingImage).click();
    }
    
}
```

It will be displayed in logs and reports like this: 

```
TRACE: PASS: click() -> "ESuitePage.$loadingImage"
```

If the variable name for selector can't be found selectors will be shown instead.

If you want to show selectors along with variable name there's parameter for this (false by degault):
 
```xml
 <parameter name="traceSelectors"  value="true"/>
```

It will be displayed in logs and reports like this: 

```
TRACE: PASS: click() -> "ESuitePage.$loadingImage (img[src*='ajaxloadingbar.gif'])"
```

in all other cases selectors are displayed:

```
TRACE: PASS:click() -> "By.css: img[src*='ajaxloadingbar.gif']"
```