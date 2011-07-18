These are instructions to install and run the CSnake tool.

# Prerequisites
In order to run CSnake you will need to have installed:

* [[Python|http://www.python.org]] (version **2.6** or 2.7)
* [[CMake|http://www.cmake.org]] (version **2.8**)
* A compiler (supposing that you want to use CSnake to configure some code!): CSnake mainly supports Microsoft Visual Studio and Unix Makefiles.

# Installer
CSnake is available as an installer for Windows. You can download the installer from the [[downloads|https://github.com/csnake-org/CSnake/downloads]] page, double click on it and follow the instructions. This will install CSnake on your machine. You can then run it from the start menu.

# Run from source
To modify and run CSnake from source, we recommend using Eclipse (see [[Developing with Eclipse]]).

1. Install the prerequisites listed above and [[wxPython|http://www.wxpython.org]] (version **2.8**)
1. Either:
   * Checkout the CSnake repository using a Git client,
   * Download the zip file from the [[downloads|https://github.com/csnake-org/CSnake/downloads]] page.
1. Execute the application from the location where the repository was checkout out in the directory `src` by:
   * typing the following command line:  `python csnGUI.py`,
   * double click on the `csnGUI.py` file from the file explorer on Microsoft Windows.

# Extra files
When first run, CSnake will create a `.csnake` folder in the user folder. This folder contains:

* `options`: CSnake options containing the last opened contexts,
* `log.txt`: the CSnake log file (its configuration is in `resources/logging.conf`),
* `errors.txt`: the errors created by external tools like when launching CMake.

# Note
wxPython blocks us using a version of python superior to 2.7 and does not seem to anticipate the update for now (see http://wiki.wxpython.org/TentativeRoadmap).