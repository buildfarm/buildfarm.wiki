# Debugging Executions

This tutorial is intended to guide you in debugging executions that are run on buildfarm.  

Often times, build actions and unit tests behave differently across environments.  
This can make it difficult to understand and debug action behavior while running remotely.  
The problem is further complicated by the fact that buildfarm's executor may not be using the same tools locally (such as bazel's sandbox or process-wrapper).  In buildfarm, these tools are chosen based on the configuration of execution wrappers.  Buildfarm may also virtualize hardware and apply restrictions on resources such as cpu, memory, and network.  
Buildfarm offers some utilities