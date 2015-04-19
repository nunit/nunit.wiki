String constraints perform tests that are specific to strings.
Attempting to test a non-string value with a string constraint
is an error and gives an exception.
   
**Is.StringStarting**, **Is.StringContaining**, **Is.StringEnding** and **Is.StringMatching** are deprecated in NUnit 3.0 and will be removed in a future version. They have been replaced with **Does.StartWith**, **Does.Contain**, **Does.EndWith** and **Does.Match**.

**Constains.Substring** has also been deprecated in NUnit 3.0 in favor of <b>Does.Contain</b> _[Ed.: Check]_
 
<h3>SubstringConstraint</h3>  

<h4>Action</h4>
Tests for a substring.

<h4>Constructor</h4>
```C#
SubstringConstraint(string expected)
```

<h4>Syntax</h4>
```C#
Does.Contain(string expected)
```

<h4>Modifiers</h4>
```C#
...IgnoreCase
```

<h4>Examples of Use</h4>
```C#
string phrase = "Make your tests fail before passing!"

Assert.That( phrase, Does.Contain( "tests fail" ) );
Assert.That( phrase, Does.Not.Contain( "tests pass" ) );
Assert.That( phrase, Does.Contain( "make" ).IgnoreCase );
```

<h3>StartsWithConstraint</h3>

<h4>Action</h4>
Tests for an initial string.

<h4>Constructor</h4>
```C#
StartsWithConstraint(string expected)
```

<h4>Syntax</h4>
```C#
Does.StartWith(string expected)
StartsWith(string expected)
```

<h4>Modifiers</h4>
```C#
...IgnoreCase
```

<h4>Examples of Use</h4>
```C#
string phrase = "Make your tests fail before passing!"

Assert.That( phrase, Does.StartWith( "Make" ) );
Assert.That( phrase, Does.Not.StartWith( "Break" ) );
Expect( phrase, StartsWith( "Make" ) );
```

<h4>Notes</h4>

1. **StartsWith** may appear only in the body of a constraint 
   expression or when the inherited syntax is used.


<h3>EndsWithConstraint</h3>

<h4>Action</h4>
Tests for an ending string.

<h4>Constructor</h4>
```C#
EndsWithConstraint(string expected)
```

<h4>Syntax</h4>
```C#
Does.EndWith(string expected)
EndsWith(string expected)
```

<h4>Modifiers</h4>
```C#
...IgnoreCase
```

<h4>Examples of Use</h4>
```C#
string phrase = "Make your tests fail before passing!"

Assert.That( phrase, Does.EndWith( "!" ) );
Assert.That( phrase, Does.EndWith( "PASSING!" ).IgnoreCase );
Expect( phrase, EndsWith( "!" ) );
```

<h4>Notes</h4>
1. <b>EndsWith</b> may appear only in the body of a constraint 
   expression or when the inherited syntax is used.

<h3>RegexConstraint</h3>

<h4>Action</h4>
Tests that a pattern is matched.

<h4>Constructor</h4>
```C#
RegexConstraint(string pattern)
```

<h4>Syntax</h4>
```C#
Does.Match(string pattern)
Matches(string pattern)
```

<h4>Modifiers</h4>
```C#
...IgnoreCase
```

<h4>Examples of Use</h4>
```C#
string phrase = "Make your tests fail before passing!"

Assert.That( phrase, Does.Match( "Make.*tests.*pass" ) );
Assert.That( phrase, Does.Not.Match( "your.*passing.*tests" ) );
Expect( phrase, Matches( "Make.*pass" ) );
```

<h4>Notes</h4>
1. <b>Matches</b> may appear only in the body of a constraint 
   expression or when the inherited syntax is used.
