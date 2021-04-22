== inst_ref<>, inst_ref_set<> Interface-message Parameters

=== 1 Abstract

At present, interface-message parameters of type `inst_ref<>` and `inst_ref_set<>` are 
not supported.  This work adds support for such parameters.  

=== 2 Introduction and Background

Refer to <<dr-1>> for background.

=== 3 Requirements

. Support interface-message parameters of type `inst_ref<>`.
. Support interface-message parameters of type `inst_ref_set<>`.
. Serialize as a JSON string each instance referenced by a parameter of type
`inst_ref<>` or `inst_ref_set<>`. 

=== 4 Analysis

The xtUML editor supports interface-message parameters of type `inst_ref<>` and 
`inst_ref_set<>` as does MC-3020.  This support is useful both for communication 
between xtUML components sharing a common class model and for interaction between 
xtUML components and external code.  The alternative involves modeled data marshaling,
which is inconvenient and tedious to build and maintain.  

Serialization of interface-message parameters as JSON strings is currently supported
for core types, and leveraging this approach for `inst_ref<>` and `inst_ref_set<>`
parameters is sufficient for present needs.

=== 5 Design

==== 5.1 Outgoing Messages

Each interface-message parameter of type `inst_ref<>` is converted to a JSON 
string representing the attributes of the referenced instance.  

Each interface-message parameter of type `inst_ref_set<>` is converted to a JSON
string representing each referenced instance contained within the set.

==== 5.2 Incoming Messages

Upon receipt of an interface message containing a parameter of type `inst_ref<>`, 
the JSON string representing the instance is converted into an instance of the
relevant class and made accessible to the port-message activity via the `param`
keyword.

Similarly, a parameter of type `inst_ref_set<>` is de-serialized from a JSON
string into a collection of instances of the relevant class and made accessible 
to the port-message activity via the `param` keyword.

=== 6 Work required

==== 6.1 Model Compiler

NOTE: *TBD*

==== 6.2 Test Cases

Develop a model supporting the test cases enumerated in <<8>>.


=== 7 Implementation Comments

=== 8 Acceptance Test

The basis for all test cases listed below is a model containing the 
following elements:

* an interface definition with messages carrying parameters
of type `inst_ref<>` and `inst_ref_set<>` flowing from the provider
* two components connected by the interface described above

Each test case involves the provider sending a single interface message, 
the contents of which are specific to the test case.  The receiving component
verifies that the contents of the message are as expected.

.Test cases:
. one parameter of type `inst_ref<>` referring to an instance of a class
containing at least one attribute of each core type
. one parameter of type `inst_ref<>` containing an empty instance handle
. one parameter of type `inst_ref_set<>` containing at least three instance
handles for a class containing at least one attribute of each core type
. one parameter of type `inst_ref_set<>` containing a single instance handle
for a class containing at least one attribute of each core type
. one parameter of type `inst_ref_set<>` containing an empty instance-handle
set

=== 9 User Documentation

Since lack of support for interface-message parameters of type `inst_ref<>` and 
`inst_ref_set<>` is not mentioned in the user documentation, no documentation
changes are required.

=== 10 Code Changes

NOTE:  *TBD*

- fork/repository: your_fork/repo_name
- branch: your_branch_name_here

----
 Put the file list here
----

=== 11 Document References

. [[dr-1]] https://support.onefact.net/issues/12002[Ciera: Support interface message parameters of type inst_ref and inst_ref_set]