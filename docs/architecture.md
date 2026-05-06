# Personal Assistant OS Architecture

## 1. High-Level Architecture

### System shape

The assistant is a personal operating layer with seven cooperating subsystems:

1. Interaction Layer
   - Continuous voice capture, wake/engage logic, transcription, turn-taking, text chat fallback, outbound speech, notifications.
2. Orchestration Layer
   - Session manager, planner, task router, approval engine, execution controller, retry and escalation manager.
3. Agent Layer
   - Specialized A2A agents: planner, executor, safety, memory, browser/computer-use, research, communications.
4. MCP Service Layer
   - Tool and data integrations exposed as bounded MCP services with stable contracts.
5. Memory Layer
   - Working, episodic, semantic, procedural, preference, and safety memory, all backed by inspectable files.
6. Policy Layer
   - Action boundaries, trust scoring, approval gates, privacy routing, reversible/irreversible classification.
7. Observability and Evals Layer
   - Structured events, decision traces, replayable workflows, test and eval suites.

### How MCP and A2A fit together

- MCP is the system's capability fabric.
  - It exposes tools, browser control, file access, communications, web access, and personal data connectors.
  - MCP services do not decide goals. They execute bounded capabilities.
- A2A is the system's cognition and coordination fabric.
  - Agents decide who should do what, when approval is required, which tools to invoke, and when to escalate.
  - A2A messages are structured. Handoffs carry intent, context, risk, inputs, expected outputs, and deadlines.

The clean split is:

- MCP answers: "What can the system do safely and how do we call it?"
- A2A answers: "Who should do this, in what order, with which constraints?"

### Local and cloud model routing

- Local-first path:
  - speech-to-text post-processing
  - memory extraction
  - preference inference
  - policy classification
  - task classification
  - summarization of personal context
  - redaction and sensitivity tagging
- Cloud-optional path:
  - broad research
  - complex planning across unfamiliar domains
  - high-quality writing and synthesis
  - difficult coding/debugging
  - external world reasoning that benefits from stronger frontier models

Routing is not prompt magic. It is a policy engine driven by:

- sensitivity
- consequence score
- latency budget
- cost budget
- offline availability
- task class
- required quality tier

## 2. Repository Structure

```text
.
|-- AGENTS.md
|-- README.md
|-- pyproject.toml
|-- PAI/
|   |-- USER/
|   |   |-- contacts/
|   |   |-- journal/
|   |   |-- preferences/
|   |   |-- procedures/
|   |   |-- profile/
|   |   `-- tasks/
|   `-- SYSTEM/
|       `-- bootstrap/
|-- agents/
|   |-- planner/
|   |-- executor/
|   |-- memory/
|   |-- safety/
|   |-- research/
|   `-- browser/
|-- contracts/
|   `-- a2a/
|       `-- schemas/
|-- core/
|   |-- approvals/
|   |-- events/
|   `-- orchestrator/
|-- services/
|   `-- mcp/
|       |-- memory_server/
|       |-- toolhub_server/
|       |-- browser_server/
|       |-- filesystem_server/
|       |-- communications_server/
|       `-- personal_data_server/
|-- memory/
|   |-- indices/
|   `-- schemas/
|-- prompts/
|   |-- policies/
|   `-- system/
|-- routing/
|-- skills/
|   |-- intake/
|   |-- procedures/
|   `-- review/
|-- workflows/
|   |-- task_intake/
|   `-- procedure_learning/
|-- safety/
|   |-- policies/
|   `-- risk_models/
|-- voice/
|   |-- config/
|   `-- contracts/
|-- observability/
|   |-- dashboards/
|   `-- schemas/
|-- evals/
|   |-- a2a/
|   |-- mcp/
|   |-- memory/
|   |-- safety/
|   `-- scenarios/
|-- tests/
|   |-- contracts/
|   |-- integration/
|   |-- unit/
|   `-- workflows/
|-- releases/
|   `-- templates/
`-- deploy/
    |-- docker/
    `-- systemd/
```

### Purpose of each top-level folder

- `PAI/`: personal context and assistant-owned system defaults
- `agents/`: agent definitions, responsibilities, and prompts
- `contracts/`: A2A schemas and protocol definitions
- `core/`: assistant runtime and approval engine
- `services/mcp/`: MCP servers with explicit boundaries
- `memory/`: canonical memory schemas and retrieval/update logic
- `prompts/`: tightly scoped prompts, system rules, and policy prompts
- `routing/`: model and tool routing logic
- `skills/`: reusable capability packages exposed to orchestration
- `workflows/`: deterministic multi-step procedures
- `safety/`: policy rules, trust models, consequence rules
- `voice/`: speech pipeline and turn-taking contracts
- `observability/`: event schemas and dashboards
- `evals/`: behavioral validation
- `tests/`: implementation validation
- `releases/`: packaging and migration templates
- `deploy/`: runtime deployment assets

## 3. Detailed Memory Architecture

### Memory types

1. Working memory
   - Scope: current conversation, active task, temporary scratch context
   - Store: JSON session files plus Markdown task board
   - Retention: hours to days
2. Episodic memory
   - Scope: events and sessions with time, actors, outcomes, and lessons
   - Store: one Markdown file per episode plus normalized JSON metadata
   - Retention: permanent
3. Semantic knowledge memory
   - Scope: durable facts about your life, projects, people, systems, and concepts
   - Store: topic Markdown files and graph-like YAML link maps
4. Procedural/task memory
   - Scope: how to do repeatable tasks, step order, pitfalls, prerequisites, improvements
   - Store: versioned procedure cards in `PAI/USER/procedures/`
5. Preference/profile memory
   - Scope: communication style, tool preferences, routines, tastes, constraints
   - Store: YAML and Markdown under `PAI/USER/preferences/` and `profile/`
6. Safety/policy memory
   - Scope: do-not-do rules, approval preferences, risk history, exceptions granted
   - Store: YAML policy overlays under `safety/` and user-specific approval records

### Ingestion from voice and text

Every utterance or message enters a deterministic pipeline:

1. Capture raw input.
2. Transcribe or normalize.
3. Segment into candidate facts, intents, tasks, procedures, preferences, and constraints.
4. Sensitivity-classify locally.
5. Run memory extraction locally.
6. Propose writes as structured memory patches.
7. Apply patch automatically for low-risk categories or queue for confirmation if ambiguous.

### Retrieval rules

Retrieval is layered, not monolithic:

1. Load working memory for active thread/task.
2. Load applicable safety and approval rules.
3. Load top-matching procedure cards if the task resembles a known workflow.
4. Load relevant preferences and profile facts.
5. Load recent episodes with similar context.
6. Only then enrich with broader semantic memory or cloud research.

### Update rules

- Facts require provenance.
- New memory writes create append-only event entries plus merged current views.
- Contradictions do not overwrite blindly.
- Procedure updates require either:
  - explicit user instruction
  - successful repeated execution with higher confidence
  - post-task retrospective approved by the safety/memory agents

### Conflict resolution and trust scoring

Each memory item has:

- `source_type`
- `source_ref`
- `confidence`
- `sensitivity`
- `updated_at`
- `last_verified_at`
- `supersedes`
- `trust_weight`

Priority order by default:

1. explicit user correction
2. explicit user statement
3. observed successful execution
4. user-authored file
5. assistant inference
6. external source

### How the system remembers how to do a task after one explanation

When you explain a task once, the memory agent creates a procedure candidate with:

- task name
- trigger conditions
- prerequisites
- ordered steps
- optional branches
- failure points
- approval gates
- completion checks
- "next time do it better" notes

After the first successful run, that candidate is promoted to a reusable procedure card. Subsequent runs produce deltas rather than rewriting from scratch.

## 4. Hybrid Model Architecture

### Local model duties

- speech cleanup and transcript normalization
- intent classification
- sensitivity and privacy tagging
- preference extraction
- memory extraction and merge proposals
- safety/risk classification
- short summaries of personal context
- offline operation

### Cloud model duties

- hard multi-step reasoning on novel tasks
- research across changing public information
- high-quality drafting or synthesis
- complex coding/planning when local quality is insufficient
- open-ended strategy work

### Fallback logic

1. Attempt local route if policy allows and quality threshold is adequate.
2. If local confidence is low and data sensitivity is below threshold, escalate to cloud.
3. If cloud is unavailable, degrade gracefully:
   - keep local result
   - narrow task
   - ask for approval to proceed with lower confidence if needed

### Offline mode

Offline mode keeps working for:

- voice transcription if local ASR exists
- memory capture and recall
- local files and procedures
- local browser/computer tasks
- approvals and safety policies

Offline mode disables or queues:

- web research
- cloud reasoning
- email/calendar sync if remote-only

## 5. MCP Architecture

### Core MCP services

1. `memory_server`
   - read, write, retrieve, reconcile memory
2. `toolhub_server`
   - generic tool registry and execution broker
3. `browser_server`
   - browser automation and computer-use adapters
4. `filesystem_server`
   - bounded file access with policy checks
5. `communications_server`
   - email, messaging, calls, notifications
6. `personal_data_server`
   - calendar, contacts, notes, finances, health exports, personal knowledge sources

Each service owns its domain and publishes stable schemas. Cross-domain joins belong in orchestration, not hidden inside servers.

## 6. A2A Architecture

### Main agents

- Planner Agent: converts intent into executable plan and delegates work
- Executor Agent: runs bounded tasks against MCP tools
- Memory Agent: extracts, retrieves, and reconciles memory
- Safety Agent: evaluates policy, consequence, approval, and reversibility
- Browser Agent: owns browser/computer interaction
- Research Agent: external information gathering and synthesis

### Coordination protocol

All inter-agent messages carry:

- `message_id`
- `conversation_id`
- `task_id`
- `from_agent`
- `to_agent`
- `intent`
- `payload`
- `risk_score`
- `requires_approval`
- `deadline`
- `trace_id`

### Handoff rules

- Planner never executes directly unless task is trivial and low risk.
- Executor cannot bypass Safety for side-effecting actions.
- Memory writes larger than simple fact capture must pass Memory Agent review.
- Browser Agent owns UI state and returns evidence artifacts.
- Research Agent cannot directly act on external systems.

## 7. Safety and Consequence Model

### Trust levels

- `T0`: observe only
- `T1`: draft and suggest
- `T2`: act on reversible local changes
- `T3`: act on bounded online operations with confirmation history
- `T4`: rare, explicit standing authorization for narrow domains

### Approval levels

- `A0`: no approval needed
- `A1`: inline notice
- `A2`: explicit yes/no
- `A3`: strong confirmation with consequence summary
- `A4`: dual confirmation or time delay for destructive actions

### Protected actions

- money movement
- sending messages to humans
- deleting or overwriting data
- publishing externally
- granting permissions
- account creation or credential changes
- legal, medical, or security-sensitive actions

Consequence scoring weighs:

- reversibility
- external visibility
- financial risk
- privacy sensitivity
- blast radius
- ambiguity
- user trust history

## 8. Testing and Evaluation Architecture

Testing is split into code correctness and assistant quality:

- `tests/`: unit, integration, contracts, workflows
- `evals/`: memory regressions, safety cases, A2A behavior, MCP contract compliance, end-to-end scenarios

## 9. Phased Roadmap

See [docs/roadmap.md](C:/Users/zpro/OneDrive/Documents/New%20project%202/docs/roadmap.md).

## 10. Bootstrap Scaffold

This repo already includes starter schemas, agent contracts, policies, and eval shells so implementation can begin immediately.
