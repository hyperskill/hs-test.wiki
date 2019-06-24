### In brief

In our Java testing library there is a possibility to test GUI applications based on Swing library. Testing of GUI applications written in Python is not yet supported.

All examples are given from `Text Editor` project.

### Swing tests

The process for testing Swing applications is as follows:

1. Create an object (that extends JFrame) in the constructor of test class.
2. Generate tests. Note that each test case should test different aspects of a program. You will see further on how to organize the code for this purpose.
3. Testing. The tests test the same object created in the constructor. So, it's important to note that the next test case will start with the object state where the previous test case ended. For example, if the 8th test opens a dialog box and checks that it has been opened and ends, the 9th test will start when the dialog box is already open. Or 4th test writes something in the text field then 5th test starts with this text field already being filled. This should be kept in mind.

### Create an object

The object to be tested should be the main window of the application. For example, for the next student program:

```java
package editor;

import javax.swing.*;

public class TextEditor extends JFrame {
    public TextEditor() {
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setSize(300, 300);
        setVisible(true);
        setLayout(null);
    }
}
```

The constructor of the test class should look as follows:

```java
import editor.TextEditor;
import org.hyperskill.hstest.v5.stage.SwingTest;
import org.hyperskill.hstest.v5.testcase.CheckResult;
import org.hyperskill.hstest.v5.testcase.TestCase;

public class EditorTest extends SwingTest<Attach> {
    public EditorTest() {
        super(new TextEditor());
    }
}
```

### Checking

First, let's look at the check method. It should be the same in your tests:

```java
@Override
public CheckResult check(String reply, Attach attach) {
    try {
        return new CheckResult(attach.function.get(), attach.feedback);
    } catch (AssertionError ex) {
        return CheckResult.FALSE(attach.feedback);
    }
}
```

And the Attach class should look like this:

```java
import java.util.function.Supplier;

class Attach {
    public Supplier<Boolean> function;
    public String feedback;

    public Attach(String feedback, Supplier<Boolean> function) {
        this.function = function;
        this.feedback = feedback;
    }
}
```

The main reason is that we will store all test actions in the Attach class object and the check method is only needed to start running these actions.

### Generating tests

Testing is mainly based on the [AssertJ library](http://joel-costigliola.github.io/assertj/assertj-swing.html), which can simulate user behavior.

You can access the `FrameFixture` object with the `window` variable and the original `JFrame` object with the `frame` variable. These variables are defined in the `SwingTest` class, so you do not need to create them yourself.

The very first tests should be on title and window visibility. You can copy them into your tests.

```java
@Override
public List<TestCase<Attach>> generate() {
    return List.of(
        new TestCase<Attach>().setAttach(new Attach(
            "Title is empty.",
            () -> frame.getTitle().length() > 0)),

        new TestCase<Attach>().setAttach(new Attach(
            "Window is not visible.",
            () -> frame.isVisible())),
```

The following tests should verify the existence of certain components in the student's program. The step description should specify how to name certain components of the program so that they can be accessed from the tests.

So, a stage description should contain something like this:

```
Due to testing reasons, you need to set name to some components.

Set the names to these components:

- JTextArea component to "TextArea"
- Field which contains filename to "FilenameField"
- Button that saves the file to "SaveButton"
- Button that loads a file to "LoadButton"
- ScrollPane to "ScrollPane"
```

And tests should contain something like this:

```java
...
private JTextComponentFixture textArea;
private JTextComponentFixture filenameField;
private JButtonFixture saveButton;
private JButtonFixture loadButton;
private JScrollPaneFixture scrollPane;
...
// existence tests

new TestCase<Attach>().setAttach(new Attach(
    "There is no text component with name TextArea",
    () -> checkExistence(() -> {
        textArea = window.textBox("TextArea");
        return textArea;
    }))),

new TestCase<Attach>().setAttach(new Attach(
    "There is no text component with name FilenameField",
    () -> checkExistence(() -> {
        filenameField = window.textBox("FilenameField");
        return filenameField;
    }))),

new TestCase<Attach>().setAttach(new Attach(
    "There is no button with name SaveButton",
    () -> checkExistence(() -> {
        saveButton = window.button("SaveButton");
        return saveButton;
    }))),

new TestCase<Attach>().setAttach(new Attach(
    "There is no button with name LoadButton",
    () -> checkExistence(() -> {
        loadButton = window.button("LoadButton");
        return loadButton;
    }))),

new TestCase<Attach>().setAttach(new Attach(
    "There is no scroll component with name ScrollPane",
    () -> checkExistence(() -> {
        scrollPane = window.scrollPane("ScrollPane");
        return scrollPane;
    }))),
...
```

After that, you can use these variables to access the components of the student program and do real tests. You can look at the AssertJ documentation to see what and how you can test in the student program.

For example, below is an example of a test that saves a file, clears the text input field, and then loads the file and compares if it is the same file, and performs this operation on 2 different files.

Note that `requireText` throws `AssertionError` if the check fails. This error is caught in the try block in the `check` method and then the check method returns `CheckResult.FALSE`.

```java
new TestCase<Attach>().setAttach(new Attach(
    "Text should be the same after saving and loading same file",
    () -> {
        String[] texts = {textToSave2, textToSave1};
        String[] files = {filename1, filename2};

        for (int i = 0; i < 2; i++) {

            String text = texts[i];
            String file = files[i];

            filenameField.setText("");
            textArea.setText("");

            filenameField.setText(file);
            textArea.setText(text);

            saveButton.click();

            filenameField.setText("");
            textArea.setText("");

            filenameField.setText(file);
            loadButton.click();

            textArea.requireText(text);
        }

        return true;
    })),
```