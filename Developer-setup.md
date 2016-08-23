# Run from source
To modify and run CSnake from source, we recommend using Eclipse (see [[Developing with Eclipse]]).

1. Install the prerequisites listed in [[Install and Run]] and [[wxPython|https://www.wxpython.org]] version **2.8** (download [2.8.12.1-win64](https://sourceforge.net/projects/wxpython/files/wxPython/2.8.12.1/wxPython2.8-win64-unicode-2.8.12.1-py27.exe/download) or [2.8.12.1-win32](https://sourceforge.net/projects/wxpython/files/wxPython/2.8.12.1/wxPython2.8-win32-unicode-2.8.12.1-py27.exe/download))
1. Either:
   * Checkout the CSnake repository using a Git client,
   * Download the zip file from the [[downloads|https://github.com/csnake-org/CSnake/downloads]] page.
1. Execute the application from the location where the repository was checkout out in the directory `src` by:
   * typing the following command line: `python csnGUI.py`,
   * double click on the `csnGUI.py` file from the file explorer on Microsoft Windows.

# Documentation creation
The documentation is generated using [[Doxygen|https://www.stack.nl/~dimitri/doxygen/]]. Just run doxygen with the `doc/Doxyfile.doxy` file to create the html help.

# Installer creation
In order to create a Microsoft Windows CSnake installer, we first need to create an executable. For this we use [[py2exe|http://www.py2exe.org/]] (WARNING: can only be installed if the path to python does not contain spaces...). The script relies on the documentation to have been created first (see previous step). Now you can either use the bat file `build/createWindowsExecutable.bat` or run directly: `python ../src/setup.py py2exe`.

The installer is created using [[NSIS|http://nsis.sourceforge.net/Main_Page]]. A configuration is saved in `build/csnake.nsi`. 

---
Back to the [[Developer Guide]].