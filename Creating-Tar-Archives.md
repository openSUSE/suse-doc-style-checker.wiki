To create a TAR archive for distribution, do:

1. Set up a Python virtual environment as described in [Initializing-Python3-Virtual-Environment](https://github.com/openSUSE/suse-doc-style-checker/wiki/Initializing-Python3-Virtual-Environmen).

2. Activate the environment:
   ```
   $ source env/bin/activate
   ```

3. Create the archive:
   ```
   $ ./setup.py sdist
   ```

You can find the archive in the `dist/` subdirectory. The formats that are created can be influenced by adapting the `[sdist]` section in the file `setup.cfg`.

The content of files which belong to this archive is influenced by the `MANIFEST.in` file.

### See also
* https://docs.python.org/3/distutils/sourcedist.html
* https://packaging.python.org/en/latest/distributing/#manifest-in