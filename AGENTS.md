# AGENTS.md

## Purpose

This repo is optimized for AI coding agents. Prefer explicit contracts and file-backed state over implicit behavior.

## Rules

- Treat `PAI/USER/` as personal source-of-truth. Do not overwrite user-authored files without an explicit migration or approval step.
- Treat `PAI/SYSTEM/` as assistant-managed defaults and templates.
- Add schemas before adding non-trivial behaviors.
- Prefer changing policies, workflows, or routing tables over embedding behavior in prompts.
- Keep memory transparent. If a fact matters, write it into a structured file.
- Use `tests/` for correctness and `evals/` for behavioral quality.
- Any action with external side effects must map to a safety policy and approval rule.

## Delivery pattern

1. Define or update contract.
2. Implement deterministic workflow.
3. Add tests.
4. Add eval.
5. Document decision in `docs/` if it changes architecture.
