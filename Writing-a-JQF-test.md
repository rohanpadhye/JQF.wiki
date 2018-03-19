JQF tests are [JUnit](http://junit.org) tests that take one or more arguments. JQF generates the values for these arguments many times, in what is called a *fuzzing loop*.

JQF builds on [junit-quickcheck](https://github.com/pholser/junit-quickcheck), so do checkout the [junit-quickcheck documentation](https://pholser.github.io/junit-quickcheck/site/0.7) for tips on writing generators for complex types. Let's summarize some of the differences between junit-quickcheck and JQF:

- Test methods must be annotated with `@Fuzz` instead of `@Property`. The `@Property` annotation allowed setting several configuration parameters such as the number of trials or the random seed to use; in JQF, we defer the running of the fuzzing loop to a separately configurable front-end. For example, when [[using AFL|Fuzzing with AFL]] as the front-end, the fuzzing loop runs infinitely unless the AFL process is killed by an external user.
- Test classes must be annotated with `@RunWith(JQF.class)` instead of `@RunWith(JunitQuickcheck.class`). However, class `JQF` extends `JunitQuickcheck`, so a JQF test class can have a mix of JQF `@Fuzz` targets, Quickcheck `@Property` tests and classic Junit `@Test` methods without any arguments. 

All JQF tests can be part of your standard unit test suite. By default, JQF uses [NoGuidance](https://rohanpadhye.github.io/jqf/apidocs/edu/berkeley/cs/jqf/fuzz/guidance/NoGuidance.html) for 100 trials, which is basically the same as standard quickcheck (i.e. random values without any feedback), and therefore runs very quickly as part of the standard build lifecycle. The same tests can later be run with feedback (such as [AFLGuidance](https://rohanpadhye.github.io/jqf/apidocs/edu/berkeley/cs/jqf/fuzz/guidance/AFLGuidance.html) -- see [[fuzzing with AFL]]) if you have more time.

## Adding Dependencies to JQF

You'll of course need to add JQF as a dependency to your test classes. You can either add that manually or using Maven.

### Command-line

Use the handy script `classpath.sh` that expands to the JQF classpath needed to compile your tests.

```bash
# Assume you have a test class in `MyTest.java`
javac -cp $(jqf/scripts/classpath.sh) MyTest.java
```
### Maven

If you `mvn install` JQF from the JQF directory then you'll have the snapshot in your local repository which you can now import in your custom project as follows:

```xml

    <dependencies>
        <dependency>
            <groupId>edu.berkeley.cs</groupId>
            <artifactId>jqf-fuzz</artifactId>
            <version>1.0-alpha-2</version>
        </dependency>
        <dependency>
            <groupId>edu.berkeley.cs</groupId>
            <artifactId>jqf-instrument</artifactId>
            <version>1.0-alpha-2</version>
        </dependency>
    </dependencies>
```

Note: You may want to double-check what is the [latest released version](https://github.com/rohanpadhye/jqf/releases/latest), since this wiki page may go out of date. Use the version string after the prefix "jqf-" (e.g. if the release is "jqf-1.0-beta-1" then use "1.0-beta-1" as version).

## Sample tests

Look at some [examples](https://github.com/rohanpadhye/jqf/tree/master/examples/src/test/java/edu/berkeley/cs/jqf/examples) bundled with JQF for sample tests.

Let's walk through some examples here.

### [JDK DateTimeFormatter](https://github.com/rohanpadhye/jqf/blob/master/examples/src/test/java/edu/berkeley/cs/jqf/examples/jdk/DateFormatterTest.java)

```java
@RunWith(JQF.class)
public class DateFormatterTest {
    @Fuzz
    public void fuzzLocalDateTime(String date, String pattern) throws IllegalArgumentException, DateTimeParseException {
        LocalDateTime.parse(date, DateTimeFormatter.ofPattern(pattern));
    }
}
```

Here, we test the date formatting logic in the `java.time` package. JQF will generate the `date` and `pattern` automatically. Anything listed in the `throws` clause is assumed to be normal, i.e. we expect those exceptions to be thrown by our code, so they will not be marked as failures. Any other exceptions (e.g. `ArrayIndexOutOfBoundsException` or `NullPointerException`) will be marked as failures.

### [JDK ImageIO - PNG parsing](https://github.com/rohanpadhye/jqf/blob/master/examples/src/test/java/edu/berkeley/cs/jqf/examples/imageio/PngReaderTest.java)

```java

@RunWith(JQF.class)
public class PngReaderTest {
    @Fuzz
    public void read(ImageInputStream input) throws IOException {
        // Decode image from input stream
        reader.setInput(input);
        // Bound dimensions
        Assume.assumeTrue(reader.getHeight(0) < 1024);
        Assume.assumeTrue(reader.getWidth(0) < 1024);
        // Parse PNG
        reader.read(0);
    }
}
```

JQF generates the `ImageInputStream` automatically (using the registered [ImageInputStreamGenerator](https://github.com/rohanpadhye/jqf/blob/master/examples/src/main/java/edu/berkeley/cs/jqf/examples/imageio/ImageInputStreamGenerator.java)).

If a generated input stream leads to a very large input, the `assume` statements will fail and JQF will discard those inputs. Any exceptions other than `IOException` thrown from the parser are considered failures.

### [Maven - ModelReader](https://github.com/rohanpadhye/jqf/blob/master/examples/src/test/java/edu/berkeley/cs/jqf/examples/maven/ModelReaderTest.java)

```java
@RunWith(JQF.class)
public class ModelReaderTest {
    @Fuzz
    public void testWithSequence(InputStream in) throws IOException {
        ModelReader reader = new DefaultModelReader();
        Model model = reader.read(in, null);
        Assert.assertNotNull(model);
    }

    @Fuzz
    public void testWithGenerator(@From(XmlDocumentGenerator.class) @Dictionary("dictionaries/maven-model.dict") Document dom) throws IOException {
        testWithSequence(XmlDocumentGenerator.documentToInputStream(dom));
    }
}
```

In this example, we test Apache Maven's parsing of the `pom.xml` file. We can either make JQF provide a sequence of characters in an `InputStream`, which is the first variant -- `testWithSequence` -- or we can explicitly provide a generator of valid XML files using the W3C DOM API, the [XmlDocumentGenerator](https://github.com/rohanpadhye/jqf/blob/master/examples/src/main/java/edu/berkeley/cs/jqf/examples/XmlDocumentGenerator.java), and then test the Maven POM parsing in `testWithGenerator`. For the DOM generator, we also provide a dictionary file comprising of literal strings scraped from the `MavenXpp3Reader` class.