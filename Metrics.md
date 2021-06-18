## Prometheus Configuration

To enable emitting of Prometheus metrics, add the following configuration to your configuration file:

`
prometheus_config: {
  port: 9090
}
`

## Available Prometheus Metrics

**remote_invocations**

Counter for the number of invocations of the capabilities service.

**expired_key**

Counter for key expirations.

**execution_success**

Counter for the number of successful executions.

**pre_queue_size**

Gauge of a number of items in prequeue.

**dispatched_operations_size**

Gauge of the number of dispatched operations.

**buildActionAmount**  

...

**testActionAmount**  

...

**unknownActionAmount**  (expect this to be zero)

...

**dispatchedOperationsFromQueue**  

...

**dispatchedOperationsTools**  

...

**dispatchedOperationsMnemonics**  

...

**dispatchedOperationsCommandTools**  

...

**dispatchedOperationsTargets**  

...

**dispatchedOperationsConfigs**  

...

**dispatchedOperationsPlatformProperties**  

...

**uniqueClientsAmount**  

...

**requeuedOperationsAmount**  

...

**worker_pool_size**

Gauge of the number of workers available.

**queue_size**

Gauge of the size of the queue (using a queue_name label for each individual queue).

**blocked_actions_size**

Gauge of the number of blocked actions.

**blocked_invocations_size**

Gauge of the number of blocked invocations.

**actions**

Counter for the number of actions processed.

**operations_stage_load**

Gauge for the number of operations in each stage (using a stage_name for each individual stage).

**operation_status**

Gauge for the completed operations status (using a status_code label for each individual GRPC code).

**operation_worker**

Gauge for the number of operations executed on each worker (using a worker_name label for each individual worker).

**action_results**

Summary for the number of action results.

**missing_blobs**

Summary for the number of missing blobs.

**execution_slot_usage**

Gauge for the number of execution slots used on each worker.

**execution_time_ms**

Summary for the execution time on a worker (in milliseconds).

**execution_stall_time_ms**

Summary for the execution stall time on a worker (in milliseconds).

**input_fetch_slot_usage**

Gauge for the number of input fetch slots used on each worker.

**input_fetch_time_ms**

Summary for the input fetch time on a worker (in milliseconds)

**input_fetch_stall_time_ms**

Summary for the input fetch stall time on a worker (in milliseconds).

**completed_operations**

Counter for the number of completed operations.

**operation_poller**

Counter for the number of operations being polled.

**io_bytes**

Summary for the bytes read/written to get system I/O

**health_check**

Counter showing service restarts
