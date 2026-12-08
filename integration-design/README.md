# Audit integration — workflow design

The following four screenshots show the configured OIC orchestration. They are original user-provided design views, not runtime execution traces. Unrelated UI chrome has been cropped from the first two images.

## 1. Receive request and retrieve monitoring data

![Audit trigger, assignment and monitoring invocation](screenshots/01_audit_trigger_and_monitoring_invoke.webp)

The REST trigger is followed by Assignments1, the getMonitoringData request mapper and its invoke action. The Check Records switch follows the invocation. The actual query filters and assignments are not disclosed.

## 2. Iterate records and evaluate status

![Record processing scope and status check](screenshots/02_record_scope_and_status_check.webp)

The Check Records switch contains ForEach_FailedRecord. Scope1 is inside the loop and contains a Switch with the displayed condition `status != 'SCHEDULE_WAITING'`. The request is mapped to RetrieveErrorDetails and invoked. This condition alone does not guarantee failed-only results; the upstream monitoring filter is not established by the screenshot.

## 3. Retrieve and map error details

![Error retrieval and response mapper](screenshots/03_error_details_and_response_mapping.webp)

The error-details invoke is followed by a mapper for the audit response. The intended result is a consolidated collection of monitoring failures; the mapping expressions and array accumulation behavior are not disclosed or verified.

The scope default handler contains Assign_RecordError, LogErrorRecord and Re-throw fault. The rethrow escalates the error rather than guaranteeing that later records continue processing.

## 4. Global exception handling

![Global fault handler](screenshots/04_global_fault_handler.webp)

The global handler contains AssignGlobalError, LogGlobal, Notification1 and Re-throw fault. See [fault handling](../fault-handling/README.md) for the distinction between observed behavior and proposed improvements.

## Evidence boundaries

These screenshots show the action sequence only. They do not establish a deployed version, correct filtering, successful error retrieval, notification delivery or end-to-end results. Internal configuration, adapter details, authentication, mapping expressions and archives are intentionally excluded.
