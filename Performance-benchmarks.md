# Executions per second

Here are some performance benchmarks for running JQF with AFL 2.52b. The experiments were run on a single-core of an Intel(R) Core(TM) i7-5930K CPU @ 3.50GHz with 16GB RAM running Ubuntu 17.10.

All of the runs described below were non-trivial, in that they were successful in [[finding bugs|Bug Trophy Case]].

## JDK - Formatting Dates

See [`DateFormatterTest#fuzzSimple`](https://github.com/rohanpadhye/jqf/blob/master/examples/src/test/java/edu/berkeley/cs/jqf/examples/jdk/DateFormatterTest.java)

[[images/execs-date.png]]

## Apache Maven - Parsing `pom.xml` input to internal model

See [`ModelReaderTest#testWithInputStream`](https://github.com/rohanpadhye/jqf/blob/master/examples/src/test/java/edu/berkeley/cs/jqf/examples/maven/ModelReaderTest.java)

[[images/execs-maven.png]]

## Mozilla Rhino - Compiling JavaScript to Java bytecode

See [`CompilerTest#testWithGenerator`](https://github.com/rohanpadhye/jqf/blob/master/examples/src/test/java/edu/berkeley/cs/jqf/examples/rhino/CompilerTest.java)

[[images/execs-rhino.png]]

Plots generated using `afl-plot` script from [AFL](http://lcamtuf.coredump.cx/afl).

