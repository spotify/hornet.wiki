### Create a JUnit Test
This should call your service externally.  There are some examples [here][1].

### Test you JUnit Test
Make sure the test runs successfully once through your IDE in the usual way.

### Separate Unit Tests and Integration/Load Tests (Optional)  

It is a good idea to separate your unit tests from your load tests or
integration tests.  To do this, create a tagging [interface][2] and then using
that annotation to tag your JUnit test classes.  Adding the following to your
pom.xml under the <plugins> element.  This will separate integration tests to
only run in the `verify` target (make sure to replace <excludedGroups> with your
interface):

         <!-- Separate unit and integration tests -->
          <plugin>
            <artifactId>maven-surefire-plugin</artifactId>
            <version>2.18.1</version>
            <configuration>
              <excludedGroups>[INTEGRATION INTERFACE]</excludedGroups>
            </configuration>
          </plugin>
          <plugin>
            <artifactId>maven-failsafe-plugin</artifactId>
            <version>2.18.1</version>
            <configuration>
              <includes>
                <include>**/*.java</include>
              </includes>
              <groups>[INTEGRATION INTERFACE]</groups>
            </configuration>
            <executions>
              <execution>
                <goals>
                  <goal>integration-test</goal>
                  <goal>verify</goal>
                </goals>
              </execution>
            </executions>
          </plugin>


### Create a Fat Jar of your Test with Dependencies
Add the following to your pom.xml under the <plugins> dir:

          <!-- Create fat jar -->
          <plugin>
            <artifactId>maven-assembly-plugin</artifactId>
            <configuration>
              <descriptorRefs>
                <descriptorRef>jar-with-dependencies</descriptorRef>
              </descriptorRefs>
            </configuration>
          </plugin>
    
          <!-- Create test jar -->
          <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-jar-plugin</artifactId>
            <version>3.0.2</version>
            <executions>
              <execution>
                <goals>
                  <goal>test-jar</goal>
                </goals>
              </execution>
            </executions>
          </plugin>

The first, creates a fat jar of your application with all dependencies.  The
second, creates a jar of all your test classes.  This makes it easier to give
Hornet access to all tests plus dependencies.

Build everything:

    mvn compile test-compile assembly:single jar:test-jar

### Download and Build Hornet
You can clone the project or download a zip for github

     $ git@ghe.spotify.net:eyal/hornet.git
     $ sbt assembly

Assuming that this is now in the $HORNET dir (or in your path

### Create a Load Test Configuration
Take a look at the [Configuration](Configuration) section.

### Run a Load Test
    $ $HORNET/bin/hornet -cp <TEST_JAR_FILE> --config [PATH_TO_CONFIG] bench

### Generate a report
    $ $HORNET/bin/hornet -cp <TEST_JAR_FILE> --config [PATH_TO_CONFIG] report --html-report

[1]: https://ghe.spotify.net/eyal/hornet-example/tree/master/src/test/java/com/spotify/hornet/example
[2]: https://ghe.spotify.net/eyal/hornet-example/blob/master/src/test/java/com/spotify/hornet/example/IntegrationTest.java