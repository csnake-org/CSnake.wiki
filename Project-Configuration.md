Here is an example _csn*.py_ file for the configuration of a `TemplateLibrary`.

```python
1 import csnCilab
2 from csnToolkitOpen import *
    
3 templateLibrary = csnCilab.CilabModuleProject("TemplateLibrary", "library")
4 templateLibrary.AddLibraryModules(["tlFirst"])
5 templateLibrary.AddProjects([baseLib])
6 templateLibrary.AddTests(["tests/tlFirstTest/*.*"], cxxTest)
7 templateLibrary.SetPrecompiledHeader("TemplateLibraryPCH.h")
8 templateLibraryApps.AddApplications([ "tlAppFirst" ], _holderName="TemplateLibraryApplications")
```

1. The first import imports all the necessary from CSnake to create the project.
1. We use `csnToolkitOpen` to import symbols representing the projects of our toolkit, they can then be used as dependencies.
1. `csnCilab.CilabModuleProject` will construct the project `TemplateLibrary` of type `library`.
1. `AddLibraryModules` specifies where the code lies.
1. `AddProjects` lists the dependencies.
1. `AddTests` allows to add tests to the project, here tests in the cxxTest format.
1. `SetPrecompiledHeader` allows you to specify a pre-compiled header file.
1. `AddApplications` allows you to specify a folder containing applications (files containing a `main`).

The `csnToolkitOpen` could contain lines like the following that will allow you to depend on a third party `itk` and a local library called `baseLib`:

```python
1 def itk():
2     return csnCilab.LoadThirdPartyModule('ITK-3.20', 'csnITK').itk
3 def baseLib():
4    import cilabModules.BaseLib.csnBaseLib
5    return cilabModules.BaseLib.csnBaseLib.baseLib
```

For more information, please refer to the doxygen documentation of the code that can be found in the `doc` folder of the sources or in the compiled version via the Help > Help menu of the [[Menus]].

---
Back to the [[Developer Guide]].