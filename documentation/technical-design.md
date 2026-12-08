# Technical design — integration audit and monitoring

## Purpose

Provide a central request/reply interface for querying integration monitoring failures and retrieving additional error information. The design is intended to support troubleshooting and reduce manual record lookup; no measured operational savings are claimed.

## Observed orchestration

The supplied designer screenshots show a REST trigger, Assignments1, getMonitoringData mapping and invocation, Check Records, ForEach_FailedRecord and Scope1. Inside the scope, a Switch displays status != 'SCHEDULE_WAITING', followed by RetrieveErrorDetails mapping/invocation and an audit response mapper. The exact assignments, query filters, response mappings and accumulation behavior are not disclosed.

## Reference data flow

A caller supplies a selected integration and date range. The monitoring operation is intended to identify matching records. Each eligible record is intended to provide an instance reference to the detail-retrieval step, with available failure metadata mapped to a consolidated records array. This describes the intended contract, not the actual proprietary implementation. The status exclusion alone does not ensure only failures are returned.

## Exception management

Scope1 is inside the loop and contains Assign_RecordError, LogErrorRecord and Re-throw fault. A rethrow can interrupt the loop and reach the global handler if not consumed by an intervening handler. The global handler includes AssignGlobalError, LogGlobal, Notification1 and Re-throw fault. Exact fault expressions, notification delivery and runtime behavior remain unverified.

An optional alternative for partial-result reporting is to consume individual retrieval errors locally and preserve an explicit retrieval-failure indicator; this is not the observed design.

## Technology

OIC Gen 3, REST request/reply, Assign, Map, Invoke, Switch, For Each, Scope, Logger, Notification and Re-throw Fault. API payload examples are generic and synthetic.

## Verification and boundaries

Four original designer screenshots establish the visible sequence. Two generated illustrations demonstrate expected results only. An earlier actual response returned HTTP 200 but showed a mismatched integration and empty failure fields. See [testing](../testing/README.md). Internal endpoints, authentication, connections, detailed mappings and archives are deliberately excluded. This repository is a technical portfolio, not a deployable integration export.
