# Implementation Roadmap

## Phase 1: Foundational repo and contracts

- Finalize folder layout
- Implement A2A schemas
- Define MCP service manifests
- Define policy and approval schemas
- Stand up event schema and trace format

## Phase 2: Memory + voice + core assistant loop

- Build local-first voice intake pipeline
- Implement working + episodic + preference memory
- Build memory patch proposal and merge flow
- Create single-agent assistant loop with safety checks

## Phase 3: MCP service layer

- Implement filesystem, memory, browser, communications, and personal-data servers
- Add auth boundaries and service manifests
- Add MCP contract tests

## Phase 4: A2A orchestration

- Introduce planner, executor, memory, and safety agents
- Add handoff protocol and retry logic
- Add approval state machine and traceability

## Phase 5: Safety, evals, and observability

- Add risk scoring engine
- Add consequence-aware action planner
- Add workflow replay and scenario evals
- Add dashboards and alerting for failures, approvals, and latency

## Phase 6: Polish and personal adaptation

- Tune procedures and preference extraction
- Add per-domain personal data connectors
- Refine voice personality and interruption handling
- Add migration/importers for existing notes and task systems
