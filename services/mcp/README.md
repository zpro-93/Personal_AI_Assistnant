# MCP Service Layer

Each MCP server is a bounded subsystem with:

- manifest
- input/output schemas
- policy bindings
- tests
- observability hooks

Servers should not silently share private state. Orchestration composes them.
