# cognee-backfill technical wiki

`cognee-backfill` turns AI coding-assistant history into a compact, searchable Cognee knowledge graph. It is intentionally **distill-first**: raw transcripts are reduced to durable decisions, fixes, workflows, project context, and gotchas before graph or vector indexing.

## Documentation map

| Page | Use it for |
|---|---|
| [[Architecture]] | Pipeline stages, storage boundaries, and data flow |
| [[Configuration]] | Local LLM, embedding, Cognee, UI, and connector settings |
| [[Operations]] | Test, launch, monitor, pause, resume, verify, and clean up |
| [[OpenCode connector]] | Supported schema and transcript reconstruction |
| [[Adding a connector]] | Implementing new ingestion lines |
| [[Thinking preamble]] | Running Qwen and other reasoning models safely |
| [[Security and privacy]] | Source isolation, secret scrubbing, local-only posture |

## Design principles

1. **Distill before indexing.** Raw transcript indexing is opt-in, never the default.
2. **Keep source stores read-only.** Connectors observe history and never mutate it.
3. **Persist before crossing boundaries.** Every accepted note reaches disk before Cognee submission.
4. **Fail loudly.** Transient errors retry; only explicit model-confirmed junk is skipped.
5. **Preserve operational evidence.** Exact paths, symbols, commands, and error strings survive distillation.
6. **Run locally by default.** LLM, embeddings, graph, vectors, and metadata can all live on one workstation.

## Current connector status

- **OpenCode:** supported (`session`, `message`, and `part` SQLite tables)
- **Claude Code / Cursor / Cline / generic JSONL:** planned

Repository: https://github.com/thomasmaerz/cognee-backfill
