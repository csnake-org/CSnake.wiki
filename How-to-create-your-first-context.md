So this is the first time you run CSnake, that's courageous. Lets have a look at what will happen...

* The first thing CSnake tries to do is to locate some tools it will need like CMake and python. If it finds anything it will prompt you with it and ask if you want to keep what it found. These settings can be changed in the [[Options Tab]].
* Now to continue with the [[Options Tab]], you need to tell which compiler you want to generate the configuration for. Select the compiler in the combo box. CSnake will try to find it on your machine and if so, will prompt you to accept the result of the search.
* You can then switch to the [[Context Tab]] and set, in this order:
 * the build folder,
 * the root folder(s): it should be a folder named _src_ inside the downloaded toolkit. If this folder contains a _thirdParty_ folder, CSnake will ask you if you want to use it. It will also prompt you with a folder to put the build of the third parties.
 * the CSnake file: in the form of a _csn*.py_, this is the specific project configuration
 * the instance: one _csn*.py_ can contain multiple instance, choose one from the list.
* It is advised to now save your context (File menu in the [[Menus]] or CTRL-s). The next time you start CSnake, it will load this same file.

That's it. You are now ready to configure all (see [[How to build all]]) or configure your third parties (see [[How to build third party libraries]]).

---
Back to the [[User Guide]].


