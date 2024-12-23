# Introduction

Holovibes is designed for real-time computation of holograms from high-bitrate interferograms. It is developed using `C++/CUDA` and supports various cameras and file formats. This tutorial will guide you through the process of setting up your development environment, understanding the codebase, and contributing effectively to the project.

# Summary

- [How to build and setup ?](https://github.com/DigitalHolography/Holovibes/wiki/Setup)
- [Contributing, code standards and releases](https://github.com/DigitalHolography/Holovibes/wiki/Contributing)
- [How to add and use documentation](https://github.com/DigitalHolography/Holovibes/wiki/Documenting)
- [Useful tools](https://github.com/DigitalHolography/Holovibes/wiki/Tools)
- [Backend internal structure](https://github.com/DigitalHolography/Holovibes/wiki/Code-structure)
- [UI internal structure](https://github.com/DigitalHolography/Holovibes/wiki/UI-Code-structure)

# 1. Project Structure

## 1.1 File structure

- **build/**: Contains build-related files.
- **Camera/**: Contains interface for using cameras. And specific implementation and configs file for each camera.
- **docs/**: Contains documentation files (doxygen, diagram).
- **Holovibes/convolution_kernels**: txt files containing numbers for the different kernel (sobel, gaussian blur).
- **Holovibes/includes/**: Contains header files.
- **Holobives/sources/**: Contains source code of the project.
- **Preset**: Contains different parameters preset for holovibes stored as `.json` files.
- **tests/**: Contains test cases.
- **CHANGELOG.md**: Keep track of all user related changes (UI, features) for each version.

# 2. Advanced Topics

## 2.1 Logging

We have 5 levels of log:
- Trace (`LOG_TRACE`)
- Debug (`LOG_DEBUG`)
- Infos (`LOG_INFO`)
- Warnings (`LOG_WARN`)
- Errors (`LOG_ERROR`)

And 7 loggers that log on std::cerr and in a log file in appdata:
- main
- setup
- cuda
- information_worker
- record_worker
- compute_worker
- frame_read_worker

Usage:
```cpp
LOG_ERROR(logger_name, formated_string [,args]);
```

Format:
```
[${log_level}] [${timestamp}] [${Thread ID}] ${logger_name} >> ${message}
```

## 2.2 Assertions

Usage:
```cpp
CHECK(condition)
CHECK(condition, formated_string [,args]); // Up to 14 varags
```

Format:
```
[${log_level}] [${timestamp}] [${Thread ID}] ${logger_name} >> ${filename}:${line} ${message}
```

# 3. Test

The framework used is [PyTest](https://github.com/pytest-dev/pytest). Integration testing is done using the CLI mode of Holovibes.

## 3.1 Add a test

Create a folder with the name of your test in the `tests/data/` folder. Then put:
- an optional `input.holo` (if you provide no input, the default one in the input folder will be chosen. You can provide different default inputs by making the name of the input match a part of your test name).
- a `ref.holo` file as intended output.
- an optional `holovibes.json` containing parameters.
- an oprional `cli_argument.json` containing CLI arguments.

## 3.2 Build Reference Outputs

At the root of a stable branch run:
```sh
./dev.py build_ref [test_name]
```
If no `test_name` is given, all refs will be built. It will generate a `ref.holo` or a `error.txt` and a `ref_time.txt` for each test.
**CAREFULL** : this command should only be runned in a stable branch and for newly-added tests for which the behavior has been verified and validated by hand, or when the software's output has improved, and **if you know for sure that it's stable**.

## 3.3 Run tests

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
