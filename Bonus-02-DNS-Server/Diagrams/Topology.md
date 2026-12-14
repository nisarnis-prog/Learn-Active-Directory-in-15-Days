# Two private switches

Prepared by Nisar Muhammad   ·   @nisarmohammed

[Course home](../README.md) · [Complete guide](../Guides/Guide.md)

```mermaid
flowchart TB
 subgraph standalone["DNS-PRIVATE · workgroup"]
 T["TEST01 · .50"] -->|DNS| A["DNS01 · .30"]
 A -->|branch.test and default| B["DNS02 · .31"]
 end
 subgraph ad["Existing AD switch"]
 C["CLIENT01 · .20 or lease"] -->|DNS| D["DC01 · .10"]
 end
```

Both use 192.168.50.0/24. No gateway or route connects them. FS01 is a record at .40 on DNS01. Arrows show query direction. Replies return to the requester.
