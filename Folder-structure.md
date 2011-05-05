This is the typical folder structure that CSnake supports.

## Modules
A module folder should have a the following directory structure (for a module name Sample):

 * `applications`: executable code from the library, where to put your 'main's (WARNING: applications name should not contain more that 60 chars. Using default csnake settings, for a {{{MyLib}}} lib and an application called {{{MyAppName}}}, the final application name will be {{{MyLibApplications_MyAppName}}})
 * `build`: build configuration (mainly cruise control)
 * `doc`: documentation configuration and specific pages
 * `libmodules` (or src): where to put your code
 * `tests`: where to put your test code
 * `csnSample.py`: CSnake configuration file
 * `csnSampleApps.py`: CSnake configuration file for applications
 * `__init__.py`: python locator file

The `libmodules` directory contains the source code for the module (divided in conceptually different sub-modules depending on their functionality). The `applications` directory contains subfolders with source files implementing applications and demos (each source file implements a separate demo or application executable). An application is a fast and simple way to present the module's functionality to a user. The `applications` directory is optional and may be removed if this is desired.

## ThirdParty
The thirdParty directory contains code for third party libraries. Third party code is code that comes from a third party and that is not expected to be modified. Special CMake files (called wrappers) that allow CMake to build the third party code in the same way as the libraries is necessary. The Third Party directory has the following structure (for a 'Sample' project):

 * `CMakeLists.txt`: CMake wrapper configuration file,
 * `csnSample.py`: CSnake configuration file, defines the project for CSnake to use,
 * `SampleConfig.cmake.in`: CMake project configuration file template, defines the 'SAMPLE_INCLUDE_DIRS', 'SAMPLE_LIBRARY_DIRS', 'SAMPLE_LIBRARIES' and 'SAMPLE_USE_FILE' variables. These variables are available for all third parties projects,
 * `UseSample.cmake.in`: CMake use file template, used to find Sample project specifics when it is a dependency. Should contain 'INCLUDE_DIRECTORIES', 'LINK_DIRECTORIES' and 'LINK_LIBRARIES' directives,
 * `Sample`
  * `CMakeLists.txt`: original Sample project CMake configuration file,
  * source code: Sample project source code and folders.

---
Back to the [[Developer Guide]].