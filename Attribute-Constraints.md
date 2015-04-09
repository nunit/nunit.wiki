Attribute constraints are used to test for the existence of attributes on
classes, methods, properties, etc.

###AttributeConstraint &amp; AttributeExistsConstraint</h3>

####Action

Tests for the existence of an attribute. The differences between the two constraints are in their position in the syntax.

####Constructor

```C#
AttributeConstraint(Type type, IConstraint baseConstraint)
AttributeExistsConstraint(Type type)
```

####Syntax

```C#
Has.Attribute( typeof(TestFixtureAttribute) )
Has.Attribute&lt;TestFixtureAttribute&gt;()
```


####Examples of Use


```C#
Assert.That( someObject, Has.Attribute( typeof(TestFixtureAttribute) ));
Assert.That( someObject, Has.Attribute&lt;TestFixtureAttribute&gt;() ));
```