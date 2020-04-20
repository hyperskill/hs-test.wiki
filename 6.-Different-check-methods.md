### In brief

So far, we've discussed tests that contain a single check method. But other useful options are also possible:

1) Test cases without `check` method
2) Test cases with different `check` methods

### Test cases without `check` method

Sometimes test cases do not require a complex check method. For example, when the program output should be checked exactly. In this case, this method will always look like this:

Java
```java
CheckResult check(String reply, String expected) {
    boolean isCorrect = reply.trim().equals(expected.trim());
    return new CheckResult(isCorrect, feedback);
}
```

Python
```python
def check(self, reply: str, expected: str):
    is_correct = reply.strip() == expected.strip()
    return CheckResult(is_correct, self.feedback)
```

Therefore, there is a class `SimpleTestCase`. The constructor of this class accepts two arguments - input data and expected output data.

Let's look at an example of tests for a program that should sum up all the numbers that go into the standard input.

Java
```java
import sum.Main;
import org.hyperskill.hstest.stage.StageTest;
import org.hyperskill.hstest.testcase.SimpleTestCase;
import org.hyperskill.hstest.testcase.TestCase;

import java.util.List;

public class SumTest extends StageTest {
    public SumTest() {
        super(Main.class);
    }

    @Override
    public List<TestCase> generate() {
        return List.of(
            new SimpleTestCase("2 3", "5"),
            new SimpleTestCase("1 2 3 4", "10"),
            new SimpleTestCase("7", "7"),
            new SimpleTestCase("0\n1 2", "3")
        );
    }
}
```

Python
```python
from hstest.check_result import CheckResult
from hstest.stage_test import StageTest
from hstest.test_case import TestCase, SimpleTestCase


class SumTest(StageTest):
    def generate(self):
        return [
            SimpleTestCase(stdin="2 3", stdout="5", feedback=''),
            SimpleTestCase(stdin="1 2 3 4", stdout="10", feedback=''),
            SimpleTestCase(stdin="7", stdout="7", feedback=''),
            SimpleTestCase(stdin="0\n1 2", stdout="3", feedback='')
        ]


if __name__ == '__main__':
    SumTest('sum.main').run_tests()
```

Here you can see that with the help of the `SimpleTestCase` class you do not have to write the `check` method yourself. One of the student's approaches to this task may look like this:

```java
...
public static void main(String[] args) {
    Scanner scanner = new Scanner(System.in);
    String[] integers = scanner.nextLine().split(" ");
    int sum = 0;
    for (String num : integers) {
        sum += Integer.parseInt(num);
    }
    System.out.println(sum);
}
...
```

```python
print(sum(map(int, input().split())))
```

And after the checking the student gets: `Wrong answer in test #4` and doesn't understand what is wrong with the solution. In fact, the solution expects all numbers to be in the first line, although the task says about all the numbers to be input, including the other lines. To do this, you can set a special feedback, which will appear next to the `Wrong answer in test #4`, so that the student can understand where the program error is. An updated, more correct example of the tests can be seen below:

```java
import sum.Main;
import org.hyperskill.hstest.stage.StageTest;
import org.hyperskill.hstest.testcase.SimpleTestCase;
import org.hyperskill.hstest.testcase.TestCase;

import java.util.List;

public class SumTest extends StageTest {
    public SumTest() {
        super(Main.class);
    }

    @Override
    public List<TestCase> generate() {
        return List.of(
            new SimpleTestCase("2 3", "5")
                .setFeedback("The numbers were: 2 3"),

            new SimpleTestCase("1 2 3 4", "10")
                .setFeedback("There are 4 numbers in the input"),

            new SimpleTestCase("7", "7")
                .setFeedback("Input may contain a single number, isn\'t it?"),

            new SimpleTestCase("0\n1 2", "3")
                .setFeedback("Numbers in this test appear in multiple lines")
        );
    }
}
```

Python
```python
from hstest.check_result import CheckResult
from hstest.stage_test import StageTest
from hstest.test_case import TestCase, SimpleTestCase


class SumTest(StageTest):
    def generate(self):
        return [
            SimpleTestCase(
                stdin="2 3", stdout="5", 
                feedback='The numbers were: 2 3'),

            SimpleTestCase(
                stdin="1 2 3 4", stdout="10", 
                feedback='There are 4 numbers in the input'),

            SimpleTestCase(
                stdin="7", stdout="7", 
                feedback='Input may contain a single number, isn\'t it?'),

            SimpleTestCase(
                stdin="0\n1 2", stdout="3", 
                feedback='Numbers in this test appear in multiple lines')
        ]


if __name__ == '__main__':
    SumTest('sum.main').run_tests()
```

You can mix tests that do not require a check method and regular tests. For normal tests, you also need to override the `check` method. In the example below, the check method is called only in the fifth test, the first four tests are tested as in the example above. Suppose the task says that if there are no numbers in the standard input, you should output an error message containing the word `error`. 

Java
```java
import sum.Main;
import org.hyperskill.hstest.stage.StageTest;
import org.hyperskill.hstest.testcase.CheckResult;
import org.hyperskill.hstest.testcase.SimpleTestCase;
import org.hyperskill.hstest.testcase.TestCase;

import java.util.List;

public class SumTest extends StageTest {
    public SumTest() {
        super(Main.class);
    }

    @Override
    public List<TestCase> generate() {
        return List.of(
            new SimpleTestCase("2 3\n", "5")
                .setFeedback("The numbers was: 2 3"),

            new SimpleTestCase("1 2 3 4", "10")
                .setFeedback("There are 5 numbers in the output"),

            new SimpleTestCase("7", "7")
                .setFeedback("There may be a single number, isn't it?"),

            new SimpleTestCase("0\n1 2", "3")
                .setFeedback("Numbers in this test appear in multiple lines"),

            new SimpleTestCase("1 -1", "0")
                .setFeedback("Sum of numbers in this test equals to 0"),

            new TestCase()
        );
    }

    @Override
    public CheckResult check(String reply, Object clue) {
        if (reply.toLowerCase().contains("error")) {
            return CheckResult.correct();
        }
        return CheckResult.wrong(
            "If there are no numbers in the standard input " +
                "you should print an error message");
    }
}
```

Python
```python
from hstest.check_result import CheckResult
from hstest.stage_test import StageTest
from hstest.test_case import TestCase, SimpleTestCase


class SumTest(StageTest):
    def generate(self):
        return [
            SimpleTestCase(
                stdin="2 3", stdout="5", 
                feedback='The numbers were: 2 3'),

            SimpleTestCase(
                stdin="1 2 3 4", stdout="10", 
                feedback='There are 4 numbers in the input'),

            SimpleTestCase(
                stdin="7", stdout="7", 
                feedback='Input may contain a single number, isn\'t it?'),

            SimpleTestCase(
                stdin="0\n1 2", stdout="3", 
                feedback='Numbers in this test appear in multiple lines'),

            TestCase()
        ]
    
    def check(self, reply, attach):
        if 'error' in reply.lower():
            return CheckResult.correct()
        return CheckResult.wrong(
            'If there are no numbers in the standard input ' +
            'you should print an error message'
        )


if __name__ == '__main__':
    SumTest('sum.main').run_tests()
```

The correct solution for these tests is presented below:

Java
```java
...
public static void main(String[] args) {
    Scanner scanner = new Scanner(System.in);

    int sum = 0;
    boolean hasNumbers = false;
    while (scanner.hasNextInt()) {
        sum += scanner.nextInt();
        hasNumbers = true;
    }

    if (!hasNumbers) {
        System.out.println("error");
    } else {
        System.out.println(sum);
    }
}
...
```

### Test cases with different `check` methods

Testing by check method is launched by default for test cases. But you can redefine this behavior by providing the test case with your own verification method. Thus, some test cases may check the student's solution using one method, while others may check the student's solution using another test method.

To change the standard check method, you need to call the `setCheckFunc` method and pass another method. This can be seen in the example below. Let's imagine that you need to write tests for a program that adds two numbers if the numbers are input, otherwise it will concatenate two lines. In the example below, the first two test cases are tested using the `checkIntegerSum` method; the next three test cases are tested using the `checkStringConcat` method.

Java
```java
import sum.Main;
import org.hyperskill.hstest.stage.StageTest;
import org.hyperskill.hstest.testcase.CheckResult;
import org.hyperskill.hstest.testcase.TestCase;

import java.util.List;

public class SumTest extends StageTest<String> {
    public SumTest() {
        super(Main.class);
    }

    @Override
    public List<TestCase<String>> generate() {
        List<TestCase<String>> tests = List.of(
            new TestCase<String>()
                .setCheckFunc(this::checkIntegerSum)
                .setAttach("12\n34"),

            new TestCase<String>()
                .setCheckFunc(this::checkIntegerSum)
                .setAttach("43\n23"),

            new TestCase<String>()
                .setCheckFunc(this::checkStringConcat)
                .setAttach("qw\ner"),

            new TestCase<String>()
                .setCheckFunc(this::checkStringConcat)
                .setAttach("12\new"),

            new TestCase<String>()
                .setCheckFunc(this::checkStringConcat)
                .setAttach("qw\n12")
        );

        for (TestCase<String> testCase : tests) {
            testCase.setInput(testCase.getAttach());
        }

        return tests;
    }

    private CheckResult checkIntegerSum(String reply, String attach) {

        String[] ints = attach.split("\n");

        int first = Integer.parseInt(ints[0]);
        int second = Integer.parseInt(ints[1]);

        int replied;

        try {
             replied = Integer.parseInt(reply.trim());
        } catch (NumberFormatException ex) {
            return CheckResult.wrong(
                "Your program didn't output a number!"
            );
        }

        if (first + second != replied) {
            return CheckResult.wrong(
                "You should output a sum of numbers " +
                    "when both numbers is integers"
            );
        }

        return CheckResult.correct();
    }

    private CheckResult checkStringConcat(String reply, String attach) {

        String[] words = attach.split("\n");

        if (!reply.strip().equals(words[0] + words[1])) {
            return CheckResult.wrong(
                "You should output a concatenation of words " +
                    "when at least one of the words in not integer"
            );
        }

        return CheckResult.correct();
    }
}
```

Python
```python
from hstest.check_result import CheckResult
from hstest.stage_test import StageTest
from hstest.test_case import TestCase

class SumTest(StageTest):
    def generate(self):
        return [
            TestCase(
                stdin="12\n34", attach="12\n34",
                check_function=self.check_integer_sum
            ),
            TestCase(
                stdin="43\n23", attach="43\n23",
                check_function=self.check_integer_sum
            ),
            TestCase(
                stdin="qw\ner", attach="qw\ner",
                check_function=self.check_string_concat
            ),
            TestCase(
                stdin="12\new", attach="12\new",
                check_function=self.check_string_concat
            ),
            TestCase(
                stdin="qw\n12", attach="qw\n12",
                check_function=self.check_string_concat
            ),
        ]

    def check_integer_sum(self, reply: str, attach):
        first, second = map(int, attach.split())

        try:
            replied = int(reply.strip())
        except ValueError:
            return CheckResult.wrong(
                "Your program didn't output a number!"
            )
        
        if first + second != replied:
            return CheckResult.wrong(
                "You should output a sum of numbers " +
                    "when both numbers is integers"
            )

        return CheckResult.correct()

    def check_string_concat(self, reply: str, attach):
        words = attach.split()

        if reply.strip() != words[0] + words[1]:
            return CheckResult.wrong(
                "You should output a concatenation of words " +
                "when at least one of the words in not integer"
            )

        return CheckResult.correct()
```


The correct solution for these tests is presented below:

```java
...
public static void main(String[] args) {
    Scanner scanner = new Scanner(System.in);

    String word1 = scanner.next();
    String word2 = scanner.next();

    try {
        int num1 = Integer.parseInt(word1);
        int num2 = Integer.parseInt(word2);
        System.out.println(num1 + num2);
    } catch (NumberFormatException ex) {
        System.out.println(word1 + word2);
    }
}
...
```