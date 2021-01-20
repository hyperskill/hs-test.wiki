## Table of contents
1. [About](#About)
2. [General testing process](#General-testing-process)
    1. [generate](#generate)
    2. [run](#run)
    3. [check](#check)
3. [TestCase class](#TestCase-class)
    1. [Input](#Input)
    2. [Arguments](#Arguments)
    3. [Files](#Files)
    4. [Time limit](#Time-limit)
    5. [Attach](#Attach)
4. [Generate method](#Generate-method)
5. [Check method](#Check-method)

## About

In the `hs-test` library, tests are a set of test cases. One test case is an object of the `TestCase` class. The `generate` method should generate a list of objects of the `TestCase` class and return it. It's a low-level mechanism of writing tests.

In the previous sections, you saw tests with dynamically generated input, but it is possible to create tests with static predetermined input. If the program to test is rather simple you can use this kind of tests to check it.

Dynamic testing has some benefits over tests with static input:

1) You are able to test small parts of the output compared to checking the whole output. Parsing the whole output to determine if the program written correctly may be more error-prone rather than parsing small pieces of the output.
2) Some programs aren't testable with static input because the input may be dependent on the previous output (for example, Tic-Tac-Toe game).

This method of testing revealed serious weaknesses and limitations for testing complex programs. Use static input only when the program to be tested is very simple. In other cases, it's strongly recommended to use [dynamic testing](https://github.com/hyperskill/hs-test/wiki/Writing-tests).

## General testing process

You can see the abstract testing algorithm in the code block below.

```
tests = generate()
for (test : tests) {
    output = run(test)
    result = check(output, test.attach)
    if (not result.correct) {
        break
    }
}
```

So, you can see that there are three functions here - generate, run, check. Let's consider them below. 

### generate

The generate function is intended for creating test cases. This function returns the list of test cases. Each test case contains enough information for this separate test. For example, what data should be submitted to the standard input of the program or what files should be created before the start of this test, with which command-line arguments the program should be launched.

Note that the content of this function will be different for each stage of each project. That's why this is the first function **you should implement** while writing tests for a project.

### run

This function runs user code.

First, it launches the **main method** of the program being tested with the **command-line arguments** listed in the test case.

Second, it puts the text saved in the test case in the **standard input** before running the main method. It looks like the user is entering something into the program from the keyboard, but in fact, it is predefined in the test case.

This method also **creates the necessary files** before starting the test (for example, the stage description says you should read the data from the file). After the main method is executed, these files are deleted.

Also, this function makes sure that the values of all variables in the program are **the same** each time. For example, in Java, there are static variables that keep their value between method executions. In Python, there are variables inside the module, which also do not change their value between main file executions, because modules are imported only once during the whole period of the program execution. So, this method also changes all the variables in the program to the **original state** as if before running the first test.

This method returns what the program printed to the console, i.e. the **standard output**.

You **don't need to implement** this function, it is always the same for all the stages of all the projects, so it's already written.

### check

This function is intended to check the correctness of the student program. It takes two parameters - the output of the program for the current test and attach to the test (this attach should also be added to the test case in the generate function).

The function returns a special object containing 2 fields - correct and feedback. We will consider them later.

As you can see from the algorithm above, the first failed test stops testing.

Note that the content of this function will be different for each stage of each project. That's why this is the second function **you should implement** while writing tests for a project.

## TestCase class

One test case is a single run of the user program. Before creating an object of the `TestCase` class, it is necessary to import it.

```java
import org.hyperskill.hstest.testcase.TestCase;
```

The `TestCase` class contains one constructor - it is an empty one. To parameterize a test case, semi-builder pattern is used - each method returns a reference to the object itself, and method calls can be joined into a call chain.

```java
new TestCase()
    .setInput(text)
    .setAttach(object)
    .setFile(src, content)
    .setFile(src2, content2)
```

### Input

The first and most frequently used method is `setInput(string)`. It is intended to simulate input using the keyboard. The method takes one parameter - what exactly should be entered from the keyboard during the user program execution. 

Let's look at this example:

```java
testCase.setInput("15\n23")
```

In this case, the user's program below will run normally, count two numbers, and print their sum as if the user had entered these numbers using the keyboard. If you run these program directly, you will actually have to enter these two numbers from the keyboard. And you can use the `setInput` method to prepare this data in advance.

```java
...
public static void main(String[] args) {
    Scanner scanner = new Scanner(System.in);
    int firstNum = scanner.nextInt();
    int secondNum = scanner.nextInt();
    System.out.println(firstNum + secondNum);
}
...
```

### Arguments

The test case can also be parameterized by command line arguments. These arguments are passed to the program when starting the program from the console. For example:

```
$ java Renamer --from old --to new --all
```

In this case, the Java program will get an array of five arguments: `[--from, old, --to, new, --all]`.

An example of how to set up a command-line arguments for test cases can be seen below:

```java
testCase.setArguments("--from", "old", "--to", "new", "--all")
```

An example of using command line arguments in user code can be seen below:

```java
...
public static void main(String[] args) {
    System.out.println(args.length);
    for (String arg : args) {
        System.out.println(arg);
    }
}
...
```

### Files

You can also create external files for testing. Before starting the test case, these files are created on the file system so that the student's program can read them. After the user program finishes, these will be deleted from the file system.

An example of how to set up external files for test cases can be seen below:

```java
testCase
    .setFile("file1.txt", "File content")
    .setFile("file2.txt", "Another content")
```

Below you can see examples of using these external files in the user's code:

```java
...
public static void main(String[] args) throws Exception {
    Scanner sc = new Scanner(new File("file1.txt"));
    System.out.println(sc.nextLine());
    sc.close();
}
...
```

### Time limit

By default, the user program has 15 seconds to do all the necessary work. When the time runs out, the program shuts down and the user is shown a message that the time limit has been exceeded.

You can make the limit bigger, smaller, or you can turn it off. You can do this using the `setTimeLimit(ms)` method. Notice, that you need to specify the limit in milliseconds (so, by default it's 15000). If you want to disable time limit, make it negative or zero, for example -1.

```java
testCase.setTimeLimit(10000)
```

### Attach

You can also attach any object to the test case. This is an internal object, it will be available during checking inside the check method. You can put in the test input, feedback, anything that can help you to check this particular test case.

Below you can see how to attach the object to the test case. Note that it is necessary to apply generics.

```java
import org.hyperskill.hstest.stage.StageTest;
import org.hyperskill.hstest.testcase.CheckResult;
import org.hyperskill.hstest.testcase.TestCase;

import java.util.List;

class Attach {
    String feedback;
    int count;
    Attach(String feedback, int count) {
        this.feedback = feedback;
        this.count = count;
    }
}

public class SampleTest extends StageTest<Attach> {
    @Override
    public List<TestCase<Attach>> generate() {
        return List.of(
            new TestCase<Attach>().setAttach(
                new Attach("Sample feedback", 1)),

            new TestCase<Attach>().setAttach(
                new Attach("Another feedback", 2))
        );
    }

    @Override
    public CheckResult check(String reply, Attach attach) {
        if (!reply.contains(Integer.toString(attach.count))) {
            return CheckResult.wrong(attach.feedback);
        }
        return CheckResult.correct();
    }
}
```

## Generate method

You can generate these test cases within the generate method. In the case of Java, this method must return `List`. You can see an example of using the method in the example of Attach (previous example).

## Check method

The check method is used to check the the user's solution. This method has 2 parameters - `reply` and `attach`. The first parameter is the output of the user's program to the standard output. Below you can see examples of student programs that print data to the standard output.

```java
...
public static void main(String[] args) {
    System.out.println("Hello World!");
    System.out.println("Second line also");
}
...
```

Everything that the user's program has outputted to the standard output is passed as the first argument to the check method. Therefore, in the following examples, the `reply` variable will be equal to `"Hello world!\nSecond line also\n"`.

This method must return the `CheckResult` object. If the user's solution is incorrect, it is necessary to explain why - for example, in the example below in the check method it is checked that the user printed exactly 2 lines, and if the user not printed 2 lines, then inform the user what went wrong during checking.

```java
import org.hyperskill.hstest.stage.StageTest;
import org.hyperskill.hstest.testcase.CheckResult;
import org.hyperskill.hstest.testcase.TestCase;

import java.util.List;

public class SampleTest extends StageTest {
    @Override
    public List<TestCase> generate() {
        return List.of(
            new TestCase()
        );
    }

    @Override
    public CheckResult check(String reply, Object attach) {
        if (reply.trim().split().length == 2) {
             return CheckResult.correct();
        }
        return CheckResult.wrong("You should output exactly two lines");
    }
}
```

Instead of returning `CheckResult` object you may throw `WrongAnswer` or `TestPassed` error to indicate about the result of the test. It can be useful if you are under a lot of methods and don't want to continue checking everything else.

Since throwing any exceptions in the `check` method is prohibited (it indicates that something went wrong in tests and tests should be corrected), a lot of tests forced to be written like this:

```java
... deep into method calls
    if (some_parse_problem) {
        throw new Exception(feedback);
    }
...

... check method
List<Grid> grids;
try {
     grids = Grid.parse(out);
} catch (Exception ex) {
     return CheckResult.wrong(ex.getMessage());
}
...
```

But it's allowed to throw `WrongAnswer` and `TestPassed` errors. Now, you can write this code in a more understandable way without many unnecessary `try/catch` constructions.

```java
import org.hyperskill.hstest.exception.outcomes.WrongAnswer;

... deep into method calls
    if (some_parse_problem) {
       throw new WrongAnswer(feedback);
    }
...

... check method
List<Grid> grids = Grid.parse(out);
...
```