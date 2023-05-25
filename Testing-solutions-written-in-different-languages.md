# Table of contents
1. [JVM languages](#jvm-languages)
    1. [Java, Kotlin, Scala](#java-kotlin-scala)
1. [Non-JVM languages](#non-jvm-languages)
    1. [Initial setup](#initial-setup)
    1. [Python](#python)
        1. [Project structure](#python-project-structure)
        1. [Enable code completion](#enable-code-completion-for-python)
        1. [File templates](#python-file-templates)
    1. [Go](#go)
        1. [Project structure](#go-project-structure)
        1. [File templates](#go-file-templates)
    1. [JavaScript](#javascript)
        1. [Project structure](#javascript-project-structure)
        1. [File templates](#javascript-file-templates)
    1. [Bash](#bash)
        1. [Project structure](#bash-project-structure)
        1. [File templates](#bash-file-templates)

The `hs-test` library supports testing solutions written in different languages. Let's discuss how to create them.

# JVM languages

## Java, Kotlin, Scala

The main language for checking solutions with the `hs-test` library is JVM languages. `Java`, `Kotlin` and `Scala` are currently supported among them.

In this case, the project structure and initial templates are described in [file templates](https://github.com/hyperskill/hs-test/wiki/Initial-setup#file-templates) section.

# Non-JVM languages

## Initial setup

When creating a project with a solution intended to be in a non-JVM language, you still need to create the project in JetBrains Academy using `Type: Hyperskill Java`. The contents of `Description` will not be shown anywhere, so don't worry about that.

<img src="https://sun9-19.userapi.com/impg/-5N0cCSqOjcXz3DDX4MxuiJjKIR7sM90bQdvwg/60oSGysNB8Y.jpg?size=1848x1168&quality=96&sign=7cae0542c7909c9e8a511fd5974cb242&type=album" width="700">

The reason you have to choose `Type: Hyperskill Java` is that in this case JetBrains Academy plugin upon clicking `Check` will run Java/Kotlin tests locally (because it knows that it totally can check Java and Kotlin projects locally). The `hs-test` however, will see no files with extension `.java`, `.koltin` or `.scala` and will run other files based on the file extension.

After creating a JetBrains Academy project, you need to change `build.gradle` and `settings.gradle` according to the [tests template](https://github.com/hyperskill/hs-test/wiki/Initial-setup#tests-template) and following sections. This will ensure that Java/Kotlin tests will run correctly.

**Important**: At the moment, it is impossible to open Cogniterra lessons in IDE with tests written in Java/Kotlin and with a solution in non-JVM language. So, do not delete the folder with a project after you have uploaded in to Cogniterra. You should use this folder to apply subsequent changes to the tests and descriptions when you wish to do such changes. If you delete such folder, you will no longer be able to update tests in the project. For the support opening such Cogniterra lessons in JetBrains Academy see issue [EDU-4878](https://youtrack.jetbrains.com/issue/EDU-4878).

## Python

### Python project structure

In case of `Python`, you don't need `src` folder - you can just place one or multiple `.py` files right in the root of the stage. It will be the initial template for the project. You can also create various deeper folders, for example `data` and place some Python files there. They can be imported using standard Python's importing process: `import data.file1`.

If you want to install some additional dependencies that users should be able to use in their solution, you should create `requirements.txt` in the root of the project, in the same folder where `build.gradle` is located. But just remember that with additional dependencies users will not be able to solve the project in a web-interface on Hyperskill.

After creating tests and Python solution, you can test it using the button `Check` in the `Task` section of JetBrains Academy plugin. Additionally, you can open the tests and click on the green triangle to run tests explicitly without JetBrains Academy plugin.

**Note**: To run tests properly, you need the command `python` to be executable in the command line (in your path). `hs-test` will run exactly this command to run the user's solution.

You should end up with the following file project structure:

<img src="https://sun9-10.userapi.com/impg/Jzqyw_10HCZ9qKLhTFVKE9bkj3HJ2hTjNGED_Q/YRA0WPAvhPI.jpg?size=1237x801&quality=96&sign=7c8ae66d47795a741ddea1e17de0a350&type=album" width="700">

### Enable code completion for Python

First time, you will see `No Python interpreter configured for this module` error. For Python code completion to work, do the following steps:

You need to click on `stage1 -> Add Framework Support...`

<img src="https://sun9-34.userapi.com/impg/v_hAmXqnVHf0lAArFOMEfTAKqIWIT3NLsmLGpw/zSnM0e8Q_nE.jpg?size=2098x794&quality=96&sign=70c4d2a86c2da28336e7cc7ec4bb1463&type=album" width="700">

Then click `Python`.

<img src="https://sun9-52.userapi.com/impg/EJ4t0dVZCm8f2XQU1Q5pUECygcZ86aUjM-axKQ/TaqKo0_5ULo.jpg?size=1855x1551&quality=96&sign=43ed5fd292789fc3c8cf8bba48ea71d0&type=album" width="700">

You can choose already existing Python interpreter. However, if you want to use additional dependencies that are described in `requirements.txt` you should create virtual environment. For this, click on `... -> + (Add new SDK) -> Add Python SDK` and create virtual environment.


<img src="https://sun9-38.userapi.com/impg/fUvOOTpi6FtWdNwDvDu3RLVrFuCesViGqk5nDw/VaHcTs8GG2g.jpg?size=2147x1742&quality=96&sign=bc2a67f57cc1d1052ccf54e3e9a3a083&type=album" width="700">


### Python file templates

Usually, the initial template for Python projects is just one line:

```python
print('Hello, Wolrd!')
```

## Go

### Go project structure

In case of `Go`, you don't need `src` folder - you can just place `.go` files right in the root of the stage. It will be the initial template for the project.

After creating tests and Go solution, you can test it using the button `Check` in the `Task` section of JetBrains Academy plugin. Additionally, you can open the tests and click on the green triangle to run tests explicitly without JetBrains Academy plugin.

**Note**: To run tests properly, you need the command `go` to be executable in the command line (in your path). `hs-test` will run exactly this command to run the user's solution.

After that, you should end up with the following file structure:

<img src="https://sun9-86.userapi.com/impg/FyFet6NkUpat1BF7warN69v-v9q16wScJfugGw/Gj2fc1GhigI.jpg?size=1609x803&quality=96&sign=614631bd0a330fd6574e992bed752067&type=album" width="700">

### Go file templates

You can create the initial file with the following content:

```go
package main

func main() {
    // write your code here
}
```

## JavaScript

### JavaScript project structure

In case of `JavaScript`, you don't need `src` folder - you can just place one or multiple `.js` files right in the root of the stage. It will be the initial template for the project.

You should create dependencies file named `package.json` in the root of the project with the following content:
```json
{
  "devDependencies": {
    "sync-input": "https://github.com/hyperskill/sync-input/archive/release.tar.gz"
  }
}
```

The reason for this dependency is that `NodeJS` doesn't have `input()` command like Python or `System.in` like Java, so this dependency adds support for such functionality. There's [separate repository](https://github.com/hyperskill/sync-input/) for this dependency, it's tiny dependency.

You can add additional dependencies here if you want the users to be able to use them in their solution, just remember that with additional dependencies users will not be able to solve the project in a web-interface on Hyperskill since only `sync-input` is installed there. 

After creating this file, IDEA will suggest you to run `npm install`, you should do that.

<img src="https://sun9-49.userapi.com/impg/9Lku5eT9qCaFf66UIW_CtMXCoRcypsih1G9O2g/73Bxz3M4GW4.jpg?size=948x223&quality=96&sign=bce7bcc30bf75857e9c7296e27fb7e92&type=album" width="400">

After creating tests and JavaScrint solution, you can test it using the button `Check` in the `Task` section of JetBrains Academy plugin. Additionally, you can open the tests and click on the green triangle to run tests explicitly without JetBrains Academy plugin.

**Note**: To run tests properly, you need the command `node` to be executable in the command line (in your path). `hs-test` will run exactly this command to run the user's solution.

After all of that, you should end up with the following file structure:

<img src="https://sun9-21.userapi.com/impg/nIuejkJlaS65I7FnYZmJbipr2kj3Wq8abGBjHg/ujNyu8XVZlE.jpg?size=1261x874&quality=96&sign=cbd9d9a3229456ebdf8336a69adc0dc5&type=album" width="700">

### JavaScript file templates

You can create the initial file with the following content. Since `sync-input` is an additional dependency, you can leave the comment explaining what it's doing and how to use it. You can remove the line `// You will need this in the following stages` if the user is required to input some data already in the first stage.

```js
// Use "input()" to input a line from the user
// Use "input(str)" to print some text before requesting input
// You will need this in the following stages
const input = require('sync-input')

console.log("Hello, World!")
```

## Bash

### Bash project structure

In case of `Bash`, you don't need `src` folder - you can just place `.sh` files right in the root of the stage. It will be the initial template for the project.

After creating tests and Bash solution, you can test it using the button `Check` in the `Task` section of JetBrains Academy plugin. Additionally, you can open the tests and click on the green triangle to run tests explicitly without JetBrains Academy plugin.

**Note**: To run tests properly, you need the command `bash` to be executable in the command line (in your path). `hs-test` will run exactly this command to run the user's solution. If you're on Windows, you need `WSL2` to be installed. However, users that will try to solve the project don't need to meet such requirements because when completing such Bash project on Hyperskill, JetBrains Academy will send the solution to be checked on Hyperskill side. But for development, you need to have `bash` locally.

After that, you should end up with the following file structure:

<img src="https://sun9-35.userapi.com/impg/gdjqScb9vKMeLvB0i5CvSHTVZJlshftWcNDRuw/rX5ODul-BdE.jpg?size=1256x796&quality=96&sign=fef07c829cf2c0d39f90fbf775b61bda&type=album" width="700">

### Bash file templates

You can create the initial file with the following content:

```sh
echo Hello, World!
```