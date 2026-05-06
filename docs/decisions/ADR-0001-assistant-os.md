# ADR-0001: Build an Assistant OS, Not a Chat App

## Status

Accepted

## Decision

The platform will be structured as a personal assistant operating system with separate interaction, orchestration, agent, memory, MCP, safety, and evaluation layers.

## Why

- The assistant must persist and improve across time.
- Voice-first interaction requires event-driven infrastructure, not just request/response chat.
- Safety and approvals need an explicit control plane.
- Filesystem-first memory is easier to inspect, audit, migrate, and repair.

## Consequences

- More upfront architecture
- Stronger maintainability
- Better fit for AI coding agents
- Easier long-term evolution than a monolithic app
