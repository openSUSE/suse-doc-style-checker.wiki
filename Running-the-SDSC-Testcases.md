When working on SDSC, run testcases like this:

1. Create a Python 3 virtual environment as described in [[Initializing-the-Python-3-Virtual-Environment]].

1. Install the package in development mode:
    ```
    $ ./setup.py develop
    ```

1. Make the actual code changes.

1. Run the testcases (in this example, for Python 3.6 only):

   * To run all testcases:
     ```
     $ tox -e 3.6
     ```

   * To test a specific test (file), use:
     ```
     $ tox -e PYTHON_VERSION -- [PYTEST_OPTIONS] tests/TESTFILE.py[::TEST_FUNCTION]
     ```

     For example, the following line executes only the `test_main()` function inside the file `tests/test_sdsc.py`:

     ```
     $ tox -e 3.6 -- -v tests/test_sdsc.py::test_main
     ```

1. Commit and publish/push
