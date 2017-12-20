#### How to make screenshot

```java
//Making screenshot of whole page
Log.makeScreenshot();
Log.makeScreenshot("Screenshot with message");

//making screenshot of specific element
Log.makeScreenshotOfElement( $(".image>img") );
Log.makeScreenshotOfElement( $(".image>img"), "Screenshot of element with message");
```

#### How to run tests in parallel?

In your suite xml files specify **parallel** and **thread-count** parameters
 
```xml
<suite name="Suite1" verbose="1" parallel="methods" thread-count="10" >
...
</suite>
```

For more information read TestNG documentation

#### How to run tests in parallel in different browsers?

It's hard to do so in Selenide because it's Configuration properties are static so they spread among all tests.
 
But there's a method Navigate.open(String URL) which has workaround for this. But it is syncronized. This means that if you are running few tests at the same time - only one Navigate.open() method could be executed at the same time. If there are other open() methods should be executed - they will after current is finished. In other words - it's a little bit slower

```java
Navigate.open("http://google.com");
```

Most preferable way - to use native Selenide.open() method but to create different profiles for each browser or run tests few times - separately for each browser

```java
Selenide.open("http://google.com");
```

#### How to use selectors with parameters?

You can use native java methods:
 
```java
public class SomeFrame {
    public static String chartContainerById2 = "[id='highcharts-%s']"; // %s - it's parameter
    
    public SomeFrame waitForSpecificContainer2(int id){
        $(String.format(chartContainerById2, id)).waitUntil(visible, 10000);
        return this;
    }
}
```

or you can use workaround method for this:

```java
public class SomeFrame {
    public static String chartContainerById2 = "[id='highcharts-%s'] div.%s"; // %s - it's parameter
    
    public SomeFrame waitForSpecificContainer2(int id){
        SelenideSRH.$(chartContainerById2, id, "classname").waitUntil(visible, 10000);       //there's also such version for SelenideSRH.$$
        return this;
    }
}
```

But in this case it will return native $ and $$ methods. So if you want to use nested $ and $$ methods you will need to substitute parameters in some different way. For this there's __() method. E.g:

```java

import com.krynytskyyserhiy.automation.framework.keywords.SelenideSRH;

    $(chartContainerById2, id, "classname").$(__(".//div[@id='id-%s']", "someIdString")).waitUntil(visible, 10000);       //there's also such version for SelenideSRH.$$
        return this;
    }
}
```


#### Is there a method which recognize which type of selector is: xpath, css, id, name etc..

Yep. SelenideSRH.$ and SelenideSRH.$$ .
Or you can use __() (it does all recognition and parameters substitutions) method in standard Selenide.$ and Selenide.$$ methods

Rules: 

|Parameter      |Possible Values        |
|---------------|-----------------------|
|Starts with 'xpath=' | ByXpath         |
| Starts with 'xpath=' |ByXpath |
|Starts with '//' |ByXpath|
|Starts with './'|ByXpath|
|Starts with 'css='|ByCss|
|Starts with 'id='|ById|
|Starts with 'name='|ByName|
|Starts with 'linkText='|ByLinkText|
|Starts with 'className='|ByClassName|
|default|ByCss|

Examples:

```java

  import com.krynytskyyserhiy.automation.framework.keywords.SelenideSRH;

  $(".class1").click();
  $(".//div[@id='id1']").click();
  $("xpath=.//div[@name]").click();
  $("id=id1").click();
  $("linkText=Log Out").click();  
```



#### How to skip test?
```java
com.krynytskyyserhiy.automation.framework.keywords.Test.skipTest();
```


#### How to use soft assertions?

**In Selenide** - add listener com.codeborne.selenide.testng.SoftAsserts. In suite xml file:

```xml
<listeners>
    <listener class-name="com.codeborne.selenide.testng.SoftAsserts" />
</listeners>
```

As annotation:

```java
import org.testng.annotations.Listeners;
import com.codeborne.selenide.testng.SoftAsserts;

@Listeners( SoftAsserts.class)
public class Test4 {
...
}
```


**in AssertJ**:

```java
SoftAssertions softly = new SoftAssertions();

softly.assertThat("aaa").contains("a");
softly.assertThat("aaa").isNotEmpty();
softly.assertThat(false).isTrue();
softly.assertThat("aaa").contains("e");
softly.assertThat("aaa").contains("a");
softly.assertAll();
```


#### How to execute remote commands via SSH?

```java
new SSH()
        .connect("hostname","username","password")
        .execute("ls")
        .printLastResultOutput()
        .execute("cd glassfish3 && pwd")    //two commands together combined with &&
        .printLastResultOutput()
        .showOutputInConsole(false)         //disable output, just execute commands
        .execute("pwd")
        .disconnect();
```

#### How to set any element's attribute

```java
import static com.krynytskyyserhiy.automation.framework.keywords.Element.setElementAttribute;

setElementAttribute($("#element_selector"),"href","new attribute value");
```


#### Is there a way to write string-only selectors of different types and pass them some parameters

```java

//there's a helpful keyword 'SelenideSRH' which extends Selenide class and adds improves some it's basic $ and $$ functions.
//it recognizes some prefixes and returns appropriate By method
//you can also pass any numbers of parameters and all '%s' in selector string will be substituted by them  

SelenideSRH.$("//div[@id='someId1']/a[contains(@href,'home.html')]");

//another ways to pass xpath selector
SelenideSRH.$("xpath=//div[@id='someId1']/a[contains(@href, 'home.html')]");
SelenideSRH.$(".//div[@id='someId1']/a[contains(@href, 'home.html')]");
SelenideSRH.$("//div[@id='someId1']/a[contains(@href,'%s')]", "home.html");           // %s - is parameter will be substituted with "home.html"

//css selectors are default
SelenideSRH.$("div a[href*=%s] img.class%s","home.html", "1");                       // %s - are parameters will be substituted with "home.html" - first, and "1" second.


//there's a method __(Selector, parameters...) which will recognize which type of selector it is and will return appropriate By (with parameters substituted with their values, if any) 

SelenideSRH.$(__(".clas a img.clas%s", "1"));

//some other selectors

SelenideSRH.$("id=someid1");
SelenideSRH.$("name=sometext");
SelenideSRH.$("linkText=someLink");
SelenideSRH.$("className=some-class");

//all above are valid for $$ method
SelenideSRH.$$("//div[@class='%s']/a[contains(@href, 'home.html')]", "class1");


```

#### Is there a way to wait for element meet condition and not fail if it's not met

There'e a method waitForElementCondition_NoFailing(SelenideElement element, Condition condition, int maxWaitTime) in Wait keyword. It will wait till condition for element will be met or maxWaitTime if not met. 

```java

Wait.waitForElementCondition_NoFailing($(dialog.$dialogContainer), appear, 5*1000);

```


#### How to scroll to element inside some container (or if standard scrolling doesn't work)


```java

import com.krynytskyyserhiy.automation.framework.keywords.Element;

Element.scrollToElement($(selector));

```

