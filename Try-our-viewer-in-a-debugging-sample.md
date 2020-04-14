This page describes how to use our tool on the sample.

If you want to know only how to use our viewer, jump <a href="#Viewer">Viewer</a>

At first, if you want to try our sample, please clone this repository.

# The detail of debugging target

In this sample, we debug the problem of the following method.
![target](https://user-images.githubusercontent.com/31942441/78965016-c910e700-7b36-11ea-94ab-89613b837429.png)

This method fails when we execute the following test.

![test](https://user-images.githubusercontent.com/31942441/78965033-d928c680-7b36-11ea-8a27-00c0324f1c08.png)

This test fails in line 17 and the developer can get the following messages.
```
java.lang.AssertionError: expected:<30> but was:<20>
        at testsample.getMaxTest.getMaxTest1(getMaxTest.java:17)
```
But only this message, the developer has difficulty finding where the defect is in the target method.

In this sample, we describe how to debug the problem by using our tool.


# Trace Recorder Usage
## Pre-requirements
  * Apache Maven 
  * JDK 1.8
### Collect Execution Trace 

To collect the execution trace, we execute the test.

```
$ cd ./sample/demo/for_build
$ mvn test
```

The following is the test option written in `sample/demo/pom.xml`.
```
 -javaagent:"../../../selogger-0.2.1.jar=output=../selogger,size=64,e=junit/framework/,e=org/junit/,e=org/apache/maven,e=org/hamcrest"
```
The detail of these options is described <a href="https://github.com/takashi-ishio/selogger/tree/develop">here<a>.

This test will fail.

If you can confirm the following message, our recorder can collect right information about the failing unit test.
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

You can find the execution trace in /path/to/sample/demo/selogger.

# Post Processor Usage
## Convert in the Format of JSON

To use the interactive view, we need to link the source code to the execution trace.
```
java -jar nod4j.jar sample/demo/for_build  sample/demo/selogger  src/main/frontend/src/assets/project/demo
```
`nod4j.jar` locates in the project root. (or you can create executing `mvn package`)

The three arguments specify a source code directory, an execution trace directory, and an output directory, respectively.

You can rename the output directory to the arbitrary one. (Edit xxx at `src/main/frontend/src/assets/project/xxx`)

You can get `fileinfo.json` and `varinfo.json` in the output directory.

`fileinfo.json` contains the information of source code.

`varinfo.json` contains the information of values of the variable.


# Viewer Generator Usage

## Pre-requirements

* Node.js (12.16.1 LTS)
* npm (6.14.4)


## Getting started

Run the following commands to install the packages.
```
$ cd nod4j/src/main/frontend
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
![toppage](https://user-images.githubusercontent.com/31942441/79064246-3f9e1800-7ce2-11ea-959e-e30076aa8422.png)

Add `demo` on the main page. 

![toppage2](https://user-images.githubusercontent.com/31942441/79064247-4036ae80-7ce2-11ea-975f-d05846c529f5.png)

Please click `demo`.

![toppage3](https://user-images.githubusercontent.com/31942441/79064248-40cf4500-7ce2-11ea-8210-85783749012d.png)


`demo` project contains the Target Method (`src/sample/Main.java`) and its test Method (`test/sample/getMaxTest.java`).

Clicking the directory name, you can get into the directory.

![directory](https://user-images.githubusercontent.com/31942441/79100372-4b9cdf00-7da1-11ea-949a-461965db4ed1.png)

And clicking the file name, you can open the view in another window.

You can see the following view about the target Method which gets the maximum number from given three numbers (`src/sample/Main.java`).

![view1](https://user-images.githubusercontent.com/31942441/79064245-3dd45480-7ce2-11ea-8a02-ede8b6c1afb8.png)

And you can also see the following view about the test method (`test/sample/getMaxTest.java`).

![viewtest](https://user-images.githubusercontent.com/31942441/79100466-869f1280-7da1-11ea-8916-e1df1fdf77a2.png)


## Viewer Usage

Hovering your mouse cursor on the variable, you can see the values of the variable.

![values](https://user-images.githubusercontent.com/31942441/79101097-d29e8700-7da2-11ea-8df0-05f2e103b429.png)

You can find down and up arrows at the right side of each value in `src/sample/Main.java`.

This interactive view can filter the value based on the execution order of each instruction.

The down arrow means the filtering start point and the up arrow means the filtering end point.

![スライド4](https://user-images.githubusercontent.com/31942441/79101157-ef3abf00-7da2-11ea-8de8-a9010b6e2282.PNG)

![スライド5](https://user-images.githubusercontent.com/31942441/79101233-0ed1e780-7da3-11ea-8575-d5161cf2f068.PNG)

1. You can check filter information at `TIMESTAMP FILTER` and delete filters by clicking buttons.

2. If no values are contained in the variable during the filtered period, the highlighting of the variable is turned off.

![スライド6](https://user-images.githubusercontent.com/31942441/79101647-f7dfc500-7da3-11ea-9e28-c00d1beac69a.PNG)

## Debugging Scenario
The target method selects the maximum number from given three numbers.

This method contains a bug which leads to failing the test in getMaxTest.java at line 17.

![スライド3](https://user-images.githubusercontent.com/31942441/79100672-f9a88900-7da1-11ea-9337-bd17fffa2945.PNG)

The bug can be fixed following steps:

  1. Hovering your mouse cursor on variable "max" at line 26, you can confirm the last value is "20".

![return](https://user-images.githubusercontent.com/31942441/79106240-13030280-7dad-11ea-8c50-9d6a28e18d09.png)

  2. To filter the value, clicking on the left arrow of the sixth value of "num1" at line 8 as a start point. You can see filtered failure execution.

![スライド5](https://user-images.githubusercontent.com/31942441/79101233-0ed1e780-7da3-11ea-8575-d5161cf2f068.PNG)

  3. The highlighted variables show that the "max" was incorrectly assigned in line 12.

![max](https://user-images.githubusercontent.com/31942441/79106466-89a00000-7dad-11ea-8179-ef5d565b27e6.png)

  4. We can fix this bug by changing the variable "num1" to "num2" in line 11.
