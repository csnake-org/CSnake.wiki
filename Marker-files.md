# Marker Files

As explained in the [[ CSnake-Tutorial ]], Root Folders are the folders where CSnake looks for CSnake files. __Marker Files__ are small text files inside your source tree that tell CSnake which Root Folders to use when configuring one of the projects in the source tree.  When you create a source tree, you can help other users to set their Root Folders correctly by adding a Marker File. 

## The rootFolders.csnake marker file

This Marker File lists a number of Root Folders that are needed for configuring any project in the source tree with CSnake. It has the following structure

	; examples/rootFolders.csnake
	[RootFolders]
	RootFolder0=.
	RootFolder1=ThirdParty

In this example, there are two Root Folders, specified relative to the path that contains the Marker File. For example, if the path to the Marker File is *D:/CSnake/examples/rootFolders.csnake*, then the locations of the Root Folders are *D:/CSnake/examples* and *D:/CSnake/examples/ThirdParty*. 

When a user loads one of the CSnake Files from your source tree into CSnakeGUI, the gui will search the parent folders of the CSnake File for Marker Files (e.g. it will search in *D:/CSnake/examples/MyExecutable*, then in *D:/CSnake/examples*, then in *D:/CSnake* and finally in *D:/*). When it finds a *rootFolders.csnake* Marker File, it will read the contained Root Folders and propose to add them to the Context.
