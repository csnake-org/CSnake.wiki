# CSnake tutorial

## Introduction

CSnake is a cross-platform C++ make tool, that leverages the power of CMake and Python. With CSnake, you use the following steps to build your C++ code:

- you specify inputs (C++ source files, include directories, defines, etc) by writing a Python script
- CSnake executes this Python script, and produces CMake files
- CSnake runs the CMake tool to produce a compiler project file (for example, a Visual Studio solution)
- you open this compiler project file in your IDE and build it

This tutorial will take you through the steps. It uses examples that can be found in the *CSnake/examples* folder (each example starts with a comment that helps you to locate the file).

## A simple CSnake file example

A first example is given by the CSnake file for the MyLibrary project

	# examples/MyLibrary/csnMyLibrary.py
	import csnBuild

	myLibrary = csnProject.Library("MyLibrary")
	myLibrary.AddSources(["src/MyLibrary.cpp", "src/MyLibrary.h"])
	myLibrary.AddIncludeFolders(["src"])

The code in this example speaks for itself. __Note that CSnake requires you to only use forward slashes in paths__. For more information about creating a project go to the [[CSnake-Project]] page. In the next section, we will see how to generate CMake files out of this CSnake file.

### Using relative paths in CSnake files

Relative paths such as *src/MyLibrary.cpp* are assumed to be relative to the folder that holds the CSnake file. Note that CSnake understands wildcards, so it's possible to write

	myLibrary.AddSources(["src/*.cpp", "src/*.h"])
	myLibrary.AddIncludeFolders(["src/*/include"])

## Generating CMake files 

### Using CSnakeGUI or CSnakeConsole

When using CSnakeGUI, the next steps are:

1. open CSnakeGUI and load the CSnake file
2. choose the Root Folders (explained below), the Build Folder, and the compiler that you will use, 
3. press a button to obtain a solution that you can build with your compiler.

The result of step 2 is saved in a so-called Context File, for future usage. Once you have a Context File, you can use it in CSnakeConsole to configure your source code on the command line. Both these tools will be explained in new tutorials that will be added soon. However, to explain CSnake it is necessary to show all  steps directly in Python. This understanding will be useful when working with CSnakeGUI too.

### Using Python

The following script will produce the CMake files for building the MyLibrary example (again, you would normally use CSnakeGUI or CSnakeConsole instead of this script).

	# examples/MyLibrary/generateMyLibrary.py
	import os
	import csnContext
	import csnProject
	import csnGenerator

	def myLibrary():
		import csnMyLibrary
		return csnMyLibrary.myLibrary

	# Set up the context, using a build folder relative to the current working directory.
	csnProject.globalCurrentContext = csnContext.Context()
	csnProject.globalCurrentContext.buildFolder = os.path.abspath('./build').replace('\\', '/')

	# Generate myLibrary
	generator = csnGenerator.Generator()
	generator.Generate(myLibrary())

To run this script on the command line, use these commands (change the path to CSnake according to your local installation):

    set PYTHONPATH=D:\CSnake\src
    cd D:\CSnake\examples\MyLibrary
    python generateMyLibrary.py

Or, on Linux

    export PYTHONPATH=~/CSnake/src
    cd ~/CSnake/examples/MyLibrary
    python generateMyLibrary.py

This script sets up a so-called __Context__, calls the myLibrary function, and passes the result of this function to a __Generator__. A Context contains the *computer specific* settings that you want CSnake to use. On different computers, you may use a different output folder and a different compiler. Also, the paths that CSnake uses (notably to cmake and to python) will vary on different computers. All this information is stored in a Context. 

A __Generator__ collects all necessary information for your CSnake project and uses it to produce CMake files. For example, if you have added sources to your project using `myLibrary.AddSources(["src/*.cpp"])`, then the Generator will search the disk to find these .cpp files. When we pass the myLibrary project to the Generator, it will produce CMake files in the build folder that we specified in our Context. 

__Note__: the csnProject.globalCurrentContext variable must be set before calling `import csnMyLibrary`. For this reason, we place the import statement within the myLibrary function, and we call this function *after* we have created the Context.

## Using MyLibrary in another CSnake project

The following example shows a CSnake project that depends on MyLibrary

	# examples/MyExecutable/csnMyExecutable.py
	import csnProject
	from csnMyLibrary import myLibrary

	myExecutable = csnProject.Executable("MyExecutable")
	myExecutable.AddSources(["src/*.cpp"])
	myExecutable.AddProjects([myLibrary])

Below we show the commands to generate MyExecutable using the generateMyExecutable.py script (which is similar to generateMyLibrary.py). Note that we need to expand the PYTHONPATH so that csnMyLibrary will be found. Clearly, this does not scale well, and we will present a better way later, but for the moment, we will continue like this:

    set PYTHONPATH=D:\CSnake\src;D:\CSnake\examples\MyLibrary
    cd D:\CSnake\examples\MyExecutable
    python generateMyExecutable.py

On Linux this would be

    export PYTHONPATH=~/CSnake/src:~/CSnake/examples/MyLibrary
    cd ~/CSnake/examples/MyExecutable
    python generateMyExecutable.py

The build folder (*examples\MyExecutable\build*) now contains the CMake files for MyLibrary and MyExecutable. In the next section we will examine the build folder in greater detail, and actually build the MyExecutable project.

## The build folder

The build folder is where:

- CSnake writes its output CMake files.
- CMake writes the solution files that you can build with your compiler
- the compiler will create obj files and binary files (dlls, libs, executables)

CSnake puts library and executable files in separate subfolders of the build folder. In our example, we have *build/library/MyLibrary* and *build/executable/MyExecutable*. The following commands create a compiler solution for MyExecutable:

    REM some possible compilers: "Visual Studio 7 .NET 2003", "Visual Studio 8 2005", 
    REM "Visual Studio 9 2008", "KDevelop3", "Unix Makefiles", "Eclipse CDT4 - Unix Makefiles"
    cd D:\CSnake\examples\MyExecutable\build\executables\MyExecutable
    cmake -G "Visual Studio 10"

Or on Linux

    cd ~/CSnake/examples/MyExecutable/build/executables/MyExecutable
    cmake -G "Unix Makefiles"

Now let's take a look at the build/executables/MyExecutable folder. It contains the following files:

- *projectStructure.xml*, showing the target project and its related projects in a dependency tree,
- *projectData.json*, showing all the information that CSnake collected for the target project and its dependency projects,
- *UseMyExecutable.cmake* and *MyExecutableConfig.cmake*. These files follow a CMake standard about how a CMake project makes itself available to other projects (see the CMake documentation).
- *MyExecutable.sln* (the solution file for Visual Studio) or Makefile (on Linux)

## Root folders

The CSnake file that we have created for MyExecutable looks nice and compact, but it leaves one problem unaddressed: how will Python resolve the call to `from csnMyLibrary import myLibrary`? We have solved this problem by adding a so-called __Root Folder__ to the PYTHONPATH. A Root Folder is a folder that CSnake uses to find CSnake files. If we add more projects to our solution, we could add more Root Folders, but there is a better option, which is shown below:

	# CSnake/examples/csnExamples.py
	def myLibrary():
		from MyLibrary.csnMyLibrary import myLibrary
		return myLibrary

	def myExecutable():
		from MyExecutable.csnMyExecutable import myExecutable
		return myExecutable

This python file serves as a directory of all CSnake projects that are available in the CSnake/examples folder. We can use this python file in csnMyExecutable (note that only the `import` call has changed):

	# examples/MyExecutable/csnMyExecutable.py
	import csnProject
	from csnExamples import *

	myExecutable = csnProject.Executable("MyExecutable")
	myExecutable.AddSources(["src/*.cpp"])
	myExecutable.AddProjects([myLibrary])

The commands to generate MyExecutable now are:

    set PYTHONPATH=D:\CSnake\src;D:\CSnake\examples
    cd D:\CSnake\examples\MyExecutable
    python generateMyExecutable.py

In this approach, we only need one extra Root Folder: *D:\CSnake\examples*; we can add more projects to csnExamples.py without needing more Root Folders. Note that the call to `myExecutable.AddProjects([myLibrary])` now passes the csnExamples.myLibrary *function* instead of the csnMyLibrary.myLibrary *instance*. This works because CSnake allows you to substitute a Project instance with a function that returns a Project.

### Root Folders inside the Context

In the above example, we have added the Root Folder *D:\CSnake\examples* to the PYTHONPATH. However, the normal way of working with Root Folders is to add them to the Context. When you create a Context File with CSnakeGUI, you will see that it contains all specified Root Folders. Before generating the target project, CSnakeGUI (and CSnakeConsole) automatically add all Root Folders in the Context to the Python search path.

### Root Folder marker files

CSnake allows you to place special marker files into your source tree, such as *rootFolders.cnake* and *thirdPartyRootFolder.csnake*. By adding these marker files, you help other CSnake users to set up their Root Folders correctly for configuring your source code. This is explained in the [[ Marker Files ]] section.

## Further reading

- [[Third-Party-Folders]] - Explains how to integrate third party libraries and their CMake files
- [[Adding-Tests]] - How to configure test projects
- [[CSnake-GUI]] - Configuring your CSnake files in the graphical user interface
- [[CSnake-Console]] - Configuring your CSnake files on the command line
