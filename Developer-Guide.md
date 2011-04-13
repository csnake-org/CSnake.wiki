Here is an example _csn*.py_ file for the configuration of a `TemplateLibrary`.

    import csnCilab
    from csnToolkitOpen import *
    
    templateLibrary = csnCilab.CilabModuleProject("TemplateLibrary", "library")
    templateLibrary.AddLibraryModules(["tlFirst"])
    templateLibrary.AddProjects([baseLib])
    templateLibrary.AddTests(["tests/tlFirstTest/*.*"], cxxTest)
    templateLibrary.SetPrecompiledHeader("TemplateLibraryPCH.h")
    templateLibraryApps.AddApplications([ "tlAppFirst" ], _holderName="TemplateLibraryApplications")

1. The first import imports all the necessary from CSnake to create the project.
1. We use `csnToolkitOpen` to import symbols representing the projects of our toolkit, they can then be used as dependencies.
1. `csnCilab.CilabModuleProject` will construct the project `TemplateLibrary` of type `library`.
1. `AddLibraryModules` specifies where the code lies.
1. `AddProjects` lists the dependencies.
1. `AddTests` allows to add tests to the project, here tests in the cxxTest format.
1. `SetPrecompiledHeader` allows you to specify a pre-compiled header file.
1. `AddApplications` allows you to specify a folder containing applications (files containing a `main`).

The `csnToolkitOpen` could contain lines like the following that will allow you to depend on a third party `itk` and a local library called `baseLib`:

    def itk():
        return csnCilab.LoadThirdPartyModule('ITK-3.20', 'csnITK').itk
    def baseLib():
        import cilabModules.BaseLib.csnBaseLib
        return cilabModules.BaseLib.csnBaseLib.baseLib

For more information, please refer to the doxygen documentation of the code that can be found in the `doc` folder of the sources or in the compiled version via the Help > Help menu of the [[Menus]].
