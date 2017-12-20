You can run tests based on this framework in Jenkins.

For example, you can create maven project and push it to some version control system. Let's say Git. So in your jenkins job you, first, checkout from version control repository, then execute maven goal (e.g. *test*)
  
You can create TestNG suite xml file where you can specify all needed parameters, and which tests should be run. 

Another way is to pass parameters as environment variables. In your pom.xml file you probably need to configure maven-surefire plugin what should be run.
  
For example:

```xml
    <properties>
        <srhauto.suite>suite1.xml</srhauto.suite>
    </properties>

   <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-surefire-plugin</artifactId>
                <version>2.19.1</version>
                <configuration>
                    <suiteXmlFiles>
                        <suiteXmlFile>src/main/resources/suites/${srhauto.suite}</suiteXmlFile>
                    </suiteXmlFiles>
                </configuration>
            </plugin>
        </plugins>
    </build>
```

and then specify goal to execute in your Jenkins job configuration:

```
test -X -U -Dsrhauto.browser=chrome -Dsrhauto.suite=suite.xml  -Dsrhauto.customParameter="150000" -Dsrhauto.remote="http://10.70.100.11:4444/wd/hub" -Dsrhauto.appPath="https://lvperflnx01:8181/esuite-perf/"
```

There are many ways on how to specify what should be run and how to pass parameters. Read Jenkins, TestNG and maven-surefire plugin documentation for more info.