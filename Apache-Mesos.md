Mesos enables the management and usage of shared set of resources. A cluster manager.
To be able to provide container orchestration, Mesos needs Marathon.

UCR -  Universal Container Runtime
* 

Master node
* Master defines the sharing of resources (CPU, memory,...) for each framework (Hadoop, Kafka, ES...)
* Resource offers are made to Agents
* A framework is composed by:
   * Scheduler registers with Master to offer resources
   * Executor launches the process an Agent has
Slave/Agent nodes
* executor