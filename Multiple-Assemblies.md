###DRAFT

Since version 2.1, NUnit has allowed loading suites of tests from multiple assemblies in both
the console and GUI runners. This may be done on an adhoc basis or by creating NUnit test projects
saved as files of type '.nunit'. In either case, a top-level suite is constructed, which contains
the root suite for each assembly. Tests are run and reported just as for a single assembly.

####Adhoc Usage

Using the console runner, multiple assemblies may be run simply by specifying their names on the 
command line. See [[Console Command Line]] for details.

####NUnit Test Projects

Running tests from multiple assemblies is facilitated by the use of NUnit test projects. These are
files with the extension .nunit containing information about the assemblies to be loaded. The
following is an example of a hypothetical test project file:

```
<NUnitProject>
  <Settings activeconfig="Debug"/>
  <Config name="Debug">
    <assembly path="LibraryCore\bin\Debug\Library.dll"/>
    <assembly path="LibraryUI\bin\Debug\LibraryUI.dll"/>
  </Config>
  <Config name="Release">
    <assembly path="LibraryCore\bin\Release\Library.dll"/>
    <assembly path="LibraryUI\bin\Release\LibraryUI.dll"/>
  </Config>
</NUnitProject>
```

This project contains two configurations, each of which contains two assemblies. The Debug
configuration is currently active. By default, the assemblies will be loaded using the directory
containing this file as the ApplicationBase. The PrivateBinPath will be set automatically to
`LibraryCore\bin\Debug;LibraryUI\bin\Debug` or to the corresonding release path.
XML attributes are used to specify non-default values for the ApplicationBase, Configuration
File and PrivateBinPath. Since the format of NUnit projects has not changed from that of NUnit V2, the [[NUnit V2 Project Editor|http://nunit.org/index.php?p=projectEditor&r=2.6.4]] may
be used to create or modify NUnit projects. If you edit the XML manually, you should make sure to
use a path relative to the directory containing the project file as the location of any assemblies.

Even when you are running a single test assembly, NUnit creates an internal project
to contain that assembly. If you are using the Project Editor, you can save this project, edit it,
add additional assemblies, etc. Note that the gui does not display the internal project
unless you add assemblies or modify it in some other way.

