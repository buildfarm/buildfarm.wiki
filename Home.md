Buildfarm is a service software stack which presents an implementation of the [Remote Execution API](https://github.com/bazelbuild/remote-apis). This means it can be used by any client of that API to retain content ([[ContentAddressableStorage]]), cache ActionResults by a key ([[ActionCache]]), and execute actions asynchronously ([[Execution]]).

Buildfarm is cross-platform has been heavily tested with bazel as the client.

This documentation is a comprehensive description of the architecture, features, functionality, and operation, as well as a guide to smoothly installing and running the software. Familiarity with the Remote Execution API is expected, and references to it will be provided as needed.

The configuration files are written in Protobuf's textual format.

[[Quick Start]]  
[[Architecture]]  
[[General Features]]  
[[Instance Types]]  
[[Workers]]  
[[Troubleshooting Bazel Remote Execution]]  