JQF is a feedback-directed fuzz testing platform for Java. 

JQF is built on top of [junit-quickcheck](https://github.com/pholser/junit-quickcheck), which itself lets you write [Quickcheck](https://en.wikipedia.org/wiki/QuickCheck)-like generators and properties in a [Junit](http://junit.org)-style test class. 

Unlike quickcheck, which generates inputs using a random number generator, JQF receives feedback about the test program (such as the execution path for a given test case) that can be used to better guide input generation and reach corner cases that would not be executed by random sampling alone. Thus, JQF enables **coverage-guided mutational fuzzing**, among other things.

JQF receives feedback from the program by performing on-the-fly bytecode instrumentation using the [ASM](http://asm.ow2.org) toolkit. JQF is [[quite fast|Benchmarks]], and can usually execute several hundred test cases per second for complex tests such as HTTP request parsing using Apache Tomcat and PNG decoding using Java ImageIO.

# Quickstart

Write a Junit-like test class annotated with `@RunWith` and write some test methods annotated with `@Fuzz`. The arguments to the test methods will be fuzzed by JQF:

```java
@RunWith(JQF.class)
public class DateFormatterTest {
    @Fuzz
    public void fuzzSimple(Date date, String format) throws IllegalArgumentException, ParseException {
        // Create a formatter using the input format
        DateFormat df = new SimpleDateFormat(format);
        // Serialize a Date object to a String
        df.format(date);
    }
}
```


Fuzz with AFL:
```bash
$ jqf/bin/jqf-afl-fuzz -o results_dir DateFormatterTest fuzzSimple
```

Grab a coffee while AFL does its thing:

**TODO: Paste image of AFL finding a crash**

Ooh! We found a crash. Let's reproduce the test case and see what the error was.

```
$ jqf/bin/jqf-repro DateFormatterTest fuzzSimple results_dir/crashes/id:000000
java.lang.ArrayIndexOutOfBoundsException: 127
	at java.text.SimpleDateFormat.subFormat(SimpleDateFormat.java)
	at java.text.SimpleDateFormat.format(SimpleDateFormat.java)
	at java.text.SimpleDateFormat.format(SimpleDateFormat.java)
	at java.text.DateFormat.format(DateFormat.java)
```

This shouldn't happen! `DateFormat.format()` does not specify that it will throw `ArrayIndexOutOfBoundsException`. Time to file a bug report :-)

# More details

## Building JQF

Getting started with JQF is easy. It mostly uses [Apache Maven](https://maven.apache.org) to manage its build infrastructure. The [README](https://github.com/rohanpadhye/jqf/blob/master/README.md) typically has the most up-to-date instructions on requirements as well as instructions to compile and run.

## Using JQF

### Writing tests

JQF builds on top of [junit-quickcheck](https://github.com/pholser/junit-quickcheck), so any valid quickcheck property and input generator works with JQF. The [junit-quickcheck documentation](https://pholser.github.io/junit-quickcheck/site/0.8-alpha-7/usage/getting-started.html) is a great place to learn to write quickcheck tests and generators. Just remember to update the annotations on your test class from `@RunWith(JUnitQuickcheck.class)` to `@RunWith(JQF.class)` and the annotations on your test methods from `@Property` to `@Fuzz` if you want them to work with JQF.

For a JQF-centric tutorial on writing an effective fuzz target, see [[Writing a JQF test]].

### Fuzzing

JQF ships with out-of-the-box support for fuzzing with [American Fuzzy Lop (AFL)](http://lcamtuf.coredump.cx/afl). AFL has been used to find numerous bugs in C (and LLVM) programs using lightweight instrumentation and coverage-guided fuzzing. If you've never used AFL before, the [AFL quickstart guide](http://lcamtuf.coredump.cx/afl/QuickStartGuide.txt) may be a worthwhile read. In a nutshell, you want to run `afl-fuzz` on an *instrumented program* (known as the *target*), providing an input and output directory that respectively contain the input files to start with (known as the *seeds*) and where AFL will save the fuzzed inputs that it considers interesting (either because they found new code coverage or they resulted in a crash). JQF lets you run AFL on Java programs, so you can skip the steps relating to instrumenting C programs with `afl-gcc` or `afl-clang`. Instead, you give AFL the target program `jqf-afl`, which takes as arguments the Java test class and method that you want to fuzz. Simple enough. See [[Fuzzing Java with AFL]] for more details.

## Hacking on JQF

One of JQF's core features is its ease of extensibility. Although a coverage-guided fuzz-with-AFL mode is provided out of the box, you can easily change the front-end to use different types of feedback (other than branch coverage) and input generation techniques other than AFL. See [[Extending JQF: The Guidance Interface]].

If you delve into the API exposed by JQF, you may also be interested in knowing more about the program instrumentation that JQF uses and the way it generates trace events for use in guided fuzzing. We've outlined some key points in the article on [[Implementation Details]].

# Contact the developers

We want your feedback! (haha, get it? get it?) 

If you've found a bug or are having trouble getting JQF to work, please open an issue on the [issue tracker](https://github.com/rohanpadhye/jqf/issues). You can also use this platform to post feature requests.

If it's some sort of fuzzing emergency you can always send an email to the main developer: [Rohan Padhye](https://people.eecs.berkeley.edu/~rohanpadhye).
