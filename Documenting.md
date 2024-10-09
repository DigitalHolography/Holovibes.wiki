We use [Doxygen](https://doxygen.nl/index.html) to generate documentation.

To compile the documentation and open it in your default browser, you just need to run (after installing doxygen):
```sh
$ ./dev.py doc
```

# Writing documentation

## General format:

For multi-line comments use:
```cpp
/*! 
 * 
 */
```

For single line comments:
```.cpp
/*!          */
```

- Use `\` to include [Doxygen commands](https://www.doxygen.nl/manual/commands.html) like `\brief`.
- Always put a `\brief`.