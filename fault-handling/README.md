# Fault handling

## Configured design

| Level | Visible actions | Intended role |
| --- | --- | --- |
| Scope1 inside ForEach_FailedRecord | Assign_RecordError → LogErrorRecord → Re-throw fault | Capture and log a record-processing fault, then propagate it |
| Global fault handler | AssignGlobalError → LogGlobal → Notification1 → Re-throw fault | Central error reporting, notification attempt and final fault propagation |

The record-level handler visibly rethrows the fault. Without an intervening handler that consumes it, a record fault can interrupt the loop and reach the global handler. Do not claim that remaining records continue processing under this configuration.

The global notification action is present; its recipients, delivery and exact fault response are not verified.

## Optional reference enhancement

If partial results are acceptable, a future design could handle individual retrieval faults locally without rethrowing, preserve the affected record with a separate retrieval-failure indicator, and continue the loop. Fatal batch-level failures could still propagate globally. This is a proposed alternative, not the current screenshot design.

See [workflow screenshots](../integration-design/README.md). No confidential error expressions or notification settings are included.
