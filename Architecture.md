# Architecture

## Data flow

```text
source history (read-only)
  -> connector extraction
  -> transcript compaction + secret scrub
  -> local LLM distillation
  -> var/distilled/<source-id>.md
  -> Cognee remember()
  -> classify + chunk + graph extraction + summarize + embed
  -> SQLite metadata + Kuzu graph + LanceDB vectors
  -> recall / graph traversal / hybrid retrieval
```

The pipeline has two independent, resumable phases.

## Phase 1: distill

The source connector reconstructs a session in chronological order. The current OpenCode connector reads the SQLite database through a URI with `mode=ro`.

Before the LLM call:

1. Non-content events (`step-start`, `step-finish`) are discarded.
2. Tool inputs and outputs are bounded to avoid log-dump domination.
3. Common secret formats are replaced with redaction markers.
4. Long sessions use head-and-tail sampling. The beginning usually explains the goal; the end usually contains the resolution.
5. Sessions below a minimum substance threshold are skipped without an LLM call.

The LLM returns a structured Markdown note containing only durable information. Exact `JUNK` output means the note is not worth storing. Accepted notes are written atomically enough for normal single-process operation to `var/distilled/<session-id>.md` before progress is marked `distilled`.

## Phase 2: remember

Persisted notes are submitted to Cognee with source metadata. Cognee then performs:

1. document classification;
2. chunking;
3. structured entity and relationship extraction;
4. chunk summarization;
5. embedding generation;
6. graph, vector, metadata, and provenance writes.

The Docker stack uses embedded local stores:

| Concern | Backend |
|---|---|
| metadata / dataset registry | SQLite |
| knowledge graph | Kuzu |
| vectors | LanceDB |
| durable container state | `cognee_storage` named volume |

## State machine

Each source ID has one entry in `progress.json`:

| Status | Meaning | Resume behavior |
|---|---|---|
| absent | never attempted | distill |
| `error` | transient distillation failure | distill again |
| `skipped` | confirmed junk | final |
| `distilled` | note exists on disk | submit to Cognee |
| `remember-failed` | submission failed | retry submission |
| `remembered` | Cognee accepted the note | final |

Cognee's own processing status tracks whether an accepted document completed graph/vector extraction.

## Failure boundaries

- **Process killed during distillation:** at worst the current session repeats.
- **Process killed after note write:** note is reloaded and submitted on restart.
- **HTTP timeout after submission:** `remember-failed` is retried. Cognee content hashes provide a degree of duplicate protection, but operators should inspect ambiguous failures.
- **Cognee container recreation:** named volume preserves the knowledge base.
- **Source database changes during a run:** the session list is a launch-time snapshot. Live capture or a later incremental run handles new sessions.

## Scale characteristics

Phase 1 is limited by LLM prefill/decode and can use several workers. Phase 2 is limited by structured LLM extraction; embeddings are usually a small fraction of wall time. Increasing concurrency beyond available GPU memory bandwidth can lower per-request speed without increasing aggregate throughput.
