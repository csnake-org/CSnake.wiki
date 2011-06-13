# Third Party folders

It is a common scenario that your C++ projects depend on third party libraries. If such a third party library uses CMake files, then you can integrate these CMake files into your CSnake configuration. If not, then the best option is to write a CSnake file containing a Project that references the third party include files and binary files. Both these cases are described below.

## Integrating existing third party CMake projects

As an example, the following CSnake file integrates the CMake files from the ITK project:

	# csnITK.py
	import csnBuild

	itk = csnProject.ThirdParty("ITK")
	itk.pathsManager.useFilePath = "%s/ITK-3.20/UseITK-3.20.cmake" % itk.GetBuildFolder()
	itk.pathsManager.configFilePath = "%s/ITK-3.20/ITK-3.20Config.cmake" % itk.GetBuildFolder()

	itk.AddFilesToInstall(["bin/Debug/ITKCommon.dll"], _debugOnly = 1, _WIN32 = 1)
	itk.AddFilesToInstall(["bin/Release/ITKCommon.dll"], _releaseOnly = 1, _WIN32 = 1)

