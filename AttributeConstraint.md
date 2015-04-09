**AttributeConstraint** tests for the existence of an attribute on a Type and then applies a constraint to that attribute.

####Constructor

```C#
AttributeConstraint(Type type, IConstraint baseConstraint)
```

####Syntax

```C#
Has.Attribute( typeof(TestFixtureAttribute) )...
Has.Attribute<TestFixtureAttribute>()...
```

####Example

```C#
Assert.That( anObject, Has.Attribute<DescriptionAttribute>().Property("Property").Property("Keys").Contains("Description"));
```

####See also...
 * [[AttributeExistsConstraint]]

####Examples of Use


```C#
Assert.That( someObject, Has.Attribute( typeof(TestFixtureAttribute) ));
Assert.That( someObject, Has.Attribute<TestFixtureAttribute>() );
```