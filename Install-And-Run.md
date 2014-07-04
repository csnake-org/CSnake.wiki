These are instructions to install and run the CSnake tool.

# Prerequisites
In order to run CSnake you will need to have installed:

* [Python](http://www.python.org) version **2.7** (download [2.7.6](http://www.python.org/download/releases/2.7.6/))
* [CMake](http://www.cmake.org) version **2.8** ([download](http://www.cmake.org/cmake/resources/software.html))
* A compiler (supposing that you want to use CSnake to configure some code!): CSnake mainly supports Microsoft Visual Studio and Unix Makefiles.

# Windows
A Microsoft Windows installer for CSnake is available. You can download it from the [releases](https://github.com/csnake-org/CSnake/releases) page, double click on it and follow the instructions. This will install CSnake on your machine. You can then run it from the start menu.

A 'CSnake' shortcut should be available in the 'start' menu. Otherwise, locate the installation folder and run the 'csnGUI.exe' file.

An 'Uninstall CSnake' shortcut should be available in the 'start' menu. Otherwise, 
locate the installation folder and run the 'uninstall.exe' file.

Local information is stored in the user's folder under '.csnake'.

# Run from source
To modify and run CSnake from source, we recommend using Eclipse (see [[Developing with Eclipse]]).

1. Install the prerequisites listed above and [[wxPython|http://www.wxpython.org]] version **2.8** (download [2.8.12.1-win64](http://sourceforge.net/projects/wxpython/files/wxPython/2.8.12.1/wxPython2.8-win64-unicode-2.8.12.1-py27.exe/download) or [2.8.12.1-win32](http://sourceforge.net/projects/wxpython/files/wxPython/2.8.12.1/wxPython2.8-win32-unicode-2.8.12.1-py27.exe/download))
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