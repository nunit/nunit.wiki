**TestCaseSourceAttribute** is used on a parameterized test method to
identify the source from which the required arguments will be provided.
The attribute constructor takes three different forms and each is used slightly differently.

Consider a test of the divide operation, taking three arguments: the numerator, the denominator and the expected result. We can specify the test and it's data using one of the forms of **TestCaseSourceAttribute**:

######Form 1 - [TestCaseSource(string sourceName)]

```C#
public class MyTestClass
{
    [TestCaseSource("DivideCases)]
    public void DivideTest(int n, int d, int q)
    {
        Assert.AreEqual( q, n / d );
    }

    static object [] DivideCases {
        new object[] { 12, 3, 4 },
        new object[] { 12, 2, 6 },
        new object[] { 12, 4, 3 }
    };
}
```

######Form 2 - [TestCaseSource(Type sourceType, string sourceName)]

```C#
public class MyTestClass
{
    [TestCaseSource(typeof(AnotherClass), "DivideCases)]
    public void DivideTest(int n, int d, int q)
    {
        Assert.AreEqual( q, n / d );
    }
}

class AnotherClass
{
    static object [] DivideCases {
        new object[] { 12, 3, 4 },
        new object[] { 12, 2, 6 },
        new object[] { 12, 4, 3 }
    };
}
```

######Form 3 - [TestCaseSource(Type sourceType)]

```C#
public class MyTestClass
{
    [TestCaseSource(typeof(DivideCases))]
    public void DivideTest(int n, int d, int q)
    {
        Assert.AreEqual( q, n / d );
    }
}

class DivideCases : IEnumerable
{
    public IEnumerator GetEnumerator()
    {
        yield return new object[] { 12, 3, 4 };
        yield return new object[] { 12, 2, 6 };
        yield return new object[] { 12, 4, 3 };
    }
}
```

The Type argument in this form represents the class that provides test cases.
It must have a default constructor and implement <b>IEnumerable</b>. The enumerator
should return test case data appropriate for the test method on which the attribute appears.

TestCaseSourceAttribute supports one named parameter:

 * **Category** is used to assign one or more categories to every test case returned from this source.

####Constructing Test Cases

In constructing tests, NUnit uses each item returned by
the enumerator as follows:

1. If it is an object implementing `NUnit.Framework.ITestCaseData`, 
   its properties are used to provide the test case.

2. If the test has a single argument and the returned value matches the type of
   that argument it is used directly.

3. If it is an <b>object[]</b>, its members are used to provide
   the arguments for the method, as in this example, which returns
   arguments from a named static field.

   ```C#
   [Test, TestCaseSource("DivideCases")]
   public void DivideTest(int n, int d, int q)
   {
       Assert.AreEqual( q, n / d );
   }

   static object[] DivideCases =
   {
       new object[] { 12, 3, 4 },
       new object[] { 12, 2, 6 },
       new object[] { 12, 4, 3 } 
   };
   ```

4. If it is an array of some other type, NUnit can use it provided
   that the arguments to the method are all of that type. For example,
   the above code could be modified to make the three nested arrays 
   of type int[].

5. If anything else is returned, it is used directly as the sole 
   argument to the method. This allows NUnit to give an error message
   in cases where the method requires a different number arguments or
   an argument of a different type.

   This can also eliminate a bit of extra typing by the programmer, 
   as in this example:

   ```C#
   static int[] EvenNumbers = new int[] { 2, 4, 6, 8 };

   [Test, TestCaseSource("EvenNumbers")]
   public void TestMethod(int num)
   {
       Assert.IsTrue( num % 2 == 0 );
   }
   ```

####Notes:

1. It is recommended that the SourceType not be the same as the test fixture class. It may be a nested class, however, and probably should be if the data is only used within that fixture.

2. A generic IEnumerable and IEnumerator may be used but NUnit will actually deal with the underlying IEnumerator in the current release.

3. The GetEnumerator method may use yield statements or simply return the enumerator for an array or other collection held by the class.

####Deprecated Forms

In addition to the form used above, two additional forms are supported. They are marked as Obsolete and shouldn't be used in new work since they won't be supported in the future.


If a **sourceType** is specified, it represents the class that provides
the test cases. It must have a default constructor.

If <b>sourceType</b> is not specified, the class containing the test
method is used. NUnit will construct it using its default constructor,
which must be present.

The <b>sourceName</b> argument represents the name of the source used
to provide test cases. It has the following characteristics:

 * It may be a field, property or method.
 * It may be either an instance or a static member.
 * It must return an IEnumerable or a type that implements IEnumerable.
 * The individual items returned by the enumerator must be compatible
   with the signature of the method on which the attribute appears,
   as described above.

####TestCaseData Class

Although any object implementing <b>ITestCaseData</b> may be used to
provide extended test case information, NUnit provides the <b>TestCaseData</b> 
class for this purpose. The following example returns <b>TestCaseData</b> 
instances from a data source in a separately defined class.

```C#
[TestFixture]
public class MyTests
{
  [Test,TestCaseSource(typeof(MyFactoryClass),"TestCases")]
  public int DivideTest(int n, int d)
  {
    return n/d;
  }
	
  ...
}

public class MyFactoryClass
{
  public static IEnumerable TestCases
  {
    get
    {
      yield return new TestCaseData( 12, 3 ).Returns( 4 );
      yield return new TestCaseData( 12, 2 ).Returns( 6 );
      yield return new TestCaseData( 12, 4 ).Returns( 3 );
      yield return new TestCaseData( 0, 0 )
        .SetName("DivideByZero")
        .SetDescription("An exception is expected");
    }
  }  
}
```

This example uses the fluent interface supported by <b>TestCaseData</b>
to make the program more readable. The last yield statement above  is equivalent to

```C#
      TestCaseData data = new TestCaseData(0,0);
      data.TestName = "DivideByZero";
      data.Description = "An exception is expected";
      yield return data;
```

**TestCaseData** supports the following properties
and methods, which may be appended to an instance in any order.

 * **Explicit()** or **Explicit(string) causes the test case to be marked explicit, optionally specifiing the reason for doing so.

 * **Ignore(string)** causes the test case to be ignored and specifies the reason, which is required.

 * **Returns** specifies the expected result to be returned from the method, which must have a compatible return type.

 * **SetCategory(string)** applies a category to the test.

 * **SetDescription(string)** sets the description property of the test.

 * **SetName(string)** provides a name for the test. If not specified, a name is generated based on the method name and the arguments provided.

 * **SetProperty(string, string)**, **SetProperty(string, int)** and **SetProperty(string, double)** apply a named property and value to the test.

####Order of Execution

Individual test cases are 
executed in the order in which NUnit discovers them. This order does <b>not</b>
follow the lexical order of the attributes and will often vary between different
compilers or different versions of the CLR.
   
As a result, when <b>TestCaseSourceAttribute</b> appears multiple times on a 
method or when other data-providing attributes are used in combination with 
<b>TestCaseSourceAttribute</b>, the order of the test cases is undefined.

However, when a single <b>TestCaseSourceAttribute</b> is used by itself, 
the order of the tests follows exactly the order in which the test cases 
are returned from the source.
   
####Note on Object Construction

NUnit locates the test cases at the time the tests are loaded, creates
instances of each class with non-static sources and builds a list of 
tests to be executed. Each source object is only created once at this
time and is destroyed after all tests are loaded. No communication is
possible between these two phases.

For parameterized fixtures using one of the deprecated forms, the default 
constructor must be specified explicitly in addition to the parameterized 
constructor. The default constructor is used at the time tests are loaded 
and the parameterized constructor at the time the test is run.

