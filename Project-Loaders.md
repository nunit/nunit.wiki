**Project Loaders** are extensions that know how to load a project in a particular format and create a package suitable for running tests under NUnit. NUnit itself provides two of them:
  * NUnitProjectLoader
  * VisualStudioProjectLoader

The `ExtensionPoint` for project loaders uses the path "/NUnit/Engine/ProjectLoaders" and accepts extensions that implement the `NUnit.Engine.Extensibility.IProjectLoader` interface. The definition of a project loader extension might look something like the following...

```C#
[Extension]
public class SomeProjectLoader : IProjectLoader
{
    ...
}
```

The `IProjectLoader` interface is defined as follows:

```C#
public interface IProjectLoader
{
    // Returns true if the file indicated is one that this loader
    // knows how to load.
    bool CanLoadFrom(string path);

    // Loads a project of a known format
    IProject LoadFrom(string path);
}
```

An `IProject`, which is returned by `LoadFrom` is defined as:
```C#
public interface IProject
{
    // Gets the path to the file storing the project
    string ProjectPath { get; }

    // Gets the active configuration, as defined by the project
    string ActiveConfigName { get; }

    // Gets a list of the configs for this project
    IList<string> ConfigNames { get; }

    // Gets a TestPackage for the primary or active config
    TestPackage GetTestPackage();

    // Gets a TestPackage for a specific configuartion
    TestPackage GetTestPackage(string config);
}
```

`TestPackage` is defined in the `nunit.engine.api` assembly and includes a list of assemblies together with a dictionary of settings used by the package.
