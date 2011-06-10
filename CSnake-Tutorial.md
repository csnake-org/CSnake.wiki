# CSnake tutorial

## Introduction

CSnake is a cross-platform C++ make tool, that leverages the power of CMake and Python. With CSnake, you use the following steps to build your C++ code:

- you specify inputs (C++ source files, include directories, defines, etc) by writing a Python script
- CSnake executes this Python script, and produces CMake files
- CSnake runs the CMake tool to produce a compiler project file (for example, a Visual Studio solution)
- you open this compiler project file in your IDE and build it

## A basic CSnake file