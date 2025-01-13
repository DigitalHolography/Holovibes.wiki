Holovibes supports unit and fonctional testing.

# Unit testing

The framework used is [Gtest](https://google.github.io/googletest/).

## Add a test

Create a new files inside `Holovibes/tests/`.

Here a small example:
```cpp
#include "gtest/gtest.h"

TEST(BasicTest, MoreThanSimpleTestExample)
{
    ASSERT_EQ(0.0, 0.0);
    ASSERT_NE(0, 1);
}
```

>[!NOTE]
> - If you want to create an utility header you can create it under `Holovibes/tests/includes/`.
> - It's recommanded to disable logging since it will mess up the consols and interfer with gtest. To do so you can include the `test_disable_log.hh` header.

## Run test

Simply run
```sh
./dev.py test
```

# Fonctional testing

The framework used is [PyTest](https://github.com/pytest-dev/pytest). Integration testing is done using the CLI mode of Holovibes.

## Add a test

Create a folder with the name of your test in the `tests/data/` folder. Then put:
- an optional `input.holo` (if you provide no input, the default one in the input folder will be chosen. You can provide different default inputs by making the name of the input match a part of your test name).
- a `ref.holo` file as intended output.
- an optional `holovibes.json` containing parameters.
- an oprional `cli_argument.json` containing CLI arguments.

## Build Reference Outputs

At the root of a stable branch run:
```sh
./dev.py build_ref [test_name]
```
If no `test_name` is given, all refs will be built. It will generate a `ref.holo` or a `error.txt` and a `ref_time.txt` for each test.
**CAREFULL** : this command should only be runned in a stable branch and for newly-added tests for which the behavior has been verified and validated by hand, or when the software's output has improved, and **if you know for sure that it's stable**.

## Run tests

Build the project in Release or Debug mode.
If you want all tests run:
```sh
$ python -m pytest -v
```
OR
```sh
$ ./dev.py build pytest
```

If you want to run one or specific tests run:
```sh
./dev.py build pytest --specific-tests=names
```
Where `names` is a comma separated list of folders

Both will generate a `last_generated_output.holo`, or an `output_error.txt`.
