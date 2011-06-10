# CSnake tutorial

## Introduction

CSnake is a cross-platform C++ make tool, that leverages the power of CMake and Python. With CSnake, you use the following steps to build your C++ code:

- you specify inputs (C++ source files, include directories, defines, etc) by writing a Python script
- CSnake executes this Python script, and produces CMake files
- CSnake runs the CMake tool to produce a compiler project file (for example, a Visual Studio solution)
- you open this compiler project file in your IDE and build it

This tutorial will take you through the steps. It uses examples that can be found in the *examples* folder.

## A simple CSnake file example

A first example is given by examples/MyLibrary/csnMyLibrary.py

	import csnBuild
	myLibrary = csnProject.Library("MyLibrary")
	myLibrary.AddSources(["src/MyLibrary.cpp", "src/MyLibrary.h"])
	myLibrary.AddIncludeFolders(["src"])

Relative paths such as *src/MyLibrary.cpp* are assumed to be relative to the folder that holds the CSnake file. Note that CSnake understands wildcards, so it's possible to write

	myLibrary.AddSources(["src/*.cpp", "src/*.h"])
	myLibrary.AddIncludeFolders(["src/*/include"])

