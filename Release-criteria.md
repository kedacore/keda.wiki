# Scenarios

The following scenarios should work or be documented before we make a release

## Triggers

**Must Have**
1. Azure Queues
1. Kafka

**Should Have**
1. HTTP
1. Azure Event Hubs
1. Azure Service Bus (Queues)
1. Azure Service Bus (Topics)
1. Azure Storage

**Nice to Have**
1. Timer
1. Azure Cosmos DB
1. Durable Orchestration
1. Durable Activity
1. Event Grid

## Azure Functions path

* A user can create a function project using the same flow as existing (`func init --docker`, `func new`)
* A user can write / debug the function using the same tooling and local experience
* When publishing, they can run a simple command flow to publish to Kubernetes (via kubectl context)
  - This may require running a command one time per cluster to configure the scale controller resources
  - All of the deployment artifacts should be auto generated for the user.  This includes pulling out of metadata from function.json to create ScaledObject resources
* After publishing, the scale controller will start listening to the appropriate trigger sources
* Scale controller can scale down to 0 on no events
* Scale controller can scale to 1 when an event comes
* Scale controller will drive scale to n as event rate increases
* User can look at scale controller / scaler logs to observe scaling decisions

## OpenShift 4 Path

* Operator capable to install Azure Functions in OpenShift available in OperatorHub.io
  * Need to define if this is 1 or 2 Operators and how the user experience is going to look like.


