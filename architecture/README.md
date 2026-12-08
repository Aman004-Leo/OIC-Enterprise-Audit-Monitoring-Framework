# Logical architecture

```mermaid
flowchart TD
 A[Authorized REST caller] --> B[Initialize audit request]
 B --> C[Retrieve monitoring records]
 C --> D{Check records}
 D -->|Records available| E[For each record]
 E --> F{Status check}
 F -->|Eligible| G[Retrieve error details]
 G --> H[Map audit response]
 H --> E
 E -->|Iteration complete| I[Return audit response]
 D -->|No records| J[No-results outcome - reference design]
 G -. Technical fault .-> K[Scope assign and log]
 K --> L[Re-throw fault]
 L --> M[Global assign and log]
 M --> N[Notification attempt]
 N --> O[Re-throw fault]
```

This conceptual diagram is derived from the visible workflow and intended response behavior. The no-results branch and accumulation semantics are reference design elements, not verified configuration. The displayed status condition excludes SCHEDULE_WAITING; it does not by itself establish failed-only filtering. The current record-level handler rethrows, so a fault may interrupt iteration. See [integration design](../integration-design/README.md) and [fault handling](../fault-handling/README.md).
