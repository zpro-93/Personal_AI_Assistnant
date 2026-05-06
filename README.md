# Personal Assistant OS

Privacy-first, voice-first, filesystem-native personal assistant platform for one person.

This repository is intentionally designed as an assistant operating system, not a single chat app. It borrows the strongest ideas from [Personal_AI_Infrastructure](https://github.com/danielmiessler/Personal_AI_Infrastructure) and [ourpai.ai](https://ourpai.ai/): transparent text-based context, deterministic skills, strong memory, modular decomposition, and first-class evals. It does **not** clone that system blindly.

## Design stance

- Voice is the primary interface. Text is a first-class fallback, not an afterthought.
- Files are the source of truth for memory and policy. Markdown, YAML, and JSON stay human-inspectable.
- MCP is the integration fabric for tools, data, and external systems.
- A2A is the coordination fabric for specialized agents.
- Local models handle sensitive context, memory processing, classification, and policy work by default.
- Cloud models are used selectively for stronger reasoning, research breadth, and high-end generation.
- Deterministic workflows beat prompt-only magic whenever we can encode behavior in code, schemas, and contracts.

## Repository map

- [docs/architecture.md](C:/Users/zpro/OneDrive/Documents/New%20project%202/docs/architecture.md): complete system design
- [docs/roadmap.md](C:/Users/zpro/OneDrive/Documents/New%20project%202/docs/roadmap.md): phased implementation plan
- [agents](C:/Users/zpro/OneDrive/Documents/New%20project%202/agents): specialized assistant agents
- [services/mcp](C:/Users/zpro/OneDrive/Documents/New%20project%202/services/mcp): MCP servers and integration boundaries
- [contracts/a2a](C:/Users/zpro/OneDrive/Documents/New%20project%202/contracts/a2a): message schemas and coordination contracts
- [memory](C:/Users/zpro/OneDrive/Documents/New%20project%202/memory): memory schemas, indices, and rules
- [safety](C:/Users/zpro/OneDrive/Documents/New%20project%202/safety): policy, approvals, risk logic
- [voice](C:/Users/zpro/OneDrive/Documents/New%20project%202/voice): voice interfaces and contracts
- [evals](C:/Users/zpro/OneDrive/Documents/New%20project%202/evals): first-class evaluation suite
- [tests](C:/Users/zpro/OneDrive/Documents/New%20project%202/tests): implementation tests

## Source-of-truth split

- `PAI/USER/`: your facts, preferences, procedures, tasks, journal, approvals, and personal context
- `PAI/SYSTEM/`: assistant-owned defaults, policies, templates, and runtime bootstrap

That split is non-negotiable. It keeps upgrades safe and makes AI coding agents less likely to trample personal context.

## Initial stack decisions

- Runtime language: Python
- Control plane: FastAPI + structured background workers
- Local model runtime: Ollama or llama.cpp-compatible endpoints
- Cloud model adapters: OpenAI-compatible and Anthropic-compatible gateways
- Canonical storage: filesystem
- Derived indexes: optional local SQLite/FTS cache only for acceleration, never as primary truth
- Event transport: JSONL event bus locally; SSE/WebSocket for live UI/voice updates

## Start here

1. Read [docs/architecture.md](C:/Users/zpro/OneDrive/Documents/New%20project%202/docs/architecture.md).
2. Review [routing/model-routing.yaml](C:/Users/zpro/OneDrive/Documents/New%20project%202/routing/model-routing.yaml).
3. Review [safety/policies/action-policy.yaml](C:/Users/zpro/OneDrive/Documents/New%20project%202/safety/policies/action-policy.yaml).
4. Review [contracts/a2a/schemas/message.schema.json](C:/Users/zpro/OneDrive/Documents/New%20project%202/contracts/a2a/schemas/message.schema.json).
5. Implement Phase 1 from [docs/roadmap.md](C:/Users/zpro/OneDrive/Documents/New%20project%202/docs/roadmap.md).
