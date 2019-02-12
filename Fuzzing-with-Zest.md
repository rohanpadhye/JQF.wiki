# Fuzzing with Zest over command-line

This tutorial walks through the process of writing a standalone test driver using [JQF](https://github.com/rohanpadhye/jqf), a structured input generator using [junit-quickcheck](https://pholser.github.io/junit-quickcheck), and fuzzing with the [Zest](https://arxiv.org/abs/1812.00078) algorithm using command-line scripts. If your test program is built using Maven, then it is much easier to use the [[JQF Maven Plugin]], which does not require you to install JQF locally or to run bash scripts.

## Requirements

For this tutorial, you will need: Java 8+, Apache Maven (to build JQF), Bash (to launch fuzzing scripts). This tutorial has been tested on MacaOS and Ubuntu Linux. It may also work on Windows under Cygwin or Git bash.

## Step 1: Build JQF

```
git clone https://github.com/rohanpadhye/jqf
cd jqf
mvn package
```

From here on, the tutorial will refer to the directory in which JQF has been cloned as `/path/to/jqf`.


## Step 2: Write a test driver

In this tutorial, we are going to test two properties about [`GregorianCalendar`](https://docs.oracle.com/javase/10/docs/api/java/util/GregorianCalendar.html) objects, which represent dates in the widely used Gregorian calendar system.

Let's say that we want to check that Gregorian calendar objects obey leap year rules. 

Here is a first draft of the test driver:

```java
import java.util.*;
import static java.util.GregorianCalendar.*;
import static org.junit.Assert.*;
import static org.junit.Assume.*;

public class CalendarTest {

    public void testLeapYear(GregorianCalendar cal) {
        // Assume that the date is Feb 29
        assumeTrue(cal.get(MONTH) == FEBRUARY);
        assumeTrue(cal.get(DAY_OF_MONTH) == 29);

        // Under this assumption, validate leap year rules
        int year = cal.get(YEAR);
        assertEquals(0, year % 4);
        if (year % 100 == 0) {
            assertEquals(0,year % 400);
        }
    }
}

```

The method `testLeapYear()` checks the following property: assuming that an input `GregorianCalendar` represents the date February 29, then it must belong to a year that is divisible by 4, but not divisible by 100 unless it is also divisible by 400. However, we need something to generate random instances of `GregorianCalendar` so that this test can be performed.

Let's save this file as `CalendarTest.java`.


## Step 2: Write an input generator

JQF leverages the `junit-quickcheck` framework to produce structured inputs. In order to generate inputs for type `T`, we need a class that extends [`Generator<T>`](https://pholser.github.io/junit-quickcheck/site/0.7/junit-quickcheck-core/apidocs/com/pholser/junit/quickcheck/generator/Generator.html). Such a subclass need only provide a method that can produce random instances of `T` using a provided source of randomness. The following is our generator for `GregorianCalendar` objects, in a file called `CalendarGenerator.java`:

```java
import java.util.GregorianCalendar;
import java.util.TimeZone;

import com.pholser.junit.quickcheck.generator.GenerationStatus;
import com.pholser.junit.quickcheck.generator.Generator;
import com.pholser.junit.quickcheck.random.SourceOfRandomness;

import static java.util.GregorianCalendar.*;

public class CalendarGenerator extends Generator<GregorianCalendar> {

    public CalendarGenerator() {
        super(GregorianCalendar.class); // Register the type of objects that we can create
    }

    // This method is invoked to generate a single test case
    @Override
    public GregorianCalendar generate(SourceOfRandomness random, GenerationStatus status) {
        // Initialize a calendar object
        GregorianCalendar cal = new GregorianCalendar();
        cal.setLenient(true); // This allows invalid dates to silently wrap (e.g. Apr 31 ==> May 1).

        // Randomly pibkc a day, month, and year
        cal.set(DAY_OF_MONTH, random.nextInt(31) + 1); // a number between 1 and 31 inclusive
        cal.set(MONTH, random.nextInt(12) + 1); // a number between 1 and 12 inclusive
        cal.set(YEAR, random.nextInt(cal.getMinimum(YEAR), cal.getMaximum(YEAR)));

        // Optionally also pick a time
        if (random.nextBoolean()) {
            cal.set(HOUR, random.nextInt(24));
            cal.set(MINUTE, random.nextInt(60));
            cal.set(SECOND, random.nextInt(60));
        }

        // Let's set a timezone
        // First, get supported timezone IDs (e.g. "America/Los_Angeles")
        String[] allTzIds = TimeZone.getAvailableIDs();

        // Next, choose one randomly from the array
        String tzId = random.choose(allTzIds);
        TimeZone tz = TimeZone.getTimeZone(tzId);

        // Assign it to the calendar
        cal.setTimeZone(tz);

		// Return the randomly generated calendar object
        return cal;
    }
}
```

## Step 3: Annotate test driver

Now that we have a class that can generate random instances of `GregorianCalendar`, we can specify in our test driver that we want to use this particular generator to create our inputs. To do this, we use the `@From(CalendarGenerator.class)` annotation on the `cal` parameter to our test method `testLeapYear()`. Check out the [junit-quickcheck documentation](https://pholser.github.io/junit-quickcheck/site/0.8.2/usage/other-types.html) for advanced ways of composing generators (e.g. automatically synthesizing generators from constructors or public fields).

We also need a couple of other annotations to make this a test driver that JQF can fuzz. First, we need to annotate the test class with `@RunWith(JQF.class)`. This tells JUnit that we are using the JQF engine to invoke test methods. Second, we must annotate the test method with `@Fuzz`. This helps JQF find the methods in the test class for which it can generate inputs. JQF test classes extend standard JUnit test classes, so you can also have parameter-less methods annotated with `@Test` for example, just like you would with old-school JUnit. Here is our updated test driver `CalendarTest.java` with the `@RunWith`, `@Fuzz`, and `@From` annotations applied:

```java
import java.util.*;
import static java.util.GregorianCalendar.*;
import static org.junit.Assert.*;
import static org.junit.Assume.*;

import com.pholser.junit.quickcheck.*;
import edu.berkeley.cs.jqf.fuzz.*;

@RunWith(JQF.class)
public class CalendarTest {

    @Fuzz
    public void testLeapYear(@From(CalendarGenerator.class) GregorianCalendar cal) {
        // Assume that the date is Feb 29
        assumeTrue(cal.get(MONTH) == FEBRUARY);
        assumeTrue(cal.get(DAY_OF_MONTH) == 29);

        // Under this assumption, validate leap year rules
        int year = cal.get(YEAR);
        assertEquals(0, year % 4);
        if (year % 100 == 0) {
            assertEquals(0,year % 400);
        }
    }
}

```

## Step 4: Compile test driver and generator




## Step 5: Fuzz with Zest

## Step 6: Add a more complex test method

