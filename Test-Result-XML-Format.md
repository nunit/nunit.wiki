##&lt;test-run&gt;
The required root element for any NUnit 3.0 test result file.
 * **Containing Elements:** None
 * **Contained Elements:** [&lt;environment&gt;](#environment), [&lt;command-line&gt;](#command-line), [&lt;settings&gt;](#settings), [&lt;test-suite&gt;](#test-suite)
 * **Attributes:**
    * **id** The unique ID of this test. For the test-run, it is hard-coded as "2".
    * **testcasecount** The number of test cases contained in this test run.
    * **result** The basic result of the test. May be Passed, Failed, Inconclusive or Skipped.
    * **total** The total number of test cases executed in the run.
    * **passed** The number of test cases that passed.
    * **failed** The number of test cases that failed.
    * **inconclusive** The number of test cases that were inconclusive.
    * **skipped** The number of test cases that were skipped.
    * **asserts** The number of asserts executed in the test run.
    * **start-time** The UTC time that the test run started.
    * **end-time** The UTC time that the test run ended.
    * **duration** The duration of the test run in seconds, expressed as a real number.

##&lt;environment&gt;
Describes the environment in which the test is being run
 * **Containing Elements:** [&lt;test-run&gt;](#test-run)
 * **Contained Elements:** None
 * **Attributes:**
    * **nunit-version** The version of the NUnit test engine in use.
    * **clr-version** The runtime version, taken from Environment.Version.
    * **os-version** A text string describing the operating system, taken from Environment.OsVersion.
    * **platform** The platform id, taken from Environment.OsVersion.Platform.
    * **cwd** The current working directory path, taken from Environment.CurrentDirectory.
    * **machine-name** The machine name, taken from Environment.MachineName.
    * **user** The user id, taken from Environment.UserName.
    * **user-domain** The user domain, taken from Environment.UserDomainName.
    * **culture** The current culture, taken from CultureInfo.CurrentCulture.
    * **uiculture** The current UI culture, taken from CultureInfo.CurrentUICulture.
    * **os-architecture** The architecture, taken from GetProcessorArchitecture().

##&lt;command-line&gt;
Holds a CDATA section containing the text of the command used to run the tests.
 * **Containing Elements:** [&lt;test-run&gt;](#test-run)
 * **Contained Elements:** None
 * **Attributes:** None

##&lt;settings&gt;
Settings used by the engine for this run. These are taken from the supplied settings in the `TestPackage` supplemented by default settings created by the engine itself.
 * **Containing Elements:** [&lt;test-run&gt;](#test-run)
 * **Contained Elements:** [&lt;setting&gt;](#setting)
 * **Attributes:** None

##&lt;setting&gt;
 * **Containing Elements:** [&lt;settings&gt;](#settings)
 * **Contained Elements:** None
 * **Attributes:**
    * **name** The name of the setting.
    * **value** The value assigned to the setting.

##&lt;test-suite&gt;
 * **Containing Elements:** [&lt;test-run&gt;](#test-run), [&lt;test-suite&gt;](#test-suite)
 * **Contained Elements:** [&lt;properties&gt;](#properties), [&lt;reason&gt;](#reason), [&lt;failure&gt;](#failure), [&lt;output&gt;](#output), [&lt;test-suite&gt;](#test-suite), [&lt;test-case&gt;](#test-case)
 * **Attributes**
    * **type** The type of suite represented by this element. Currently supported types are Assembly, TestSuite, TestFixture, 
    * **id** The unique id of this test. Coded as "mmm-nnn" where the part before the hyphen represents the assembly and the part after it represents a test in that assembly. Currently, mmm and nnn are ints, but that is merely an accident of the implementation and should not be relied on.
    * **name**
    * **fullname**
    * **classname** The full name of the class (fixture) representing this test. Only present if `type` is equal to "TestFixture".
    * **testcasecount** The number of test cases contained, directly or indirectly, in this suite.
    * **runstate** An indicator of whether the suite is runnable. Value may be NotRunnable, Runnable, Explicit, Skipped or Ignored. NotRunnable means there is an error in how the test is expressed in code, for example, the signature may be wrong. Explicit, Skipped and Ignored are set by attributes on the test.
    * **result** The basic result of the test. May be Passed, Failed, Inconclusive or Skipped.
    * **label** Additional labeling information about the result. In principle, this may be any string value and is combined with the result to give a more precise reason for failure. Currently, NUnit may use the following labels in combination with the Failure result: Error, Cancelled or Invalid. It may use the following labels in combination with a Skipped result: Ignored or Explicit. Additional values may be added in future releases or supplied by extensions, so code that processes a result file should be prepared to deal with any label or none at all.
    * **site**
    * **start-time** The UTC time that the suite started.
    * **end-time** The UTC time that the suite ended.
    * **duration** The duration of the suite in seconds, expressed as a real number.
    * **total**
    * **passed**
    * **failed**
    * **inconclusive**
    * **skipped**
    * **asserts** The number of asserts executed by the suite, including any nested suites or test cases.

##&lt;test-case&gt;
 * **Containing Elements:** [&lt;test-suite&gt;](#test-suite)
 * **Contained Elements:** [&lt;properties&gt;](#properties), [&lt;reason&gt;](#reason), [&lt;failure&gt;](#failure), [&lt;output&gt;](#output)
 * **Attributes**
    * **id** The unique id of this test. Coded as "mmm-nnn" where the part before the hyphen represents the assembly and the part after it represents a test in that assembly. Currently, mmm and nnn are ints, but that is merely an accident of the implementation and should not be relied on.
    * **name**
    * **fullname**
    * **methodname** The name of the method representing the test case.
    * **classname** The full name of the class in which this test case appears.
    * **runstate** An indicator of whether the suite is runnable. Value may be NotRunnable, Runnable, Explicit, Skipped or Ignored. NotRunnable means there is an error in how the test is expressed in code, for example, the signature may be wrong. Explicit, Skipped and Ignored are set by attributes on the test.
    * **seed**
    * **result** The basic result of the test. May be Passed, Failed, Inconclusive or Skipped.
    * **label** Additional labeling information about the result. In principle, this may be any string value and is combined with the result to give a more precise reason for failure. Currently, NUnit may use the following labels in combination with the Failure result: Error, Cancelled or Invalid. It may use the following labels in combination with a Skipped result: Ignored or Explicit. Additional values may be added in future releases or supplied by extensions, so code that processes a result file should be prepared to deal with any label or none at all.
    * **site**
    * **start-time** The UTC time that the test started.
    * **end-time** The UTC time that the test ended.
    * **duration** The duration of the test in seconds, expressed as a real number.
    * **asserts** The number of asserts executed by the test.

##&lt;properties&gt;
 * **Containing Elements:** [&lt;test-suite&gt;](#test-suite), [&lt;test-case&gt;](#test-case)
 * **Contained Elements:** [&lt;property&gt;](#property)
 * **Attributes** None

##&lt;property&gt;
 * **Containing Elements:** [&lt;properties&gt;](#properties)
 * **Contained Elements:** None
 * **Attributes**
    * **name**
    * **value**

##&lt;reason&gt;
 * **Containing Elements:** [&lt;test-suite&gt;](#test-suite), [&lt;test-case&gt;](#test-case)
 * **Contained Elements:** [&lt;message&gt;](#message)
 * **Attributes** None

##&lt;failure&gt;
 * **Containing Elements:** [&lt;test-suite&gt;](#test-suite), [&lt;test-case&gt;](#test-case)
 * **Contained Elements:** [&lt;message&gt;](#message), [&lt;stack-trace&gt;](#stack-trace)
 * **Attributes** None
