<p>These methods allow us to make assertions about the type of an object.</p>

```C#
Assert.IsInstanceOfType( Type expected, object actual );
Assert.IsInstanceOfType( Type expected, object actual, 
                         string message, params object[] parms );
Assert.IsInstanceOf&lt;T&gt;( object actual );
Assert.IsInstanceOf&lt;T&gt;( object actual, 
                        string message, params object[] parms );
				
Assert.IsNotInstanceOfType( Type expected, object actual );
Assert.IsNotInstanceOfType( Type expected, object actual, 
                            string message, params object[] parms );
Assert.IsNotInstanceOf&lt;T&gt;( object actual );
Assert.IsNotInstanceOf&lt;T&gt;( object actual, 
                           string message, params object[] parms );
			
Assert.IsAssignableFrom( Type expected, object actual );
Assert.IsAssignableFrom( Type expected, object actual, 
                         string message, params object[] parms );
Assert.IsAssignableFrom&lt;T&gt;( object actual );
Assert.IsAssignableFrom&lt;T&gt;( object actual, 
                            string message, params object[] parms );
				
Assert.IsNotAssignableFrom( Type expected, object actual );
Assert.IsNotAssignableFrom( Type expected, object actual, 
                            string message, params object[] parms );
Assert.IsNotAssignableFrom&lt;T&gt;( object actual );
Assert.IsNotAssignableFrom&lt;T&gt;( object actual, 
                               string message, params object[] parms );
```

<h4>See also...</h4>
 * [[Type Constraints]]

