# OpenCode connector

## Supported schema

The connector targets current OpenCode SQLite storage:

```text
session(id, title, directory, time_created, ...)
message(id, session_id, time_created, data JSON, ...)
part(id, message_id, session_id, time_created, data JSON, ...)
```

Message role is stored inside `message.data`. Content is stored in `part.data`; current databases do not embed `parts` inside `message.data`.

The source is opened as:

```python
sqlite3.connect(f"file:{path}?mode=ro", uri=True)
```

No source table is created, altered, vacuumed, or indexed.

## Session discovery

Sessions are grouped by `session.id`, ordered newest-first, and annotated with message counts. `--limit` and `--offset` apply after ordering.

Because discovery occurs at process launch, sessions created later are not part of that run. Run the connector again or use Cognee's live OpenCode plugin for ongoing capture.

## Transcript reconstruction

Parts are joined to their parent message, labeled with the role from
`message.data`, and ordered by message creation time and part creation time.
Supported part types:

| Type | Treatment |
|---|---|
| `text` | retained, bounded per part |
| `reasoning` | retained only as a short hint; final output must not expose chain-of-thought |
| `tool` | tool name + bounded input/output |
| `step-start`, `step-finish` | discarded |

The connector currently labels text parts conservatively because source variants differ. Future connector revisions should explicitly join message role into each part to improve speaker attribution.

## Compaction

Default transcript budget is 18,000 characters:

- first 6,000 characters: problem statement and context;
- remaining 12,000 characters from the end: decisions and outcome;
- middle replaced by a truncation marker.

Tool outputs are capped independently so command logs cannot consume the entire budget.

## Distillation contract

The LLM must keep only:

- decisions and rationale;
- reusable patterns and workflows;
- gotchas and successful fixes;
- error causes and solutions;
- project facts, exact paths, symbols, commands, and errors.

Expected Markdown sections are `Summary`, `Decisions`, `Patterns & Gotchas`, `Errors & Fixes`, `Files & Symbols`, and `Project Context`; empty sections may be omitted. Exact `JUNK` is the only model-level discard signal.

## Known limits

- No incremental timestamp watermark yet; resume keys by immutable session ID.
- Session edits after `remembered` are not reprocessed automatically.
- Regex scrubbing is defense-in-depth, not a complete DLP system.
- Attachments and image content are not reconstructed.
