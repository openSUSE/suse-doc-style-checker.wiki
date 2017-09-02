In order to work on SDSC, use the following steps:

1. Create a Python3 virtual environment as described in [[Initializing-Python3-Virtual-Environment]].

1. Install the package in 'development mode':
    ```
    $ ./setup.py develop
    ```

1. Work as usual. (To add or remove files from your distribution, use the `MANIFEST.in` file.)

1. Run the testcases (for example, only for Python 3.4):

    ```
    $ tox -e 3.4
    ```

   To test a specific test (file), use:
    ```
    $ tox -e PYTHON_VERSION -- [PYTEST_OPTIONS] tests/TESTFILE.py[::TEST_FUNCTION]
    ```

   For example, the following line executes only the `test_main()` function inside the file `tests/test_sdsc.py`:

   ```
   $ tox -e 3.4 --  -v tests/test_sdsc.py::test_main
   ```

1. Commit and publish/push
