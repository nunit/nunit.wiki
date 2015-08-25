The NUnit Test Engine uses a plugin architecture to allow new functionality to be added by third parties. We originally planned to use `Mono.Addins` for this purpose and did so in the first betas. Because `Mono.Addins` no longer supports .NET 2.0, we were using a modified version that we created ourselves and which we would have to maintain in the future. Since `Mono.Addins` has many more features than we expect to use we decided to return to a custom plugin architecture.

The NUnit 3.0 Engine Extensibility model is essentially based on the NUnit V2 addin design with a number of improvements, primarily inspired by `Mono.Addins`.

###Extension Points

NUnit 3.0 Extensibility centers around `ExtensionPoints`. An `ExtensionPoint` is a place in the application where add-ins can register themselves in order to provide added functionality.

In our initial implementation, all extension points are contained in the engine. In a future release, we will allow addins to define extension points and host extensions as well.

`ExtensionPoints` are identified by use of `ExtensionPointAttribute` at the assembly level. Each attribute identifies one extension point supported by that assembly, specifying an identifying string (the Path) and the required Type of any extension objects to be registered with it.

######Example:
```C#
[assembly: ExtensionPoint("/NUnit/Engine/DriverService"
                          "NUnit.Engine.Extensibility.IDriverFactory"
                          Description="Provide drivers for alternative frameworks.")]
```

In this example, the first argument is the Path identifying the extension point as "/NUnit/Engine/DriverService." Any type to be plugged into this extension point must implement `IDriverFactory`. Note that even though each extension point is typically implemented by some class in the system, the identity of that class is an implementation detail, which is not revealed in the `ExtensionPoint`.

###Extensions

An `Extension` is a single object of the required type, which is registered with an `ExtensionPoint`. Extensions are identified by the `ExtensionAttribute` which is applied to the class. Extensions identified in this way must have a default constructor. See the `Addins` section below for dealing with more complex situations.

######Example:
```C#
    [Extension(Path = "/NUnit/Engine/DriverService")]
    public class NUnit2DriverFactory : IDriverFactory
    {
        ...
    }
```

The example above shows an extension Type being used with the `ExtensionPoint` defined in the previous example. An instance of NUnit2DriverFactory will be supplied to the DriverService when needed. The Path property must match the Path for the intended `ExtensionPoint`.

The Path is actually optional so long as NUnit is able to deduce the correct ExtensionPoint based on the Type.
In fact, that's the case in this example, which can be rewritten more simply as...

```C#
    [Extension]
    public class NUnit2DriverFactory : IDriverFactory
    {
        ...
    }
```

The Path may be omitted provided that no other extension point is able to accept an object of the same class as the extension.

####Locating Addins

Assemblies containing Addins and Extensions are stored in one or more locations indicated in files of type `.addins`. Each line of the file contains the path of an addin assembly or a directory containing assemblies. Wildcards may be used for assembly entries and relative paths are interpreted based on the location of the `.addins` file. The default `nunit.engine.addins` is located in the engine directory and lists addins we build with NUnit, which are contained in the addins directory.

The following is an example of a possible `.addins` file, with comments indicating what each line does:
```
# This line is a comment and is ignored. The next (blank) line is ignored as well.

*.dll                   # include all dlls in the same directory
addins/*.dll            # include all dlls in the addins directory too
special/myassembly.dll  # include a specific dll in a special directory
/some/other/directory/  # process another directory, which may contain its own addins file
                        # note that an absolute path is allowed, but is probably not a good idea
                        # in most cases 
```

Any assemblies specified in a `.addins` file will be scanned fully, looking for addins and extensions. Any directories specified will be browsed, first looking for any `.addins` files. If one or more files are found, the content of the files will direct all further browsing. If no such file is found, then all `.dll` files in the directory will be scanned, just as if a `.addins` file contained "*.dll."

Assemblies are examined using Cecil, without actually loading them. Info is saved for actual instantiation of extensions on a just-in-time basis.

####Supported Extension Points

As of NUnit 3.0 beta 4, the following extension types are supported:

* [[Project Loaders]]
* [[Result Writers]]
* [[Framework Drivers]]
