## Windows
In order to create a CSnake installer, we first need to create an executable. For this we use [[py2exe|http://www.py2exe.org/]] (WARNING: can only be installed if the path to python does not contain spaces...). The script relies on the [[Doxygen|http://www.stack.nl/~dimitri/doxygen/]] documentation to have been created first (it will copy all files in a specific destination). Just run doxygen with the `doc/Doxyfile.doxy` file. Now you can either use the bat file `build/createWindowsExecutable.bat` or run directly: `python ../src/setup.py py2exe`.

The installer is created using [[InstallJammer|http://www.installjammer.com/]]. A configuration is saved in `build/csnake.mpi`. Just load it in InstallJammer and press the build release button.

---
Back to the [[Developer Guide]].