Type constraints perform tests that are specific to Types.

<h3>ExactTypeConstraint</h3>

<h4>Action</h4>

Tests that an object is an exact Type

<h4>Constructor</h4>

```C#
ExactTypeConstraint( Type )
```

<h4>Syntax</h4>

```C#
Is.TypeOf( Type )
Is.TypeOf<T>()
```

<h4>Examples of Use</h4>

```C#
Assert.That("Hello", Is.TypeOf(typeof(string)));
Assert.That("Hello", Is.Not.TypeOf(typeof(int)));

Assert.That("World", Is.TypeOf<string>();
```

<h3>InstanceOfTypeConstraint</h3>

<h4>Action</h4>

Tests that an object is of the type supplied or a derived type

<h4>Constructor</h4>

```C#
InstanceOfTypeConstraint( Type )
```

<h4>Syntax</h4>

```C#
Is.InstanceOf( Type )
Is.InstanceOf<T>()
```

<h4>Examples of Use</h4>

```C#
Assert.That("Hello", Is.InstanceOf(typeof(string)));
Assert.That(5, Is.Not.InstanceOf(typeof(string)));

Assert.That(5, Is.Not.InstanceOf<string>());
```

<h3>AssignableFromConstraint</h3>

<h4>Action</h4>

Tests that one type is assignable from another

<h4>Constructor</h4>

```C#
AssignableFromConstraint( Type )
```

<h4>Syntax</h4>

```C#
Is.AssignableFrom( Type )
Is.AssignableFrom<T>()
```

<h4>Examples of Use</h4>

```C#
Assert.That( "Hello", Is.AssignableFrom(typeof(string)));
Assert.That( 5, Is.Not.AssignableFrom(typeof(string)));
```

<h3>AssignableToConstraint</h3>

<h4>Action</h4>

Tests that one type is assignable to another

<h4>Constructor</h4>

```C#
AssignableToConstraint( Type )
```

<h4>Syntax</h4>

```C#
Is.AssignableTo( Type )
Is.AssignableTo<T>()
```

<h4>Examples of Use</h4>

```C#
Assert.That( "Hello", Is.AssignableTo(typeof(object)));
Assert.That( 5, Is.Not.AssignableTo(typeof(string)));
```