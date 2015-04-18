The SetUICulture attribute is used to set the current UI Culture for the duration
of a test. It may be specified at the level of a test or a fixture. The UI culture
remains set until the test or fixture completes and is then reset to its original
value. If you wish to use the current culture setting to decide whether to run
a test, use the Culture attribute instead of this one.
	
Only one culture may be specified. Running a test under
multiple cultures is a planned future enhancement. At this time, you can 
achieve the same result by factoring out your test code into a private method 
that is called by each individual test method.

<h4>Examples:</h4>

```C#
namespace NUnit.Tests
{
  using System;
  using NUnit.Framework;

  [TestFixture]
  [SetUICulture("fr-FR")]
  public class FrenchCultureTests
  {
    // ...
  }
}
```

<pre class="prettyprint vb">Imports System
Imports Nunit.Framework

Namespace Nunit.Tests

  &lt;TestFixture(), SetUICulture(&quot;fr-FR&quot;)&gt;
  Public Class FrenchCultureTests
    &#39; ...
  End Class
End Namespace
</pre>

<pre class="prettyprint mc">#using &lt;Nunit.Framework.dll&gt;
using namespace System;
using namespace NUnit::Framework;

namespace NUnitTests
{
  [TestFixture]
  [SetUICulture(&quot;fr-FR&quot;)]
  public __gc class FrenchCultureTests
  {
    // ...
  };
}

#include &quot;cppsample.h&quot;

namespace NUnitTests {
  // ...
}
</pre>

<pre class="prettyprint js">package NUnit.Tests;

import System.*;
import NUnit.Framework.TestFixture;


/** @attribute NUnit.Framework.TestFixture() */
/** @attribute NUnit.Framework.SetUICulture(&quot;fr-FR&quot;) */
public class FrenchCultureTests
{
  // ...
}
</pre>
</div>

<h4>See also...</h4>
<ul>
<li><?php echo nunit_doc_link("culture", "CultureAttribute") ?>
<li><?php echo nunit_doc_link("setCulture", "SetCultureAttribute") ?>
</ul>
