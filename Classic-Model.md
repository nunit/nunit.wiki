The classic Assert model uses a separate method to express each 
individual assertion of which it is capable.
   
Here's a simple assert using the classic model:

```C#
      StringAssert.AreEqualIgnoringCase( "Hello", myString );
```
   
The Assert class provides the most commonly used assertions.
For convenience of presentation, we group Assert methods as follows:
 * [[Equality Asserts]]
 * [[Identity Asserts]]
 * [[Comparison Asserts]]
 * [[Type Asserts]]
 * [[Condition Asserts]]
 * [[Exception Asserts]]
 * [[Assert.Pass]]
 * [[Assert.Fail]]
 * [[Assert.Ignore]]
 * [[Assert.Inconclusive]]
 
Beyond the basic facilities of Assert, additional assertions are provided by 
the following classes:
 * [[String Assert]]
 * [[Collection Assert]]
 * [[File Assert]]
 * [[Directory Assert]]

####See also... 
 * [[Constraint Model]]
