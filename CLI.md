The finder CLI looks something like this:

```bash
$ finder --help
  Command line interface for searching a given pattern/text in the given
  directory/file path.

Options:
  -v, --version  Finder tool version.
  --help         Show this message and exit.

Commands:
  search  Searches for the given pattern in the...
```

### Commands

1. You can checkout the finder tool's version by:
```bash
$ finder --version
0.0.0
```

2. The sub-command ``search`` helps you in searching the pattern in a given path. The sub-command looks something like this:
```bash
$ finder search --help
  Searches for the given pattern in the directory/file path provided.

Options:
  --path path1[,path2,...,pathN]  Searches for the pattern in the
                                  directory/file path provided. If a
                                  directory/file path is not provided, the
                                  tool searches for the pattern in the current
                                  working directory.
  -P, --pattern, --text <pattern>
                                  Text to be searched.  [required]
  -v, --verbose                   Some files cannot be opened and searched for
                                  the given pattern. For example, kernel files
                                  which generate content on go, files which
                                  are not utf-8 encoded, etc. You can use this
                                  flag if you need a detailed output of which
                                  file has an error.
  --help                          Show this message and exit.
```

3. You can search for a pattern in a given file path:
```bash
$ finder search --path='~/finder/setup.py' --pattern='port'
/home/aj/Projects/finder/setup.py:4: import os
/home/aj/Projects/finder/setup.py:5: from setuptools import setup, find_packages
```

4. You can search for a pattern in a given directory path:
```bash
$ finder search --path='~/finder' --pattern='port'
/home/aj/Projects/finder/.gitignore:37: # Unit test / coverage reports
/home/aj/Projects/finder/LICENSE.rst:16: copies or substantial portions of the Software.
/home/aj/Projects/finder/setup.cfg:2: addopts = --doctest-modules -v -s --color=yes --cov-config=setup.cfg --cov-report=term-missing
/home/aj/Projects/finder/setup.py:4: import os
...
```

5. You can also check the error occurred only if there is an error occured while searching the file:
```bash
$ finder search --path='~/finder' --pattern='port' --verbose
/home/aj/Projects/finder/.gitignore:37: # Unit test / coverage reports
/home/aj/Projects/finder/LICENSE.rst:16: copies or substantial portions of the Software.
/home/aj/Projects/finder/setup.cfg:2: addopts = --doctest-modules -v -s --color=yes --cov-config=setup.cfg --cov-report=term-missing
/home/aj/Projects/finder/setup.py:4: import os
...
...
UnicodeDecodeError:/home/aj/Projects/finder/tests/__pycache__/test_find.cpython-35-PYTEST.pyc:'utf-8' codec can't decode byte 0xf5 in position 5: invalid start byte None
UnicodeDecodeError:/home/aj/Projects/finder/tests/__pycache__/test_cli.cpython-35-PYTEST.pyc:'utf-8' codec can't decode byte 0xf5 in position 5: invalid start byte
...
```
