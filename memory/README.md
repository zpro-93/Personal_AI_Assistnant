# Memory Architecture

Source of truth stays in files.

- `PAI/USER/`: user-facing memory content
- `memory/schemas/`: canonical structures
- `memory/indices/`: derived indices only

The assistant writes append-only facts and episodes, then maintains merged current views with provenance.
