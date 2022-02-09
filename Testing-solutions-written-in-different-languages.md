The `hs-test` library supports testing solutions written in different languages. Let's discuss how to create them.

**Important**: At the moment, it is impossible to open 

# JVM languages

## Java, Kotlin, Scala

The main language for checking solutions with the `hs-test` library is JVM languages. `Java`, `Kotlin` and `Scala` are currently supported among them.

In this case, the project structure and initial templates are described in [file templates](https://github.com/hyperskill/hs-test/wiki/Initial-setup#file-templates) section.

# Non-JVM languages

## Initial setup

When creating a project with a solution intended to be in a non-JVM language, you still need to create the project in EduTools using `Type: Hyperskill Java`. The contents of `Description` will not be shown anywhere, so don't worry about that.

<img src="https://sun9-19.userapi.com/impg/-5N0cCSqOjcXz3DDX4MxuiJjKIR7sM90bQdvwg/60oSGysNB8Y.jpg?size=1848x1168&quality=96&sign=7cae0542c7909c9e8a511fd5974cb242&type=album" width="700">

The reason you have to choose `Type: Hyperskill Java` is that in this case EduTools plugin upon clicking `Check` will run Java/Kotlin tests locally (because it knows that it totally can check Java and Kotlin projects locally). The `hs-test` however, will see no files with extension `.java`, `.koltin` or `.scala` and will run other files based on the file extension.

After creating a EduTools project, you need to change `build.gradle` and `settings.gradle` according to the [tests template](https://github.com/hyperskill/hs-test/wiki/Initial-setup#tests-template) and following sections. This will ensure that Java/Kotlin tests will run correctly.

## Python

### Project structure

In case of `Python`, you don't need `src` folder - you can just place one or multiple Python files right in the root of the stage. It will be the initial template for the project. You can also create various deeper folders, for example `data` and place some Python files there. They can be imported using standard Python's importing process: `import data.file1`.

If you want to install some additional dependencies that users should be able to use in their solution, you should create `requirements.txt` in the root of the project, in the same folder where `build.gradle` is located.

After creating tests and Python solution, you can test it using the button `Check` in the `Task` section of EduTools plugin. Additionally, you can open the tests and click on the green triangle to run tests explicitly without EduTools plugin.

You should end up with the following file project structure:

<img src="https://sun9-10.userapi.com/impg/Jzqyw_10HCZ9qKLhTFVKE9bkj3HJ2hTjNGED_Q/YRA0WPAvhPI.jpg?size=1237x801&quality=96&sign=7c8ae66d47795a741ddea1e17de0a350&type=album" width="700">

### Enable code completion

First time, you will see `No Python interpreter configured for this module` error. For Python code completion to work, expand the following steps:

<details>
<summary>Instruction</summary>

You need to click on `stage1 -> Add Framework Support...`

<img src="https://sun9-34.userapi.com/impg/v_hAmXqnVHf0lAArFOMEfTAKqIWIT3NLsmLGpw/zSnM0e8Q_nE.jpg?size=2098x794&quality=96&sign=70c4d2a86c2da28336e7cc7ec4bb1463&type=album" width="700">

Then click `Python`.

<img src="https://sun9-52.userapi.com/impg/EJ4t0dVZCm8f2XQU1Q5pUECygcZ86aUjM-axKQ/TaqKo0_5ULo.jpg?size=1855x1551&quality=96&sign=43ed5fd292789fc3c8cf8bba48ea71d0&type=album" width="700">

You can choose already existing Python interpreter. However, if you want to use additional dependencies that are described in `requirements.txt` you should create virtual environment. For this, click on `... -> + (Add new SDK) -> Add Python SDK` and create virtual environment.


<img src="https://sun9-38.userapi.com/impg/fUvOOTpi6FtWdNwDvDu3RLVrFuCesViGqk5nDw/VaHcTs8GG2g.jpg?size=2147x1742&quality=96&sign=bc2a67f57cc1d1052ccf54e3e9a3a083&type=album" width="700">

</details>


### File templates

Usually, the initial template for Python projects is just one line:

```
# write your code here
```