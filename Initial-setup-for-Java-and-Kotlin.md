### Languages

At the moment, the test library is available in two languages - Java and Python. The Java test library can test projects both Java, Kotlin, Scala while the Python test library can test projects written in Python.

### Java, Kotlin, Scala

To build a project, we use `gralde`. You need to use Gradle version 5 or newer (for Java 13, 14, 15 you should use Gradle 6.3+) and at least Java 8. A typical project with several stages with Java/Kotlin/Scala tests looks like this:

```
Idea_project_folder
    .idea
        --Idea internal files--
    build.gradle
    settings.gradle
    Project_name
    |   stage1
    |   |   src
    |   |   |   user_package
    |   |   |       --user files--
    |   |   test
    |   |       --test files--
    |   stage2
    |   |   src
    |   |   |   user_package
    |   |   |       --user files--
    |   |   test
    |   |       --test files--
    |   ...
    |   stageN
    |   |   src
    |   |   |   user_package
    |   |   |       --user files--
    |   |   test
    |   |       --test files--
```

As you can see, the project is divided into stages. Each stage is a separate Gradle submodule and does not overlap with other stages in any way. The `user_package` package is intended for the user to write his code to the project. The `test` folder is intended for writing tests to the project stage.

So, the initial setup for writing tests for a Java/Kotlin/Scala project is as follows (let's say you're writing tests for the Tic-Tac-Toe project):

```
Idea_project
    build.gradle
    settings.gradle
    Tic-Tac-Toe
    |   stage1
    |   |   src
    |   |   |   tictactoe
    |   |   |       Main.java / Main.kt / Main.scala
    |   |   test
    |   |       TicTacToeTest.java
```

The file `Main.*` can contain some initial code for the student. He'll see it the first time he opens the project. Usually, this file looks like this for a student when opening a project for the first time:

Main.java:
```java
package tictactoe;

public class Main {
    public static void main(String[] args) {
        System.out.println("Hello World!");
    }
}
```

Main.kt
```kotlin
package tictactoe

fun main() {
    println("Hello World!")
}
```

Main.scala
```scala
package tictactoe

object Main extends App {
    println("Hello, World!")
}
```

But you **will need to implement** the project stage in this file. Since you will need to check whether your tests work or not.

Below is an initial example of the `TicTacToeTest.java` file:

```java
import org.hyperskill.hstest.stage.StageTest;
import org.hyperskill.hstest.testcase.CheckResult;
import org.hyperskill.hstest.testcase.TestCase;
import tictactoe.Main;

import java.util.List;

public class TicTacToeTest extends StageTest {
    public TicTacToeTest() {
        super(Main.class);
    }

    @Override
    public List<TestCase> generate() {
        return List.of(
            new TestCase()
        );
    }

    @Override
    public CheckResult check(String reply, Object attach) {
        return CheckResult.correct();
    }
}
```

Java, Kotlin, Scala projects can be tested using tests written in Java.

If you want to write tests in Kotlin (only for Kotlin projects!) you can do the following workaround:

Create an abstract class in Java:
```Java
import org.hyperskill.hstest.stage.StageTest;
import tictactoe.MainKt;

public abstract class KotlinTest extends StageTest {
    public KotlinTest() {
        super(MainKt.class);
    }
}
```
And extend this class in Kotlin:
```kotlin
import org.hyperskill.hstest.testcase.CheckResult
import org.hyperskill.hstest.testcase.TestCase


class TicTacToeTest: KotlinTest() {
    override fun generate(): List<TestCase<Any>> {
        return listOf(TestCase())
    }

    override fun check(reply: String, attach: Any): CheckResult {
        return CheckResult.correct();
    }
}
```

Scala tests are not supported, you should write tests in Java to test Scala program.

Below are the `build.gradle` and `settings.gradle` files that you can use.

build.gradle for Java projects:
```groovy
buildscript {
    repositories {
        mavenCentral()
    }
}

subprojects {
    apply plugin: 'application'
    apply plugin: 'java'

    sourceCompatibility = 11

    repositories {
        mavenCentral()
        maven { url "https://jitpack.io" }
    }

    dependencies {
        testImplementation 'com.github.hyperskill:hs-test:release-SNAPSHOT'
    }

    configurations.all {
        resolutionStrategy.cacheChangingModulesFor 0, 'seconds'
    }

    sourceSets {
        main.java.srcDir 'src'
        test.java.srcDir 'test'
    }

    test {
        systemProperty "file.encoding", "utf-8"
    }

    compileJava.options.encoding = 'utf-8'
    tasks.withType(JavaCompile) {
        options.encoding = 'utf-8'
    }
}

wrapper {
    gradleVersion = '6.6.1'
}
```

build.gradle for Kotlin projects
```groovy
buildscript {
    repositories {
        mavenCentral()
    }
    dependencies {
        classpath "org.jetbrains.kotlin:kotlin-gradle-plugin:1.4.10"
    }
}

subprojects {
    apply plugin: 'application'
    apply plugin: 'java'
    apply plugin: "kotlin"

    sourceCompatibility = 1.8

    repositories {
        mavenCentral()
        maven { url "https://jitpack.io" }
    }

    dependencies {
        compile "org.jetbrains.kotlin:kotlin-stdlib-jdk8"
        implementation "org.jetbrains.kotlin:kotlin-reflect:1.4.10"
        testImplementation 'com.github.hyperskill:hs-test:release-SNAPSHOT'
    }

    configurations.all {
        resolutionStrategy.cacheChangingModulesFor 0, 'seconds'
    }

    sourceSets {
        main.java.srcDir 'src'
        test.java.srcDir 'test'
    }

    test {
        systemProperty "file.encoding", "utf-8"
    }

    compileJava.options.encoding = 'utf-8'
    tasks.withType(JavaCompile) {
        options.encoding = 'utf-8'
    }
}

wrapper {
    gradleVersion = '6.6.1'
}
```

build.gradle for Scala projects
```groovy
buildscript {
    repositories {
        mavenCentral()
    }
}

subprojects {
    apply plugin: 'application'
    apply plugin: 'scala'
    apply plugin: 'java'

    repositories {
        mavenCentral()
        maven { url "https://jitpack.io" }
    }

    dependencies {
        implementation 'org.scala-lang:scala-library:2.12.7'
        testImplementation 'com.github.hyperskill:hs-test:release-SNAPSHOT'
    }

    configurations.all {
        resolutionStrategy.cacheChangingModulesFor 0, 'seconds'
    }

    sourceSets {
        main.java.srcDir 'src'
        main.scala.srcDir 'src'
        test.java.srcDir 'test'
        test.scala.srcDir 'test'
    }

    test {
        systemProperty "file.encoding", "utf-8"
    }

    compileJava.options.encoding = 'utf-8'
    tasks.withType(JavaCompile) {
        options.encoding = 'utf-8'
        sourceCompatibility = 11
    }
    tasks.withType(ScalaCompile) {
        sourceCompatibility = 1.8
        targetCompatibility = 1.8
    }
}

wrapper {
    gradleVersion = '6.6.1'
}
```

settings.gradle:
```groovy
static String sanitizeName(String name) {
    return name.replaceAll("[ /\\\\:<>\"?*|]", "_")
}

rootProject.projectDir.eachDirRecurse {
    if (!isTaskDir(it) || it.path.contains(".idea")) {
        return
    }
    def taskRelativePath = rootDir.toPath().relativize(it.toPath())
    def parts = []
    for (name in taskRelativePath) {
        parts.add(sanitizeName(name.toString()))
    }
    def moduleName =  parts.join("-")
    include "$moduleName"
    project(":$moduleName").projectDir = it
}

def isTaskDir(File dir) {
    return new File(dir, "src").exists()
}
```

Notice dependency `testImplementation 'com.github.hyperskill:hs-test:release-SNAPSHOT'` - it's this `hs-test` library. Dependency points to the latest commit of the `release` branch so the users .

### Creating project in EduTools

You are not limited to using the EduTools plugin when creating tests for a project (you can just create a regular IntelliJ IDEA project), but with the EduTools plugin, it may be more convenient.

To create a project with the EduTools plugin, you need to [download IntelliJ IDEA Edu](https://www.jetbrains.com/education/download/). This version already contains the installed version of the EduTools plugin. If you already have a regular installation of IntelliJ IDEA installed, you can download the plugin from Marketplace.

<img src="https://sun9-21.userapi.com/YkKocXROsdPXSg6m_ICbwcpt-vOXo8MawXkcuA/qg40Xftw0_o.jpg" width="700">

To create a project, you need to click `File -> Learn and Teach -> Create New Hyperskill Course`

<img src="https://sun9-21.userapi.com/y2WKOdX8HEzS_rhShycJTFaskatv2tFAqlPXCg/bMw4FJ5EeWo.jpg" width="400">

Set the title and click `Create`. It does not matter if you choose `Java` or `Kotlin` since you'll later change `build.gradle` file to use both languages.

<img src="https://sun9-19.userapi.com/AA7_2Bmz_800sCvyhfGNXtCp_Kbv4cvja656oQ/1ChsiFWJA_4.jpg" width="700">

This is how your project should look like for now. Please, don't touch `.yaml` files - they are internal for the EduTools plugin.

<img src="https://sun9-56.userapi.com/UCNiyB-Kp65mqsKEAkAdTIeYlQ161ii5eFIT6Q/ZIPDiZuNPgQ.jpg" width="700">

Next, you need to delete `lesson1`. You should end up with a single file `build.gradle`. Replace the contents of this file with what was given above.

Then, you should create a so-called `Framework Lesson` and give it a name like a project name. For this, you need to create a new `Lesson` and choose `Framework lesson` in the dialog.

<img src="https://sun9-24.userapi.com/V9t3R-PM7PYU4W-r93EhmzKIJE9qbdu9qkT8Qg/DxqCOmw36cU.jpg" width="700">

<img src="https://sun9-70.userapi.com/BerInQ_jGA5iXondCMTu70Oov6_O20BEEPWOcg/tFOxhetbsS0.jpg" width="700">

Then, you should create a new `Task` inside this `Framework Lesson` and give it the name `stage1`. The task type should be `Edu`.

<img src="https://sun9-8.userapi.com/s_TbYdiZcY328cWjIf6RBG9boAZ5l0EBmlcowQ/EF8rHr5khEc.jpg" width="700">

<img src="https://sun9-59.userapi.com/3UOTMsj40WQO2CZWG6aCEQbLaY2d_j2pKdqCjA/Gjzc8g4kfLs.jpg" width="700">

Then remove `src/Task.java` and `test/Tests.java`, create package `src/tictactoe`, create file `src/tictactoe/Main.java`, create file `test/TicTacToeTest.java` replace the contents of these files with what was provided above. Notice, that you need to name folder and file appropriately your project theme, don't stick to Tic-Tac-Toe. This is just an example. You should end up with this configuration:

<img src="https://sun9-52.userapi.com/Agz7fzK4_cUJm1Pb7_hNxYysxSlkXRO1SeHTew/AzcFUP5IeBM.jpg" width="400">

To create tests for the second stage, click on `Framework Lesson` named `Tic-Tac-Toe` and add a new `Task`. Name it `stage2`. Your result should look like the following:

<img src="https://sun9-36.userapi.com/yQvcSJRPFwOjytXfrvVLq6-vqdBRDdihQBphzg/9j-8WYC7emM.jpg" width="400">

You created an initial setup and ready to write tests!
