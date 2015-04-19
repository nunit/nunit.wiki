Collection constraints perform tests that are specific to collections.
Although they are called "Collection" constraints, they can work with 
any object that implements IEnumerable.

Use of an improper argument type gives an error rather than a failure, 
so that negated constraints will not appear to succeed. For example, 
both of the following statements give an error result because '5'
does not implement IEnumerable.

```C#
int[] iarray = new int[] { 1, 2, 3 };
Assert.That( 5, Is.SubsetOf( iarray ) );
Assert.That( 5, Is.Not.SubsetOf( iarray ) );
```

<h3>AllItemsConstraint</h3>

<h4>Action</h4>

Applies a constraint to each item in a collection, succeeding only if all of them succeed.

<h4>Constructor</h4>

```C#
AllItemsConstraint(Constraint itemConstraint)
```

<h4>Syntax</h4>

```C#
Is.All...
Has.All...
```

<h4>Examples of Use</h4>

```C#
int[] iarray = new int[] { 1, 2, 3 };
string[] sarray = new string[] { "a", "b", "c" };
Assert.That( iarray, Is.All.Not.Null );
Assert.That( sarray, Is.All.InstanceOf<string>() );
Assert.That( iarray, Is.All.GreaterThan(0) );
Assert.That( iarray, Has.All.GreaterThan(0) );
```

<h3>SomeItemsConstraint</h3>

<h4>Action</h4>

Applies a constraint to each item in a collection, succeeding if at least one of them succeeds.

<h4>Constructor</h4>

```C#
SomeItemsConstraint(Constraint itemConstraint)
```

<h4>Syntax</h4>
```C#
Has.Some...
```

<h4>Examples of Use</h4>

```C#
int[] iarray = new int[] { 1, 2, 3 };
string[] sarray = new string[] { "a", "b", "c" };
Assert.That( iarray, Has.Some.GreaterThan(2) );
Assert.That( sarray, Has.Some.Length(1) );
```

<h3>ExactCountConstraint</h3>

<h4>Action</h4>

Applies a constraint to each item in a collection, succeeding if the specified number of items succeed.

<h4>Constructor</h4>

```C#
ExactCountConstraint(int expectedCount, Constraint itemConstraint)
```

<h4>Syntax</h4>

```C#
Has.Exactly(int expectedCount)...
```

<h4>Examples of Use</h4>

```C#
int[] array = new int[] { 1, 2, 3 };
Assert.That( array, Has.Exactly(1).EqualTo(3) );
Assert.That( array, Has.Exactly(2).GreaterThan(1) );
Assert.That( array, Has.Exactly(3).LessThan(100) );
```

<h3>NoItemConstraint</h3>

<h4>Action</h4>

Applies a constraint to each item in a collection, succeeding only if all of them fail.

<h4>Constructor</h4>

```C#
NoItemConstraint(Constraint itemConstraint)
```

<h4>Syntax</h4>
```C#
Has.None...
Has.No...
```

<h4>Examples of Use</h4>

```C#
int[] iarray = new int[] { 1, 2, 3 };
string[] sarray = new string[] { "a", "b", "c" };
Assert.That( iarray, Has.None.Null );
Assert.That( iarray, Has.No.Null );
Assert.That( sarray, Has.None.EqualTo("d") );
Assert.That( iarray, Has.None.LessThan(0) );
```

<h3>UniqueItemsConstraint</h3>

<h4>Action</h4>

Tests that a collection contains only unique items.

<h4>Constructor</h4>

```C#
UniqueItemsConstraint()
```

<h4>Syntax</h4>

```C#
Is.Unique
```

<h4>Example of Use</h4>

```C#
string[] sarray = new string[] { "a", "b", "c" };
Assert.That( sarray, Is.Unique );
```

<h3>CollectionContainsConstraint</h3>

<h4>Action</h4>

Tests that a collection contains an object.

<h4>Constructor</h4>

```C#
CollectionContainsConstraint( object )
```

<h4>Syntax</h4>

```C#
Has.Member( object )
Contains.Item( object )
Does.Contain( object )
```

<h4>Modifiers</h4>

```C#
...Using(IComparer comparer)
...Using&lt;t&gt;(IComparer&lt;T&gt; comparer)
...Using&lt;t&gt;(Comparison&lt;T&gt; comparer)
```

<h4>Examples of Use</h4>

```C#
int[] iarray = new int[] { 1, 2, 3 };
string[] sarray = new string[] { "a", "b", "c" };
Assert.That( iarray, Has.Member(3) );
Assert.That( sarray, Has.Member("b") );
Assert.That( sarray, Contains.Item("c") );
Assert.That( sarray, Has.No.Member("x") );    
Assert.That( iarray, Does.Contain(3) );
```

<h4>Notes</h4>

1. For references, <b>Has.Member</b> uses object equality to find a member in a
   collection. To check for an object equal to an item the collection, use
   <b>Has.Some.EqualTo(...)</b>.

<h3>CollectionEquivalentConstraint</h3>

<h4>Action</h4>

Tests that two collections are equivalent - that they contain
the same items, in any order.

<h4>Constructor</h4>

```C#
CollectionEquivalentConstraint( IEnumerable other )
```

<h4>Syntax</h4>

```C#
Is.EquivalentTo( IEnumerable other )
```

<h4>Examples of Use</h4>

```C#
int[] iarray = new int[] { 1, 2, 3 };
string[] sarray = new string[] { "a", "b", "c" };
Assert.That( new string[] { "c", "a", "b" }, Is.EquivalentTo( sarray ) );
Assert.That( new int[] { 1, 2, 2 }, Is.Not.EquivalentTo( iarray ) );
```

<h4>Notes</h4>

1. To compare collections for equality, use Is.EqualTo().

<h3>CollectionSubsetConstraint</h3>

<h4>Action</h4>

Tests that one collection is a subset of another.

<h4>Constructor</h4>

```C#
CollectionSubsetConstraint( ICollection )
```

<h4>Syntax</h4>

```C#
Is.SubsetOf( IEnumerable )
```

<h4>Example of Use</h4>

```C#
int[] iarray = new int[] { 1, 2, 3 };
Assert.That( new int[] { 1, 3 }, Is.SubsetOf( iarray ) );
```

<h3>CollectionOrderedConstraint</h3>

<h4>Action</h4>

Tests that a collection is ordered.

<h4>Constructor</h4>

```C#
CollectionOrderedConstraint()
```

<h4>Syntax</h4>

```C#
Is.Ordered
```

<h4>Modifiers</h4>

```C#
...Descending
...By(string propertyName)
...Using(IComparer comparer)
...Using&lt;T&gt;(IComparer&lt;T&gt; comparer)
...Using&lt;T&gt;(Comparison&lt;T&gt; comparer)
```

<h4>Examples of Use</h4>

```C#
int[] iarray = new int[] { 1, 2, 3 };
string[] sarray = new string[] { "c", "b", "a" };
string[] sarray2 = new string[] ( "a", "aa", "aaa" );
Assert.That( iarray, Is.Ordered );
Assert.That( sarray, Is.Ordered.Descending );
Assert.That( sarray2, Is.Ordered.By("Length");
```

<h4>Notes</h4>

1. Modifiers may be combined and may appear in any order. If the
   same modifier is used more than once, the result is undefined.
