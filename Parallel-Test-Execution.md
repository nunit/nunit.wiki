NUnit 3.0 offers two forms of parallel execution, allowing tests to be run more quickly.

##Parallel Execution of Multiple Assemblies

The NUnit test engine is able to offer a certain degree of parallelization by running the tests in each test assembly in a different Process. If tests are already split across multiple assemblies, this is the simplest way to improve performance through parallel execution.

In order to use this level of parallelism is simple to implement, that the tests in each assembly must not use any common external resources such as files or databases. **This is the default behavior when running multiple assemblies together.**

Normally, all the test processes run simultaneously. If you need to reduce the number of processes allowed to run at one time, you may specify a value for the `--agents` option on the nunit-console command-line. For example, if you are running tests in 10 different processes, a setting of `--agents=3` will allow no more than three of them to execute simultaneously.

**Note:** This facility does not depend on the test framework used in any way. Test assemblies that use older versions of NUnit may be run in parallel processes just as easily as those using NUnit 3.0. If extensions are created to support additional frameworks, the NUnit engine will run those assemblies in parallel as well.

##Parallel Execution within an Assembly

Within each assembly, the framework can run tests in parallel using a specified number of worker threads. By default, no parallel excecution takes place. Tests that are eligible to be run in parallel with other tests must be identified using the ParallelizableAttribute. 

See [[Framework Parallel Test Execution]] for details.
