Comparison constraints are able to test whether one value
is greater or less than another. Comparison constraints work
on numeric values, as well as other objects that implement the
<b>IComparable</b> or <b>IComparable&lt;T&gt;</b> interface.

You may supply your own comparison
algorithm through the <b>Using</b> modifier.

<h3>GreaterThanConstraint</h3>

<h4>Action</h4>
Tests that one value is greater than another.

<h4>Constructor</h4>
```C#
GreaterThanConstraint(object expected)
```

<h4>Syntax</h4>
```C#
Is.GreaterThan(object expected)
Is.Positive // Equivalent to Is.GreaterThan(0)
```

<h4>Modifiers</h4>
```C#
...Using(IComparer comparer)
...Using<T>(IComparer&lt;T&gt; comparer)
...Using<T>(Comparison&lt;T&gt; comparer)
```

<h4>Examples of Use</h4>
```C#
Assert.That(7, Is.GreaterThan(3));
Assert.That(myOwnObject, 
    Is.GreaterThan(theExpected).Using(myComparer));
Assert.That(42, Is.Positive);
```

<h3>GreaterThanOrEqualConstraint</h3>

<h4>Action</h4>
Tests that one value is greater than or equal to another.

<h4>Constructor</h4>
```C#
GreaterThanOrEqualConstraint(object expected)
```

<h4>Syntax</h4>
```C#
Is.GreaterThanOrEqualTo(object expected)
Is.AtLeast(object expected)
```

<h4>Modifiers</h4>
```C#
...Using(IComparer comparer)
...Using<T>(IComparer&lt;T&gt; comparer)
...Using<T>(Comparison&lt;T&gt; comparer)
```

<h4>Examples of Use</h4>
```C#
Assert.That(7, Is.GreaterThanOrEqualTo(3));
Assert.That(7, Is.AtLeast(3));
Assert.That(7, Is.GreaterThanOrEqualTo(7));
Assert.That(7, Is.AtLeast(7));
Assert.That(myOwnObject, 
    Is.GreaterThanOrEqualTo(theExpected).Using(myComparer));
```

<h3>LessThanConstraint</h3>

<h4>Action</h4>
Tests that one value is less than another.

<h4>Constructor</h4>
```C#
LessThanConstraint(object expected)
```

<h4>Syntax</h4>
```C#
Is.LessThan(object expected)
Is.Negative // Equivalent to Is.LessThan(0)
```

<h4>Modifiers</h4>
```C#
...Using(IComparer comparer)
...Using<T>(IComparer&lt;T&gt; comparer)
...Using<T>(Comparison&lt;T&gt; comparer)
```

<h4>Examples of Use</h4>
```C#
Assert.That(3, Is.LessThan(7));
Assert.That(myOwnObject, 
    Is.LessThan(theExpected).Using(myComparer));
Assert.That(-5, Is.Negative);
```

<h3>LessThanOrEqualConstraint</h3>

<h4>Action</h4>
Tests that one value is less than or equal to another.

<h4>Constructor</h4>
```C#
LessThanOrEqualConstraint(object expected)
```

<h4>Syntax</h4>
```C#
Is.LessThanOrEqualTo(object expected)
Is.AtMost(object expected)
```

<h4>Modifiers</h4>
```C#
...Using(IComparer comparer)
...Using<T>(IComparer&lt;T&gt; comparer)
...Using<T>(Comparison&lt;T&gt; comparer)
```

<h4>Examples of Use</h4>
```C#
Assert.That(3, Is.LessThanOrEqualTo(7));
Assert.That(3, Is.AtMost(7));
Assert.That(3, Is.LessThanOrEqualTo(3));
Assert.That(3, Is.AtMost(3));
Assert.That(myOwnObject, 
    Is.LessThanOrEqualTo(theExpected).Using(myComparer));
```

<h3>RangeConstraint</h3>

<h4>Action</h4>

<h4>Constructor</h4>
```C#
RangeConstraint(IComparable from, IComparable to)
```

<h4>Syntax</h4>
```C#
Is.InRange(IComparable from, IComparable to)
```

<h4>Modifiers</h4>
```C#
...Using(IComparer comparer)
...Using<T>(IComparer&lt;T&gt; comparer)
...Using<T>(Comparison&lt;T&gt; comparer)
```

<h4>Examples of Use</h4>
```C#
int[] iarray = new int[] { 1, 2, 3 }

Assert.That( 42, Is.InRange(1, 100) );
Assert.That( iarray, Is.All.InRange(1, 3) );
Assert.That(myOwnObject, 
    Is.InRange(lowExpected, highExpected).Using(myComparer));
```
