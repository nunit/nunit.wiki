The console command-line allows you to specify a filter, which will select which tests are executed. This is done using the --where option, followed by an expression in NUnit's Test Selection Language (TSL), a simple domain-specific language designed for this purpose.

####Simple Expressions

Simple Expressions are essentially comparisons, consisting of a key word or property name on the left-hand side, an operator and some constant value on the right-hand side. Here are some examples:

```
  cat == Data
  test =~ /TestCaseAttributeTest/
  method == SomeMethodName
  cat != Slow
  Priority == High
```

The following key words are recognized on the left-hand side of the comparison:
  * `test` - The full test name as assigned by NUnit, e.g. My.Name.Space.TestFixture.TestMethod(5)
  * `name` - The test name assigned by NUnit, e.g. TestMethod(5)
  * `class` - The full name of the class containing the test, e.g. My.Name.Space.TestFixture
  * `method` - The name of the method, e.g. TestMethod
  * `id` - The id NUnit assigned to the test, e.g. 1-1014
  * `cat` - A category assigned to the test, e.g. SmokeTests

If the left-hand side of the comparison does not consist of a key word, it is treated as the name of a property on the test whose value is to be checked.

The following operators are supported
 * `==` to test for equality - a single equal sign (`=`) may be used as well and has the same meaning
 * `!=` to test for inequality
 * `=~` to match a regular expression
 * `!~` to not match a regular expression

The right-hand side of the comparison may be a sequence of non-blank, non-special characters or a quoted string. Quoted strings may be surrounded by single quotes (`'`), double quotes (`"`) or slashes (`/`) and may contain any character except the quote character used to delimit them. If it is necessary to include the quote character in the string, it may be escaped using a backslash (\) as may the backslash itself should you need to include one. The following expressions all do the same thing:

```
  test =~ /TestCaseAttributeTest/
  test =~ "TestCaseAttributeTest"
  test =~ 'TestCaseAttributeTest'
  test =~ TestCaseAttributeTest
  test=~TestCaseAttributeTest
```

####Compound Expressions

Simple expressions may be combined using logical and, logical or, parentheses or negation operators.

Logical and is expressed as `&&`, `&` or `and`. Logical or is expressed as `||`, `|`, or `or`. The negation operator is `!` and may only appear before a left parenthesis. The letter variants, `and` and `or`, are provided for use on the command-line in systems that give `&` and `|` a special meaning.

The following are valid compound expressions:

```
  test == "My.Namespace" and cat == Urgent
  test == "My.Namespace" and (cat == Urgent or Priority == High)
  test == "My.Namespace" and (cat == Urgent or Priority == High)
  method =~ /Source.*Test/ and class =~ "My.Namespace.ClassName"
```

####Usage on the Command Line

Because TSL contains special characters and may contain blank spaces, you will usually want to put the expression in quotes on the command line. Consequently, any strings within the TSL expression will most likely need to use an alternate quote character. For example:

````
  nunit-console test.dll --where "method =~ /Source.*Test/ && class =~ 'My.Namespace.Classname'"
````
