### About dynamic testing

Until now, you've been dealing with tests with static input. Static input means that all input is determined before the user program starts. But there are some disadvantages to this approach:

Sometimes it is not known in advance what to input to the program. For example, if the user's program is a game, then it should be played depending on what is happening in the game at the moment. For example, playing Tic-Tac-Toe, the computer makes a move that is unknown in advance, and the user must enter the coordinates of an empty cell that is also unknown in advance, especially if you are close to the end of the game.

Also, the approach to testing the whole output where this output is presented as one big string is very error-prone. The user can write a program in such a way that it will be difficult to divide it into logical parts to be tested.

These two concerns led to the creation of a new method in program testing called **dynamic testing**.

Dynamic testing has some benefits over tests with static input:
1) You are able to test small parts of the output compared to checking the whole output. Parsing whole output to determine if the program written correctly may be more error-prone rather than parsing small pieces of the output.
2) Some programs aren't testable with static input because the input may be dependent on the previous output (for example, Tic-Tac-Toe game).

There are 2 dynamic testing approaches now, **dynamic input** and **dynamic method**. The second is a more developed version of the first, but it is available only for Java library, and for Python library is not yet implemented.

### Dynamic input

This approach is deprecated to use in the Java library and recommended to use in the Python library.

Dynamic input is based on a set of dynamic functions that are called in the process of user program execution. When the user program asks for input and there is no input left, the next dynamic function is called to which the output the program has printed from the previous dynamic function call is passed.

To add a dynamic function to the set in Java you need to call `.addInput(..)` which takes a function that takes a `String` (it's user's program output so far printed) and in Python, you need to pass a list of dynamic functions as the `stdin` parameter. 

A dynamic function may:
- Return a `String`, which is considered to be the next input to be passed to the user's program.
- Return a `CheckResult` object. In this case, the execution of the user's program immediately stops, and the result of this test is determined by this object.
- Throw a `TestPassed` or a `WrongAnswer` exception. In this case, the execution of the user's program also immediately stops, and the result of this test is determined by this exception.

By default, dynamic functions can be executed only once, but if you want them to be triggered multiple times, you can pass a number along with the function. In case you pass a negative number, the function will be executed infinitely. Instead of a function, you can also pass a `String`, it's a shortcut to a function that always returns this string as the next input.

Examples of defining dynamic functions
Java
```java
new TestCase<String>()
    .addInput("input1")                    // Just returns "input1" as the next input once
    .addInput(12, "input2")                // Just returns "input2" as the next input 12 times
    .addInput(output -> {                  // Returns "input3" in case user's program printed "hello" before requesting this input
        if (!output.toLowerCase().trim().contains("hello")) {
            return CheckResult.wrong("Greet the user!");
        }
        return "input3";
    })
    .addInput(5, out -> out + "input4")    // Returns 'out + "input4"' 5 times
    .addInput(String::toLowerCase)         // Returns out.toLowerCase() once
    .addInput(-1, this::testFunc);         // Returns this.testFunc(out) infinitely (the following dynamic functions will never be executed)
```

Python
```python
TestCase(
    stdin=[
        "input1",                          # Just returns "input1" as the next input once
        (12, "func2"),                     # Just returns "input2" as the next input 12 times
        lambda output: \                   # Returns "input3" in case user's program printed "hello" before requesting this input
            CheckResult.wrong("Greet the user!") \
            if "hello" not in output.lower().strip() \
            else "input3",
        (5, lambda out: out + "input4"),  # Returns 'out + "input4"' 5 times
        str.lower,                        # Returns str.lower(out) once (same as out.lower())
        (-1, self.test_func)              # Returns self.testFunc(out) infinitely (the following dynamic functions will never be executed)
    ]
)
```

Let's see a more complex example (see comments for explanations):

User's program in Java
```java
1   class Main {
2       public static void main(String[] args) {
3           // some code that print something
4   
5           Scanner scanner = new Scanner(System.in);
6           int num = scanner.nextInt();
7   
8           // some code that process input and print something
9   
10          String line = scanner.nextLine();
11
12          // some code that process input and print something
13          // ...
14      }
15  }
```


Test in Java
```java
import org.hyperskill.hstest.exception.outcomes.TestPassed;
import org.hyperskill.hstest.exception.outcomes.WrongAnswer;
import org.hyperskill.hstest.stage.StageTest;
import org.hyperskill.hstest.testcase.CheckResult;
import org.hyperskill.hstest.testcase.TestCase;

import java.util.Arrays;
import java.util.List;

public class TestUserProgram extends StageTest<String> {

    public TestUserProgram() {
        super(Main.class);
    }

    @Override
    public List<TestCase<String>> generate() {
        return Arrays.asList(
            new TestCase<String>()
                .addInput(output -> {
                    // This output is from the start of the program
                    // execution till the first input (lines 3, 4, 5)
                    output = output.toLowerCase();

                    if (!output.contains("hello")) {
                        // You can return CheckResult object and
                        // the execution will stop immediately
                        return CheckResult.wrong(
                            "Your program should greet the user " +
                                "with the word \"Hello\"");
                    }

                    if (!output.contains("input")) {
                        // You can throw WrongAnswer error here also,
                        // like in the 'check' method
                        throw new WrongAnswer(
                            "Your program should ask the user " +
                                "to print something (output the word \"input\")");
                    }

                    // If you want to continue to execute the user's program
                    // you should return an input as a string.
                    // You can return multiple lines, in this case
                    // the next dynamic input function will be invoked only when
                    // all the lines will be consumed by the user's program
                    // and additional input will be requested.
                    return "42";
                })
                .addInput(output -> {
                    // This output is from the first input input
                    // till the second input (lines 6, 7, 8, 9)
                    output = output.toLowerCase();

                    if (output.contains("42")) {
                        // You may also want to stop execution but indicate
                        // that the user's program is correct on this test
                        return CheckResult.correct();
                    }

                    if (output.contains("4+2")) {
                        // You can throw TestPassed error here also,
                        // like in the 'check' method to indicate
                        // that the user's program is correct on this test
                        throw new TestPassed();
                    }

                    return "line1\nline2";
                })
        );
    }

    @Override
    public CheckResult check(String reply, String attach) {
        // If no CheckResult object was returned or no error was thrown
        // from every invoked dynamic input function then 'check'
        // method is still invoked. "reply" variable contains all the output
        // the user's program printed.
        if (reply.trim().split("\n").length != 4) {
            return CheckResult.wrong("Your program should print exactly 4 lines");
        }
        return CheckResult.correct();
    }
}
```

User's program in Python:
```python
1   # some code that print something
2   
3   num = int(input())
4   
5   # some code that process input and print something
6   
7   line = input()
8   
9   # some code that process input and print something
10  # ...
```

Test in Python:
```python
from hstest.check_result import CheckResult
from hstest.stage_test import StageTest
from hstest.test_case import TestCase


class TestUserProgram(StageTest):

    def generate(self) -> List[TestCase]:
        return [
            TestCase(stdin=[self.func1, self.func2])
        ]

    def func1(self, output):
        # This output is from the start of the program
        # execution till the first input (lines 1, 2)
        output = output.lower()

        if "hello" not in output:
            # You can return CheckResult object and
            # the execution will stop immediately
            return CheckResult.wrong(
                "Your program should greet the user " +
                "with the word \"Hello\"")
        
        if "input" not in output:
            # You can raise WrongAnswer exception here also,
            # like in the 'check' method 
            # (will be possible after 3.0 release)
            raise WrongAnswer(
                 "Your program should ask the user " +
                 "to print something (output the word \"input\")")

        # If you want to continue to execute the user's program
        # you should return an input as a string.
        # You can return multiple lines, in this case
        # the next dynamic input function will be invoked only when
        # all the lines will be consumed by the user's program
        # and additional input will be requested.
        return "42"

    def func2(self, output):
        # This output is from the first input input
        # till the second input (lines 3, 4, 5, 6)
        output = output.lower()

        if '42' in output:
            # You may also want to stop execution but indicate
            # that the user's program is correct on this test
            return CheckResult.correct()

        if '4+2' in output:
            # You can raise TestPassed exception here also
            # like in the 'check' method to indicate
            # that the user's program is correct on this test
            # (will be possible after 3.0 release)
            raise TestPassed()

        return "line1\nline2"

    def check(self, reply: str, attach: Any) -> CheckResult:
        # If no CheckResult object was returned or no exception was raised
        # from every invoked dynamic input function then 'check'
        # method is still invoked. "reply" variable contains all the output
        # the user's program printed.

        if len(reply.strip().split()) != 4:
            return return CheckResult.wrong(
                "Your program should print exactly 4 lines")

        return CheckResult.correct()

if __name__ == '__main__':
    TestUserProgram('user.program').run_tests()
```

### Dynamic method

This approach is recommended for testing with the Java library, but not yet implemented in the Python library.

Compared to dynamic functions, dynamic method is more convenient for testing programs. Instead of a lot of dynamic functions, you can perform all the testing inside a single method. 

The most important class in such testing is `TestedProgram`. You need to pass a class to it, the main method of which you want to run, and then call the `.start()` method. The user program will be executed until the first input and will return the output. Next, you need to use the `.execute(input)` method to continue executing the user program by passing the necessary input. This method will also return output when the user program requests additional input. Let's look at the example, it's similar to the one above, so you can observe similarities:

```java
import org.hyperskill.hstest.exception.outcomes.TestPassed;
import org.hyperskill.hstest.exception.outcomes.WrongAnswer;
import org.hyperskill.hstest.stage.StageTest;
import org.hyperskill.hstest.testcase.CheckResult;
import org.hyperskill.hstest.testcase.TestCase;
import org.hyperskill.hstest.testing.TestedProgram;

import java.util.Arrays;
import java.util.List;

public class TestUserProgram extends StageTest<String> {
    @Override
    public List<TestCase<String>> generate() {
        return Arrays.asList(
            new TestCase<String>()
                .setDynamicTesting(() -> {
                    TestedProgram main = new TestedProgram(Main.class);

                    // You can pass command-line args here as parameters
                    // This output is from the start of the program
                    // execution till the first input (lines 3, 4, 5)
                    String output = main.start().toLowerCase();

                    if (!output.contains("hello")) {
                        // You can return CheckResult object and
                        // the execution will stop immediately
                        return CheckResult.wrong(
                            "Your program should greet the user " +
                                "with the word \"Hello\"");
                    }

                    if (!output.contains("input")) {
                        // You can throw WrongAnswer error here also,
                        // like in the 'check' method
                        throw new WrongAnswer(
                            "Your program should ask the user " +
                                "to print something (output the word \"input\")");
                    }

                    // If you want to continue to execute the user's program
                    // you should invoke 'execute' method and pass input as a string.
                    // You can pass multiple lines, in this case
                    // execution of this method continues only when
                    // all the lines will be consumed by the user's program
                    // and additional input will be requested.
                    String output2 = main.execute("42");

                    // This output is from the first input input
                    // till the second input (lines 6, 7, 8, 9)
                    output2 = output2.toLowerCase();


                    if (output2.contains("42")) {
                        // You may also want to stop execution but indicate
                        // that the user's program is correct on this test
                        return CheckResult.correct();
                    }

                    if (output2.contains("4+2")) {
                        // You can throw TestPassed error here also,
                        // like in the 'check' method to indicate
                        // that the user's program is correct on this test
                        throw new TestPassed();
                    }

                    String output3 = main.execute("line1\nline2");

                    // Now you can test all the output here and not in 'check' method
                    // usually, checking all the output parts is enough, but to fully
                    // simulate previous example you can write the following code:
                    String reply = output + output2 + output3;
                    if (reply.trim().split("\n").length != 4) {
                        return CheckResult.wrong("Your program should print exactly 4 lines");
                    }

                    if (false) {
                        // You can force to additionally invoke 'check' method
                        // and test all the output there by returning null in this method
                        // but usually, it's not needed at all since
                        // you can fully check all the output parts in this method
                        return null;
                    }
                    
                    // You can check whether the main method is finished or not
                    // Don't worry if you are feel you need to call this method
                    // It's automatically checked in every "execute" call 
                    // and also after finishing this dynamic method
                    if (!main.isFinished()) {
                        return CheckResult.wrong(
                            "Your program should not request more, than 3 lines.");
                    }
                    
                    return CheckResult.correct();
                })
        );
    }
}
```

If you do not need to use a time limit or additional files, you can notice that one `TestCase` object has a lot of redundant additional code and only one lambda function. Such cases can be simplified by using the `@DynamicTestingMethod` annotation. The code inside the method will remain absolutely the same as inside the lambda function. Look at the example below:

```java
import org.hyperskill.hstest.dynamic.input.DynamicTestingMethod;
import org.hyperskill.hstest.stage.StageTest;
import org.hyperskill.hstest.testcase.CheckResult;
import org.hyperskill.hstest.testing.TestedProgram;

public class TestUserProgram extends StageTest<String> {
    @DynamicTestingMethod
    CheckResult test() {
        // exactly the same as in the lambda function
        return CheckResult.correct();
    }

    // Other examples:

    @DynamicTestingMethod
    CheckResult test2() {
        // you can use multiple methods marked with this
        // annotation, but the execution order is not guaranteed
        // to be from top to bottom, keep it in mind.

        // Dynamic testing methods are sorted alphabetically by their method name.
        // with a slight improvement that numbers at the end compared as numbers
        // so "test2" will execute earlier than "test10"

        return CheckResult.correct();
    }

    @DynamicTestingMethod
    CheckResult test3() {
        TestedProgram main = new TestedProgram(Main.class);
        main.start();

        Random r = new Random();

        // a big advantage of this approach that you can use 
        // loops with an undetermined number of iterations.
        int tries = 0;
        while (true) {
            // test tries to guess a number from 0 to 9
            String output = main.execute("" + tries);
            if (output.contains("you guessed")) {
                break;
            }
            tries++;

            // but keep in mind that the user can mess up
            // and stuck in a guessing loop infinitely
            if (tries == 10) {
                return CheckResult.wrong(
                    "Test tried all the possible numbers but 
                    didn't guess the number");
            }
        }

        // another advantage is that you can use different number
        // of executions in different branches (this is impossible 
        // to simulate using dynamic input functions)
        if (true) {
            main.execute("");
            main.execute("");
        } else {
            main.execute("");
        }

        return CheckResult.correct();
    }

    @DynamicTestingMethod
    CheckResult test3() {
        // You can also test several programs simultaneously
        // for example, it can be server and couple of clients
        TestedProgram server = new TestedProgram(Server.class);
        TestedProgram client1 = new TestedProgram(Client.class);
        TestedProgram client2 = new TestedProgram(Client.class);

        // Since server should actually listen for clients 
        // and not request for an input you can launch it
        // in the background
        server.startInBackground();

        // Clients will start in a blocking way meaning
        // only one of them will execute its code at a time 
        // one after another and inside this method in between
        client1.start();
        client2.start();

        // Let's say clients can login to the server using login
        String out = client1.execute("login admin");
        if (!out.trim().equals("Enter password:")) {
            // All the clients and server will be automatically
            // shut down after exiting this method
            return CheckResult.wrong(
                "Can't see if client requested the password");
        }

        client1.execute("qwerty");
        if (!out.toLowerCase().contains("wrong password")) {
            return CheckResult.wrong(
                "\"qwerty\" is wrong password for the admin");
        }

        client1.execute("f7ryaeuhd87");

        client2.execute("login super_nick");
        client2.execute("qwerty");

        // ...

        return CheckResult.correct();
    }
}
```
