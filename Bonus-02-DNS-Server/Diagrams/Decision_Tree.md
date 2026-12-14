# DNS troubleshooting decision tree

Prepared by Nisar Muhammad   ·   @nisarmohammed

[Course home](../README.md) · [Complete guide](../Guides/Guide.md)

```mermaid
flowchart TD
 A["Ask the intended server directly"] --> B{"Timely reply?"}
 B -->|No| C["Check adapter, private switch, service and UDP/TCP 53"]
 B -->|Yes| D{"Result?"}
 D -->|NXDOMAIN| E["Check spelling, suffix and owner"]
 D -->|SERVFAIL| F["Check zone load, upstream and validation"]
 D -->|Empty| G["Check requested record type"]
 D -->|Correct| H["Compare normal lookup, cache and application"]
 D -->|Wrong| I["Compare source, copies and TTL"]
```

[Worked cases](../Resources/Troubleshooting.md)
