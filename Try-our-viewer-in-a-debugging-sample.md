This page describes how to use our tool in the sample.

If you want to try out only the viewer, please access http://sel-nod3v.ics.es.osaka-u.ac.jp.
(And jump to the <a href="#Viewer">Viewer page</a>)

## Requirements
* JDK 1.8
* Node.js (12.16.1 LTS)
* npm (>= 6.14.4)
* (for build jar files) Apache Maven (>= 3.5.4)

## Setup 
Clone our repository.

```
$ git clone https://github.com/k-shimari/nod4j.git
```

After cloning, prepare `nod4j.jar` and `selogger-0.2.3.jar` in this project root.

* `nod4j.jar` is available on [releases](https://github.com/k-shimari/nod4j/releases) page.
* `selogger-0.2.3.jar` is already included in this project root.

# The detail of debugging target

In this sample, we debug the following method problem.

![target](https://user-images.githubusercontent.com/31942441/78965016-c910e700-7b36-11ea-94ab-89613b837429.png)

This method will fail when the developer executes the following test.

![test](https://user-images.githubusercontent.com/31942441/78965033-d928c680-7b36-11ea-8a27-00c0324f1c08.png)

This test fails on line 17 and the developer can confirm the following message.
```
java.lang.AssertionError: expected:<30> but was:<20>
        at testsample.getMaxTest.getMaxTest1(getMaxTest.java:17)
```
However, this is the only message so it is difficult for the developer to find where the defect is.

This sample shows you how to debug the problem using our tool.

# Usage 

Our tool comprises three components: trace recorder, post-processor, and interactive view. 

  * The **trace recorder** component records an execution trace of a Java program in storage. 
  * The **post-processor** component links the recorded trace to the source files of the program. 
  * The **interactive view** shows the source code contents annotated with trace information. 

# Trace Recorder Usage

### Collect Execution Trace 

Run the tests to collect the execution trace.

```
cd <PROJECT_ROOT>/sample/demo/for_build
mvn test
```

The following is the test option written in `<PROJECT_ROOT>/sample/demo/for_build/pom.xml`.
```
 -javaagent:"../../../selogger-0.2.2.jar=output=../selogger,size=64,e=junit/framework/,e=org/junit/,e=org/apache/maven,e=org/hamcrest"
```
The detail of these options is described <a href="https://github.com/takashi-ishio/selogger/tree/develop">here<a>.

This test will fail with the following message.
It means that our recorder could collect the execution trace of the failed unit test.
```
[INFO] -------------------------------------------------------
[INFO]  T E S T S
[INFO] -------------------------------------------------------
[INFO] Running testsample.getMaxTest
[ERROR] Tests run: 1, Failures: 1, Errors: 0, Skipped: 0, Time elapsed: 0.088 s <<< FAILURE! - in testsample.getMaxTest
[ERROR] getMaxTest1(testsample.getMaxTest)  Time elapsed: 0.02 s  <<< FAILURE!
java.lang.AssertionError: expected:<30> but was:<20>
        at testsample.getMaxTest.getMaxTest1(getMaxTest.java:17)

[INFO]
[INFO] Results:
[INFO]
[ERROR] Failures: 
[ERROR]   getMaxTest.getMaxTest1:17 expected:<30> but was:<20>
[INFO]
[ERROR] Tests run: 1, Failures: 1, Errors: 0, Skipped: 0
[INFO]
[INFO] ------------------------------------------------------------------------
[INFO] BUILD FAILURE
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  5.047 s
[INFO] Finished at: 2020-04-10T14:11:40+09:00
[INFO] ------------------------------------------------------------------------
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-surefire-plugin:2.22.2:test (default-test) on project getmax: There are test failures.  
...     
```

We can find the execution trace in `<PROJECT_ROOT>/sample/demo/selogger`.

# Post Processor Usage
## Convert in the Format of JSON

To use the interactive view, you need to link the source code to the execution trace.
```
java -jar nod4j.jar <PROJECT_ROOT>/sample/demo/for_build  <PROJECT_ROOT>/sample/demo/selogger  <PROJECT_ROOT>/src/main/frontend/src/assets/project/demo
```
You can download or build `nod4j.jar`. (Build with maven: `mvn package`)

The three arguments specify a source code directory, an execution trace directory, and an output directory, respectively.

You can rename the output directory to the arbitrary one. (Edit xxx at `<PROJECT_ROOT>/src/main/frontend/src/assets/project/xxx`)

You can get `fileinfo.json` and `varinfo.json` in the output directory.

`fileinfo.json` contains the information of source code.

`varinfo.json` contains the information of values of the variable.


# Viewer Generator Usage

## Getting started

Run the following commands to install the packages.
```
$ cd src/main/frontend
$ npm install
```
## Build and Run
Run the following commands to build the project and start the server.
```
$ npm run build
$ npm run server
```

# Viewer 
## Open your project

Access localhost:8070, then you can see our view. (If you want to try only the viewer, please access http://sel-nod3v.ics.es.osaka-u.ac.jp)

![toppage2](https://user-images.githubusercontent.com/31942441/98774366-36b72580-242e-11eb-9f97-86a8adfdd056.png)

Please click `demo`.

`demo` project contains the Target Method (`src/sample/Main.java`) and its test Method (`test/sample/getMaxTest.java`).

Clicking the directory name, you can get into the directory.

![directory](https://user-images.githubusercontent.com/31942441/98774478-66fec400-242e-11eb-9a77-8e9cb33a4b1d.png)

And clicking the file name, you can open the view in another window.

You can see the following view about the target Method which gets the maximum number from given three numbers (`src/sample/Main.java`).

![view1](https://user-images.githubusercontent.com/31942441/98506233-5f101a00-229e-11eb-878e-31843fc2b4af.png)

And you can also see the following view about the test method (`test/sample/getMaxTest.java`).

![viewtest](https://user-images.githubusercontent.com/31942441/98506267-70f1bd00-229e-11eb-956a-578de3a175b6.png)


## Viewer Usage

Hovering your mouse cursor on the variable, you can see the values of the variable.

![values](https://user-images.githubusercontent.com/31942441/98509169-12c7d880-22a4-11eb-9bdf-fb0025890dd9.png)

You can find down and up arrows at the right side of each value in `src/sample/Main.java`.

This interactive view can filter the value based on the execution order of each instruction.

The down arrow means the filtering start point and the up arrow means the filtering end point.

![スライド4](https://user-images.githubusercontent.com/31942441/98509171-13606f00-22a4-11eb-8e93-298be296297e.png)

![スライド5](https://user-images.githubusercontent.com/31942441/98509172-13606f00-22a4-11eb-8a11-e927a37e1c0f.png)

1. You can check filter information at `INSTRUCTION FILTER` and delete filters by clicking buttons.

2. If no values are contained in the variable during the filtered period, the highlighting of the variable is turned off.

![スライド6](https://user-images.githubusercontent.com/31942441/98509165-1196ab80-22a4-11eb-8038-ee0d1e74e1ff.png)

If you want to clear the current filter, click the _X_ button  on the filter.

## Debugging Scenario
The target method selects the maximum number from given three numbers.

This method contains a bug which leads to failing the test in getMaxTest.java at line 17.

![スライド3](https://user-images.githubusercontent.com/31942441/98508257-8a950380-22a2-11eb-9016-6a90f3b931a7.PNG)

The bug can be fixed following steps:

  1. Hovering your mouse cursor on variable "max" at line 26, you can confirm the last value is "20".

![return](https://user-images.githubusercontent.com/31942441/98508303-9d0f3d00-22a2-11eb-8713-f427ad04e486.png)

  2. To filter the value, clicking on the left arrow of the sixth value of "num1" at line 8 as a start point. You can see filtered failure execution.

![スライド5](https://user-images.githubusercontent.com/31942441/98509172-13606f00-22a4-11eb-8a11-e927a37e1c0f.png)

  3. The highlighted variables show that the "max" was incorrectly assigned in line 12.

![max](https://user-images.githubusercontent.com/31942441/98508353-b0baa380-22a2-11eb-8025-be149ab16466.png)

  4. We can fix this bug by changing the variable "num1" to "num2" in line 11.
