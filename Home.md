Welcome to the OpenPegs wiki!

# User Guide

Go to the [Releases tab](https://github.com/LightCC/OpenPegs/releases) and download the `OpenPegsPyramid.exe` file. Run this from the browser download (i.e. Open this file), from File Explorer directly, or in a command window or other terminal.

Currently only Windows is supported.

# Developers Guide

Clone the repository, then setup for development:

From a terminal, enter the following commands. These are given in Git Bash, your mileage may vary in other shells.
- The package install is not working as of v0.0.0, so everything needs to be setup manually
- For Windows, the preferred method of starting Python is the `py` command. You may need to use `python` or `python3` instead.

Currently, Python 3.7.6 is used to develop. Use `py -3.7` to invoke v3.7.x if you are using another version (obviously, must also have v3.7 installed...)

Run these from the root directory of the cloned repo:
```
$ py -m venv .venv
< virtual environment output, and a .venv folder is created >
$ py -m pip install --upgrade -r requirement.txt
< pip installs all package dependencies and should update itself >
```

You may need to update or setup the following in your IDE. I use VS Code, and the examples will be from it.
  - Setup a Python interpreter for your workspace
    - On VS Code, Ctrl-Shift-P and search for `Python: Select Interpreter`.
    - Should be something like `Python 3.7.6 64-bit ('.venv': venv)`)
  - Setup run and debug configurations
    - On VS Code, `Python: Current File` in the Run/Debug tab will work
  - You may also need to configure `pytest`
    - On VS Code, Ctrl-Shift-P and search for `Python: Configure Tests` and choose `pytest` and `tests` for the folder

At this point you should be able to run the test suite, either through the GUI (Test Explorer tab) or at the terminal:
```sh
$ pytest
<pytest output, preferably all tests passed...>
```

You can run OpenPegs through the `run_pegs.py` script, or through module run `py -m src`. (Need to fix that `src` is currently the module to run though...). Currently only a 5 row pyramid board is implemented, from class file `PegPyramid`, which is instantiated and the user interface is provided in `src.pegs.main`.

Feel free to submit pull requests for any enhancements. I welcome in-process PRs to outline the plans for feedback prior to completion.

Currently using standard `pylint` for linting and basic style guide.