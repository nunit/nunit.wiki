<p>The Explicit attribute causes a test or test fixture to be ignored unless it is 
	explicitly selected for running. The test or fixture will be run if it is 
	selected in the gui, if its name is specified on the console runner command 
	line as the fixture to run or if it is included by use of a Category filter.</p>

<p>An optional string argument may be used to give the reason for marking
   the test Explicit.</p>

<p>If a test or fixture with the Explicit attribute is encountered in the course of 
	running tests, it is skipped unless it has been specifically selected by one
	of the above means. The test does not affect the outcome of the run at all:
	it is not considered as ignored and is not even counted in the total number
	of tests. In the gui, the tree node for the test remains gray and the
	status bar color is not affected.</p>
	
<blockquote><i><b>Note:</b> In versions of NUnit prior to 2.4, these tests were
    shown as ignored.</i></blockquote>

<h4>Test Fixture Syntax</h4>
#####C\# #####
```C#
namespace NUnit.Tests
{
  using System;
  using NUnit.Framework;

  [TestFixture, Explicit]
  public class ExplicitTests
  {
    // ...
  }
}
```

#####Visual Basic
```vb
Imports System
Imports Nunit.Framework

Namespace Nunit.Tests

  &lt;TestFixture(), Explicit()&gt;
  Public Class ExplicitTests
    &#39; ...
  End Class
End Namespace
```
#####C++
```C++
using namespace System;
using namespace NUnit::Framework;

namespace NUnitTests
{
  [TestFixture]
  [Explicit]
  public __gc class ExplicitTests
  {
    // ...
  };
}

#include &quot;cppsample.h&quot;

namespace NUnitTests {
  // ...
}
```

<h4>Test Syntax</h4>

#####C# #####
```C#
namespace NUnit.Tests
{
  using System;
  using NUnit.Framework;

  [TestFixture]
  public class SuccessTests
  {
    [Test, Explicit]
    public void ExplicitTest()
    { /* ... */ }
}
```

#####Visual Basic
```vb
Imports System
Imports Nunit.Framework

Namespace Nunit.Tests

  &lt;TestFixture()&gt;
  Public Class SuccessTests
    &lt;Test(), Explicit()&gt; Public Sub ExplicitTest()
      &#39; ...
    End Sub
  End Class
End Namespace
```

#####C++
```c++
#using &lt;Nunit.Framework.dll&gt;
using namespace System;
using namespace NUnit::Framework;

namespace NUnitTests
{
  [TestFixture]
  public __gc class SuccessTests
  {
    [Test][Explicit] void ExplicitTest();
  };
}

#include &quot;cppsample.h&quot;

namespace NUnitTests {
  // ...
}
```
