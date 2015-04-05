Each NUnit test runs in an execution context, which includes information about the environment as well as the test itself. The `TestContext` class allows tests to access certain information about the execution context.

###Static Properties

####CurrentContext

Gets the context of the currently executing test. This context
is created separately for each test before it begins execution.
See below for properties of the current context.

####Out

Gets a TextWriter used for sending output to the current test result.

###Static Methods

```C#
    Write(bool value)</br>
    Write(char value)</br>
    Write(char[] value)</br>
    Write(double value)</br>
    Write(Int32 value)</br>
    Write(Int64 value)</br>
    Write(decimal value)</br>
    Write(object value)</br>
    Write(Single value)</br>
    Write(string value)</br>
    Write(UInt32 value)</br>
    Write(UInt64 value)</br>
    Write(string format, object arg1)</br>
    Write(string format, object arg1, object arg2)</br>
    Write(string format, object arg1, object arg2, object arg3)</br>
    Write(string format, params object[] args)</h4>
```

Writes text to the current test result.

```C#
    WriteLine()</br>
    WriteLine(bool value)</br>
    WriteLine(char value)</br>
    WriteLine(char[] value)</br>
    WriteLine(double value)</br>
    WriteLine(Int32 value)</br>
    WriteLine(Int64 value)</br>
    WriteLine(decimal value)</br>
    WriteLine(object value)</br>
    WriteLine(Single value)</br>
    WriteLine(string value)</br>
    WriteLine(UInt32 value)</br>
    WriteLine(UInt64 value)</br>
    WriteLine(string format, object arg1)</br>
    WriteLine(string format, object arg1, object arg2)</br>
    WriteLine(string format, object arg1, object arg2, object arg3)</br>
    WriteLine(string format, params object[] args)</h4>
```

Writes text to the current test result, followed by a newline.

###Properties of the CurrentContext

####Test

Gets a representation of the current test, with the following properties:

 * **ID** - The unique Id of the test
 * **Name** - The name of the test, whether set by the user or generated automatically
 * **FullName** - The fully qualified name of the test
 * **MethodName** - The name of the method representing the test, if any
 * **Properties** - An `IPropertyBag` of the test properties

####Result

Gets a representation of the test result, with the following properties:

 * **Outcome</b> - A `ResultState` representing the outcome of the test. `ResultState` has the following properties:
   * **Status</b> - A `TestStatus` with possible values
     * Inconclusive
     * Skipped
     * Passed
     * Failed
   * **Label</b> - An optional string value, which further characterizes the result
   * **Site</b> - A `FailureSite` value, indicating the stage of execution in which the test generated its result. Possible values are
     * Test
     * SetUp
     * TearDown
     * Parent
     * Child

Although the outcome of the test may be accessed during setup or test execution, it only has a useful value in the teardown stage.

####TestDirectory

Gets the full path of the directory containing the current test assembly. Not available in the Silverlight or Portable builds.

####WorkDirectory

Gets the full path of the directory to be used for output from this test run. The XML result file and any redirected output files are located under this directory. This is normally the directory that was current when execution of
NUnit began but may be changed by use of the **--work** option of nunit-console.

####Random

Returns a `RandomGenerator` object, which may be used in the test code to generate random values. These values are repeatable on reruns of the tests so long as (a) the test assembly is not changed and (b) the same seed is used. The initial random seed used in any test run may be found in the XML result file and may be provided to a subsequent run on the command line.
