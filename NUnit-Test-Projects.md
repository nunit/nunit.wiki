###DRAFT

Although you may simply enter multiple assembly names on the console command-line, running tests from multiple assemblies is facilitated by the use of NUnit test projects. These are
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

####XML Elements

#####&lt;NUnitProject&gt;
The required root element for any NUnit project file.
 * **Containing Element:** None
 * **Contained Elements:** &lt;Settings&gt;, &lt;Config&gt;
 * **Attributes:**   None

#####&lt;Settings&gt;
Contains global settings that apply to all configurations in the project. May be empty or absent.
 * **Containing Element:** &lt;NUnitProject&gt;
 * **Contained Elements:** None
 * **Attributes:**
    * **activeConfig** The name of the config to use if none is specified by the user. Using `nunit-console`, you may override this through the `--config` command-line option.
    * **appbase** The application base to use in loading and running tests. Defaults to the location of the .nunit project file. If the path is relative, as it normally is, it is taken as relative to the location of the project file.
    * **processModel** Specifies how NUnit should create processes for executing test assemblies. Possible values are: Default, Single (no separate processes are created), Separate (tests are run in a single, separate process) and Multiple (each assembly is run in it's own separate process). The default value is Multiple, provided there are multiple assemblies, otherwise Separate.
    * **domainUsage** Specifies how NUnit should create AppDomains within each process for running tests. Possible values are: Default, None (no domain is created), Single (a single domain is created) and Multiple (a separate domain is created for each assembly). The default is Multiple if multiple assemblies are run in the same process, Single if only one assembly is run in a process.

#####&lt;Config&gt;
Describes a specific configuration of the project. This may map to traditional compiler configs like `Debug` or `Release` or may be used to specify any arbitrary collection of assemblies to be tested together. At least one configuration should be specified or the project will not be usable.
 * **Containing Element:** &lt;NUnitProject&gt;
 * **Contained Elements:** &lt;assembly&gt;
 * **Attributes:**
    * **name** The name of this configuration. (Required)
    * **appbase** The application base to use in loading and running tests under this config. Defaults to the appbase specified in the &lt;Settings&gt; element. The path should normally be relative to that global application base or to the location of project file if there is no global appbase.
    * **binpath** The probing path used to search for assemblies, consisting of a number of directory paths separated by semicolons. The directory paths should be relative to the application base and must be under it. Specifying this attribute automatically sets the binpathType to 'manual'.
    * **binpathType** Indicates how the probing path is determined. Possible values are: Auto (the probing path is determined from the location of the test assemblies), Manual (the path is specified by the binpath attribute) and None (no probing path is used). It is an error to specify a value other than Manual if the binpath attribute is also used.
    * **configFile** Specifies the path to a config file to be used when running tests under this configuration. The path is relative to the application base.
    * **processModel** Specifies how NUnit should create processes for executing test assemblies under this configuration. Possible values are: Default, Single (no separate processes are created), Separate (tests are run in a single, separate process) and Multiple (each assembly is run in it's own separate process). The default is the value specified globally or Multiple if nothing has been specified.
    * **domainUsage** Specifies how NUnit should create AppDomains within each process for running tests under this configuration. Possible values are: Default, None (no domain is created), Single (a single domain is created) and Multiple (a separate domain is created for each assembly). The default is the value specified globally, if provided, otherwise Multiple if multiple assemblies are run in the same process, Single if only one assembly is run in a process.
    * **runtimeFramework** Specifies a runtime framework to be used in running tests. Abbreviations are the same as those accepted by the nunit-console command-line. If none is specified, tests are run under the target runtime specified when the assembly was compiled.

#####&lt;assembly&gt;
Specifies a single assembly containing tests.
 * **Containing Element:** &lt;Config&gt;
 * **Contained Elements:** None
 * **Attributes:**
    * **path** The path to the test assembly, relative to the application base for its configuration.

####Command-line Overrides

The following command-line options override what is specified in the NUnit project file:

* --appbase
* --config
* --domain
* --process
* --framework
