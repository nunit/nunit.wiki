<h2>Identity Asserts</h2>

<p>
    <b>Assert.AreSame</b> and <b>Assert.AreNotSame</b> tests that the two arguments
    reference the same object.
</p>

```C#
Assert.AreSame( object expected, object actual );
Assert.AreSame( object expected, object actual,
                string message, params object[] parms );

Assert.AreNotSame( object expected, object actual );
Assert.AreNotSame( object expected, object actual, 
                   string message, params object[] parms );
```

<p>
    <b>Assert.Contains</b> is used to test whether an object is contained in a
    collection.
</p>

```C#
Assert.Contains( object anObject, IList collection );
Assert.Contains( object anObject, IList collection,
                 string message, params object[] parms );
```

<h4>See also...</h4>
 * [[SameAs Constraint]]
