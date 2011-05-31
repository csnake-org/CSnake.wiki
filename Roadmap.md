## Some ideas to improve CSnake

 * Integrate the StartNewModule tool in CSnake. This tools helps configure folders and default files for typical library/GIMIAS plugin development (can be found [[here|http://sourceforge.net/projects/gimias/files/GIMIAS%20v1.3.0/Developer/]]),
 * Use the "Overwrite source files" check box of wxGlade by default in the StartNewModule and add a example in the documentation on how to configure de ID used by wxGlade. 
 * Improve the documentation of when to press the "Configure third parties" (in the case of people integrating new third parties and the errors it can give).
 * Get rid of the third parties as a whole and use CMake's [[External Packages|http://www.kitware.com/products/html/BuildingExternalProjectsWithCMake2.8.html]]

## Implemented ideas

 * When doing a "Install files to build folder" could only copy the files that have a modification data different from the destination ones -> [[#20|https://github.com/csnake-org/CSnake/issues/20]]
