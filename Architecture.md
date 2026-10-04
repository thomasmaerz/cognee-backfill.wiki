# Architecture

The system is the historical ingestion layer missing from forward-only agent
memory. It has two independently resumable phases. Phase 1 converts noisy
sessions into compact Markdown knowledge. Phase 2 lets Cognee turn that
knowledge into graph, vector, and relational representations. Every component
can run locally, so raw histories do not need to cross a cloud API boundary.

## End-to-end data flow

```mermaid
flowchart TB
    subgraph sourceLayer[Source layer]
        source[(Assistant history)]
        adapter[Source connector]
        source -->|read-only| adapter
    end

    subgraph phaseOne[Phase 1 - Distill]
        normalize[Normalize roles<br/>and bound fields]
        scrub[Scrub common<br/>secret formats]
        sample[Head + tail<br/>session sampling]
        llm[Local LLM]
        gate{Durable<br/>knowledge?}
        docs[(var/distilled<br/>Markdown)]
        skip[Junk skipped]

        normalize --> scrub --> sample --> llm --> gate
        gate -->|Yes| docs
        gate -->|No| skip
    end

    subgraph phaseTwo[Phase 2 - Remember]
        remember[Cognee remember]
        classify[Classify + chunk]
        extract[Extract entities<br/>and relationships]
        summarize[Summarize chunks]
        embed[Generate embeddings]

        remember --> classify --> extract --> summarize --> embed
    end

    subgraph storage[Durable memory]
        metadata[(SQLite<br/>metadata)]
        graphStore[(Kuzu<br/>graph)]
        vectors[(LanceDB<br/>vectors)]
    end

    recall[Graph traversal<br/>and hybrid recall]

    adapter --> normalize
    docs --> remember
    embed --> metadata
    embed --> graphStore
    embed --> vectors
    metadata --> recall
    graphStore --> recall
    vectors --> recall
```

## Phase 1: distill

The source connector reconstructs a session in chronological order. The
OpenCode connector opens SQLite with `mode=ro` and joins each content part to
its parent message for role information.

### Before the LLM

1. Discard non-content lifecycle events such as `step-start` and `step-finish`.
2. Bound text, reasoning hints, tool inputs, and tool output independently.
3. Replace common credential formats with redaction markers.
4. Sample long sessions from both ends: setup from the beginning, outcome from
   the end.
5. Skip sessions below a minimum substance threshold without an LLM call.

### Distillation result

The model returns a Markdown work-history note. It preserves tasks attempted,
projects and systems touched, investigations, artifacts, implementation
details, findings, outcomes, failures, follow-ups, decisions, and reusable
lessons. A decision is not required for retention. Exact `JUNK` is reserved for
empty handshakes, pings, and sessions with no meaningful activity. Accepted notes are persisted to
`var/distilled/<source-id>.md` before the source ID becomes `distilled` in
`progress.json`.

## Phase 2: remember

Persisted notes are submitted to Cognee with source metadata. Cognee performs:

1. document classification;
2. chunking;
3. schema-constrained entity and relationship extraction;
4. chunk summarization;
5. embedding generation;
6. graph, vector, metadata, and provenance writes.

### Storage map

| Concern | Backend | Lifetime |
|---|---|---|
| Connector checkpoint | `progress.json` | Until verification / archive |
| Distilled source notes | `var/distilled/` | Until verification / archive |
| Dataset registry and metadata | SQLite | Cognee volume |
| Knowledge graph | Kuzu | Cognee volume |
| Vector index | LanceDB | Cognee volume |
| Container persistence | `cognee_storage` named volume | Until `docker compose down -v` |

## Resume state machine

```mermaid
stateDiagram-v2
    [*] --> absent
    absent --> distilled: useful note written
    absent --> skipped: exact JUNK / insufficient substance
    absent --> error: distillation failure
    error --> distilled: retry succeeds
    error --> skipped: retry confirms junk
    distilled --> remembered: Cognee accepts note
    distilled --> remember_failed: submit fails
    remember_failed --> remembered: retry succeeds
    skipped --> [*]
    remembered --> [*]
```

| Status | Meaning | Resume behavior |
|---|---|---|
| absent | Never attempted | Distill |
| `error` | Transient distillation failure | Distill again |
| `skipped` | Confirmed junk | Final |
| `distilled` | Note exists on disk | Submit to Cognee |
| `remember-failed` | Submission failed | Retry submission |
| `remembered` | Cognee accepted the note | Final |

Cognee separately tracks whether each accepted document completed graph and
vector processing.

Skipped source IDs are retained in both `progress.json` and `var/skipped.json`.
They can be reviewed or re-evaluated at any time with `--reparse-skipped`.
Changing `DISTILL_PROMPT_VERSION` also invalidates old non-remembered decisions
so a revised retention policy can reprocess them automatically.

## Failure boundaries

| Failure | Recovery |
|---|---|
| Process killed during distillation | At most the active session repeats |
| Process killed after note write | Persisted note reloads on restart |
| Submission fails | State becomes `remember-failed`; next run retries |
| Cognee container recreated | Named volume preserves processed memory |
| Source grows during the run | Later incremental run or live plugin captures additions |

## Performance model

Phase 1 is dominated by LLM prefill and decode and can use multiple workers.
Phase 2 is dominated by schema-constrained LLM calls; embedding is usually a
small share of wall time. Beyond the GPU's memory-bandwidth limit, more
concurrency lowers per-request speed without increasing total throughput.

Measure **completed sessions or documents per hour**, not one request's displayed
tokens per second.
