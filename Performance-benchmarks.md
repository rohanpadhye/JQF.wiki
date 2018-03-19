# Executions per second

These experiments were run on a single-core of an Intel(R) Core(TM) i7-5930K CPU @ 3.50GHz with 16GB RAM running Ubuntu 14.04. 

All of the runs described below were non-trivial, in that they were successful in [[finding bugs|Bug Trophy Case]].

## JDK - Formatting Dates

See [`DateFormatterTest#fuzzSimple`](https://github.com/rohanpadhye/jqf/blob/master/examples/src/test/java/edu/berkeley/cs/jqf/examples/jdk/DateFormatterTest.java)

[[images/execs-date.png]]

## Apache Maven - Parsing `pom.xml` input to internal project model

See [`ModelReaderTest#testWithInputStream`](https://github.com/rohanpadhye/jqf/blob/master/examples/src/test/java/edu/berkeley/cs/jqf/examples/maven/ModelReaderTest.java)

[[images/execs-maven.png]]

## Mozilla Rhino - Compiling JavaScript to Java bytecode

See [`CompilerTest#testWithGenerator`](https://github.com/rohanpadhye/jqf/blob/master/examples/src/test/java/edu/berkeley/cs/jqf/examples/rhino/CompilerTest.java)

[[images/execs-rhino.png]]


