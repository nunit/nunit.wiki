**Result Writers** take the result of a test run, in NUnit 3.0 XML format, and use it to create a result file in some other format. NUnit itself provides a two result writers, one to create output in NUnit V2 format and another to write test cases to the console. The definition of a result writer extension might look something like this:

```C#
[Extension]
public class CustomResultWriterFactory : IResultWriterFactory
{
    ...
}
```

The `IResultWriterFactory` interface is defined as follows:

```C#
public interface IResultWriterFactory
{
    // Get the name of the supported format
    string Format { get; }

    // Get a result writer using the args provided.
    IResultWriter GetResultWriter(object[] args);
}
```

In the current release (beta 4) the argument list to GetResultWriter is only provided for factories that are defined internally by the engine. Any user extensions should simply ignore the arguments.

The `IResultWriter` interface is defined as follows:
```C#
public interface IResultWriter
{
    // Check that the output path provided is writable,
    // throwing an exception if it is not.
    void CheckWritability(string outputPath);

    // Write result to the specified output path
    void WriteResultFile(XmlNode result, string outputPath);

    // Write result to a TextWriter
    void WriteResultFile(XmlNode result, string outputPath);
}
```