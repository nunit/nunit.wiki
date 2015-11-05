The NUnit test engine is able to offer a certain degree of parallelization by running the tests in each test assembly in a different Process. If tests are already split across multiple assemblies, this is the simplest way to improve performance through parallel execution.

This is a separate facility from [[Framework Parallel Test Execution]] although the two may be used concurrently.

####Process Model

NUnit uses the `ProcessModel` enumeration to specify how assemblies are split across processes. The `ProcessModel` for a run is specified on the console command line or in the NUnit project file and defaults to `Multiple`.

The `Multiple` setting causes NUnit to create a separate process for each test assembly. By default, all the processes run in parallel, but the number allowed to run simulataneousy can be limited by use of the `agents` option on the command line.
