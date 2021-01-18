[OBSOLETE]

### General testing process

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
