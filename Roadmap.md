## CSnake API
With version 2.5 we will introduce the CSnake API in order to normalise the usage of CSnake internals when configuring your project. The methods of the API will be basically those of the csnCilab.py file. Some, too specific for CSnake, will be moved out. Untill version 3.0, both the old and new API will be provided. Only after 3.0 will we only support the official API. To see the progress, please check issues [[#41|https://github.com/csnake-org/CSnake/issues/41]] for the introduction of the API and [[#48|https://github.com/csnake-org/CSnake/issues/48]] for the end of the support of the old API.

## CSnake GUI
On the road towards version 3.0, we want to give some thought to the main GUI and try to make it more user friendly and reduce its complexity. Marteen produced a mock-up available in the development branch. See more in [[#49|https://github.com/csnake-org/CSnake/issues/49]]...

## Some other ideas to improve CSnake

 * Integrate the StartNewModule tool in CSnake. This tools helps configure folders and default files for typical library/GIMIAS plugin development (can be found [[here|http://sourceforge.net/projects/gimias/files/GIMIAS%20v1.3.0/Developer/]]),
 * Use the "Overwrite source files" check box of wxGlade by default in the StartNewModule and add a example in the documentation on how to configure de ID used by wxGlade. 
 * Improve the documentation of when to press the "Configure third parties" (in the case of people integrating new third parties and the errors it can give).
 * Get rid of the third parties as a whole and use CMake's [[External Packages|http://www.kitware.com/products/html/BuildingExternalProjectsWithCMake2.8.html]]

## Implemented ideas

 * When doing a "Install files to build folder" could only copy the files that have a modification data different from the destination ones -> [[#20|https://github.com/csnake-org/CSnake/issues/20]]
