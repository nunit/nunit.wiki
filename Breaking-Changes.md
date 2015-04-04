This page lists features present in NUnit 2.6, which are either removed in NUnit 3.0 or have had their behavior modified in a way that will break existing code.

####Attributes

|            Name                      |          Notes                                        |
|--------------------------------------|-------------------------------------------------------|
| **ExpectedExceptionAttribute**       | No longer supported. Use `Assert.Throws` or `Assert.That`. |
| **IgnoreAttribute**                  | The reason is now mandatory |
| **MTAThreadAttribute**               | No longer treated as `RequiresMTAAttribute`             |
| **RequiresMTAAttribute**             | Deprecated. Use `ApartmentAttribute`                    |
| **RequiresSTAAttribute**             | Deprecated. Use `ApartmentAttribute`                    |
| **STAThreadAttribute**               | No longer treated as `RequiresSTAAttribute`             | 
| **SubDirectoryContainsConstraint**   | No longer supported. Various alternatives are available.    |
| **SuiteAttribute**                   | No longer supported. |
| **TearDown** and **OneTimeTearDown** | There is a change to the logic by which teardown methods are called. See [[SetUp and TearDown]] for details. |
| **TestCaseAttribute**                | Named parameter `Result=` is no longer supported. Use `ExpectedResult=`. |
| **TestFixtureSetUpAttribute**        | Deprecated. Use `OneTimeSetUpAttribute'.  |
| **TestFixtureTearDownAttribute**     | Deprecated. Use `OneTimeTearDownAttribute'.  |

####Assertions and Constraints

|          Feature                     |          Notes                                        |
|--------------------------------------|-------------------------------------------------------|
| **Assert.IsNullOrEmpty**             | No longer supported. Use `Assert.That(..., Is.Null.Or.Empty)` |
| **Assert.IsNotNullOrEmpty**          | No longer supported. Use `Assert.That(..., Is.Not.Null.Or.Empty)` |
| **Is.InstanceOfType**                | No longer supported. Use `Is.InstanceOf`                    |
| **Is.StringStarting**                | Deprecated. Use `Does.StartWith` |
| **Is.StringContaining**              | Deprecated. Use `Does.Contain` |
| **Is.StringEnding**                  | Deprecated. Use `Does.EndWith` |
| **Is.StringMatching**                | Deprecated. Use `Does.Match` |
| **NullOrEmptyStringConstraint**      | No longer supported. See `Assert.IsNullOrEmpty` above   |
| **Text.All**                         | No longer supported. Use `Does.All` |
| **Text.Contains**                    | No longer supported. Use `Does.Contain` or `Contains.Substring` |
| **Text.DoesNotContain**              | No longer supported. Use `Does.Not.Contain` |
| **Text.StartsWith**                  | No longer supported. Use `Does.StartWith` |
| **Text.DoesNotStartWith**            | No longer supported. Use `Does.Not.StartWith` |
| **Text.EndsWith**                    | No longer supported. Use `Does.EndWith` |
| **Text.DoesNotEndWith**              | No longer supported. Use `Does.Not.EndWith` |
| **Text.Matches**                     | No longer supported. Use `Does.Match` |
| **Text.DoesNotMatch**                | No longer supported. Use `Does.Not.Match` |

####Other Framework Features

|          Feature                     |          Notes                                        |
|--------------------------------------|-------------------------------------------------------|
| **Addins**                           | No longer supported. See [[Addin Replacement in the Framework]]. |
| **CurrentDirectory**                 | No longer set to the directory containing the test assembly. Use `TestContext.TestDirectory` to locate that directory. |
| **SetUpFixture**                     | Now uses `OneTimeSetUpAttribute` and `OneTimeTearDownAttribute` to designate higher-level setup and teardown methods. `SetUpAttribute` and `TearDownAttribute` are no longer allowed. |

####Console Command-line Options

|            Name                      |          Notes                                        |
|--------------------------------------|-------------------------------------------------------|
