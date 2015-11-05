NUnit 3.0 offers two forms of parallel execution, allowing tests to be run more quickly.

####Parallel Execution of Multiple Assemblies

This level of parallelism is simple to implement, provided that the tests in each assembly do not use common external resources such as files or databases. The engine runs the tests for each assembly in parallel in a separate process. This is the default when multiple test assemblies are run together.

See [[Engine Parallel Test Execution]] for details.

####Parallel Execution within an Assembly

Within each assembly, the framework can run tests in parallel using a specified number of worker threads. By default, no parallel excecution takes place. Tests that are eligible to be run in parallel with other tests must be identified using the ParallelizableAttribute. 

See [[Framework Parallel Test Execution]] for details.
