### Languages

At the moment, the test library is available in two languages - Java and Python. The Java test library can test projects both written in Java and written in Kotlin, while the Python test library can test projects written in Python.

### Python

The Python test library is located in GitHub in [this repository](https://github.com/hyperskill/hs-test-python). The latest version is `2.0.1` and you can install it using command `pip install https://github.com/hyperskill/hs-test-python/archive/v2.0.1.tar.gz`. Another way to install this library is to use `requirements.txt` with the following line:
```
https://github.com/hyperskill/hs-test-python/archive/v2.0.1.tar.gz
```
If your project requires the installation of additional libraries (requests, numpy, etc) you should use `requirements.txt` file.

A typical project with several stages with Python tests looks like this:

```
PyCharm_project_folder
    .idea
        --PyCharm internal files--
    Project_name
    |   |   module_name
    |   |       --user files--
    |   |   tests.py
    |   stage2
    |   |   module_name
    |   |       --user files--
    |   |   tests.py
    |   ...
    |   stageN
    |   |   module_name
    |   |       --user files--
    |   |   tests.py
    requirements.txt
```

As you can see, the project is divided into stages. Each stage is a separate module and does not overlap with other stages in any way. The `module_name` folder is intended for the user to write his code to the project. The `tests.py` file is intended for writing tests to the project stage.

So, the initial setup for writing tests for a Python project is as follows (let's say you're writing tests for the Tic-Tac-Toe project):

```
PyCharm_project
    Tic-Tac-Toe
    |   stage1
    |   |   tictactoe
    |   |       tictactoe.py
    |   |   tests.py
    requirements.txt
```

The file `tictactoe.py` can contain some initial code for the student. He'll see it the first time he opens the project. Usually, this file looks like this for a student when opening a project for the first time:

```python
# write your code here
```

Or like this:
```python
print('Hello World!')
```

But you **will need to implement** the project stage in this file. Since you will need to check whether your tests work or not.

Below is an initial example of the `tests.py` file:

```python
from hstest.stage_test import StageTest
from hstest.test_case import TestCase
from hstest.check_result import CheckResult


class TicTacToeTest(StageTest):
    def generate(self):
        return [TestCase()]

    def check(self, reply, attach):
        return CheckResult.true()


if __name__ == '__main__':
    TicTacToeTest('tictactoe.game').run_tests()
```

As you can see, there's a class here inherited from the `StageTest` class. You need to implement two methods - `generate` and `check`. We will discuss how to do this in the following sections. The tests are started by creating an instance of the class with the passing of the path to the user file (without `.py` at the end) and calling the `run_tests` method. If you run the `tests.py` file, the library will test your `tictactoe.py` file on the written tests.

### Creating project in EduTools

You are not limited to using the EduTools plugin when creating tests for a project (you can just create regular PyCharm project), but with the EduTools plugin it may be more convenient.

To create a project with EduTools plugin, you need to [download PyCharm Edu](https://www.jetbrains.com/education/download/#section=pycharm-edu). This version already contains the installed version of the EduTools plugin. If you already have a regular installation of PyCharm installed, you can download the plugin from Marketplace.

<img src="https://sun9-65.userapi.com/08or-feaP613kxGMIoPg5DJ683iQR9tAB9-t7w/iBBmIjnE5p8.jpg" width="700">

To create a project, you need to click `File -> Learn and Teach -> Create New Hyperskill Course`

<img src="https://sun9-32.userapi.com/JQy19_dkqE-EWSmK8ZY2_OfrkuCTcIcmuQVgdA/VxDh7HUBD2U.jpg" width="400">

Set title and click `Create`

<img src="https://sun9-41.userapi.com/zPTuS2OGMqod5OaJ3gzSpD5fwgp7T4hVfjvPhQ/xG8PfhwRQn4.jpg" width="700">

This is how your project should look like for now.

<img src="https://sun9-53.userapi.com/tmhVvAVL0EHrW7GZiTTb-j3RvPMKFMTlLtECFQ/YRp_uxbBBjk.jpg" width="700">

Next, you need to delete `lesson1` and `test_helper.py`. You should end up with an empty project. Please, don't touch `.yaml` files - they are internal for the EduTools plugin.

Then, you should create a so-called `Framework Lesson` and give it a name like a project name. For this, you need to create new `Lesson` and choose `Framework lesson` in the dialog.

<img src="https://sun9-39.userapi.com/EZ_5m0Bs5NNzAZpb2cr1c6l5tccCoTxMzCWf2g/sTBsuyotwOQ.jpg" width="700">

<img src="https://sun9-16.userapi.com/12XBAktQQMZvc7Bh71uLxEq28Fg0FatcjrHjiw/G1AmNf1OkB8.jpg" width="700">

Then, you should create a new `Task` inside this `Framework Lesson` and give it the name `stage1`. Task type should be `Edu`.

<img src="https://sun9-63.userapi.com/ZyVmESP8QdpaW98by_uBE3Kb4xzoCdofBz3o8w/gFr3DdmR_Z4.jpg" width="700">

<img src="https://sun9-69.userapi.com/VEZQzdvK_EnyeP3XyYi1cg_VbRmA5YPjP7sqcQ/md6VEDPdjHU.jpg" width="400">

You should end up with the following:

<img src="https://sun9-34.userapi.com/fboVFmsz3zL376hGFk3mk8Id5PfXfuvpHhZiaw/edea0qQr008.jpg" width="400">

Then remove `task.py` remove folders `hstest`. Create `tests.py` file inside this stage. Create a `tictactoe` folder - this folder will contain user's solution. Create a user file inside a `tictactoe` folder. Notice, that you need to name folder and file appropriately your project theme, don't stick to Tic-Tac-Toe. This is just an example. You should end up with the following configuration:

<img src="https://sun9-65.userapi.com/55cRMrURuDhdPaOnO1FtsRUvcpCiZGIjBqCV7A/xJGD6e5AoB4.jpg" width="700">

Paste into `tests.py` initial example from above. Then press `Check` button. You can see that your solution in `tictactoe/game.py` passes tests.

To create tests for the second stage, click on `Framework Lesson` named `Tic-Tac-Toe` and add new `Task`. Name it `stage2`. Your result should look like the following. You may need to add or delete several files, like in `stage1`.

<img src="https://sun9-30.userapi.com/XeGh9S9XuBr4mt6e54iyhNGaMo3sp9F9AXVH-Q/VpQviejs6G4.jpg" width="600">

<img src="https://pp.userapi.com/c848532/v848532887/1c130e/JVH6CjU04Uk.jpg" width="400">

You created an initial setup and ready to write tests!