`SamePathConstraint` tests that two paths are equivalent.

<h4>Constructor</h4>
```C#
SamePathConstraint( string expectedPath )
```

<h4>Syntax</h4>
```C#
Is.SamePath( string expectedPath )
```

<h4>Modifiers</h4>
```C#
...IgnoreCase
...RespectCase
```

<h4>Examples of Use</h4>
```C#
Assert.That( "/folder1/./junk/../folder2", 
	Is.SamePath( "/folder1/folder2" ) );
Assert.That( "/folder1/./junk/../folder2/x", 
	Is.Not.SamePath( "/folder1/folder2" ) );

Assert.That( @"C:\folder1\folder2",
	Is.SamePath( @"C:\Folder1\Folder2" ).IgnoreCase );
Assert.That( "/folder1/folder2",
	Is.Not.SamePath( "/Folder1/Folder2" ).RespectCase );
```

###See also...
 * [[SubPathConstraint]]
 * [[SamePathOrUnderConstraint]]