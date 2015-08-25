NUnit is intended to be extensible. We can't do everything for everybody but we want to make it reasonably easy to extend NUnit. In many cases, users will be able to implement a special feature outside of our scope by simply creating a new attribute that embeds the required logic. In other cases, particularly in extending the engine, we rely on a plugin-architecture.

####Framework Extensibility

NUnit 2.4 introduced `addins`, which allowed a knowledgeable user to extend the framework by adding new test types, handling events, etc. This approach to extending the framework continued in use through NUnit 2.6.4, the final release of NUnit V2.

In NUnit 3.0, the functions provided by these `addins` are being taken over by the use of [[Custom Attributes]]. This approach is much simpler than the original approach and we think it will promote a great deal of user innovation in extending NUnit. NUnit 3.0 attributes are generally active. That is, they contain code to perform the function they call for rather than simply serving as markers to be interpreted by the runner.

Other approaches to extending the framework in NUnit V2 continue to be available. [[Custom Constraints]] associated fluent syntax may be created by users.  [[Custom Asserts]] are, for the most part, no longer needed, but may be created if desired.

####Engine Extensibility

The NUnit Test Engine uses a plugin architecture to allow new functionality to be added by third parties. We originally planned to use `Mono.Addins` for this purpose and did so in the first betas. Because `Mono.Addins` no longer supports .NET 2.0, we were using a modified version that we created ourselves and which we would have to maintain in the future. Since `Mono.Addins` has many more features than we expect to use we decided to return to a custom plugin architecture.

The NUnit 3.0 [[Engine Extensibility]] model is essentially based on the NUnit V2 addin design with a number of improvements, primarily inspired by `Mono.Addins`.
