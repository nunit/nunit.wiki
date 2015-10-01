NUnit Test Results are saved in a test result file in XML format. This page describes the elements of that file.

####&lt;test-run&gt;
The required root element for any NUnit 3.0 test result file.
 * **Containing Elements:** None
 * **Contained Elements:** &lt;environment&gt;, &lt;command-line&gt;, &lt;settings&gt;, &lt;test-suite&gt;
 * **Attributes:**
    * **id**
    * **testcasecount**
    * **result**
    * **total**
    * **passed**
    * **failed**
    * **inconclusive**
    * **skipped**
    * **asserts**
    * **start-time**
    * **end-time**
    * **duration**

####&lt;environment&gt;
Describes the environment in which the test is being run
 * **Containing Elements:** &lt;test-run&gt;
 * **Contained Elements:** None
 * **Attributes:**
    * **nunit-version**
    * **clr-version**
    * **os-version**
    * **platform**
    * **cwd**
    * **machine-name**
    * **user**
    * **user-domain**
    * **culture**
    * **uiculture**
    * **os-architecture**

####&lt;command-line&gt;
Holds a csection containing the text of the command used to run the tests.
 * **Containing Elements:** &lt;test-run&gt;
 * **Contained Elements:** None
 * **Attributes:** None

####&lt;settings&gt;
 * **Containing Elements:** &lt;test-run&gt;
 * **Contained Elements:** &lt;setting&gt;
 * **Attributes:** None

####&lt;setting&gt;
 * **Containing Elements:** &lt;settings&gt;
 * **Contained Elements:** None
 * **Attributes:**
    * **name** The name of the setting.
    * **value** The value assigned to the setting.

####&lt;test-suite&gt;
 * **Containing Elements:** &lt;test-run&gt;, &lt;test-suite&gt;
 * **Contained Elements:** &lt;properties&gt;, &lt;reason&gt;, &lt;failure&gt;, &lt;test-suite&gt;, &lt;test-case&gt;
 * **Attributes**
    * **type**
    * **id**
    * **name**
    * **fullname**
    * **testcasecount**
    * **runstate**
    * **result**
    * **label**
    * **start-time**
    * **end-time**
    * **duration**
    * **total**
    * **passed**
    * **failed**
    * **inconclusive**
    * **skipped**
    * **asserts**

####&lt;test-case&gt;
 * **Containing Elements:** &lt;test-suite&gt;
 * **Contained Elements:** &lt;properties&gt;, &lt;reason&gt;, &lt;failure&gt;
 * **Attributes**
    * **id**
    * **name**
    * **fullname**
    * **methodname**
    * **classname**
    * **runstate**
    * **seed**
    * **result**
    * **label**
    * **start-time**
    * **end-time**
    * **duration**
    * **asserts**

####&lt;properties&gt;
 * **Containing Elements:** &lt;test-suite&gt;, &lt;test-case&gt;
 * **Contained Elements:** &lt;property&gt;
 * **Attributes** None

####&lt;property&gt;
 * **Containing Elements:** &lt;properties&gt;
 * **Contained Elements:** None
 * **Attributes**
    * **name**
    * **value**

####&lt;reason&gt;
 * **Containing Elements:** &lt;test-suite&gt;, &lt;test-case&gt;
 * **Contained Elements:** &lt;message&gt;
 * **Attributes** None

####&lt;failure&gt;
 * **Containing Elements:** &lt;test-suite&gt;, &lt;test-case&gt;
 * **Contained Elements:** &lt;message&gt;, &lt;stack-trace&gt;
 * **Attributes** None
