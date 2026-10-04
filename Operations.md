# Operations

## Preflight

```bash
cp .env.example .env
docker compose up -d
curl -f http://localhost:8010/health
python3 backfill.py --stats
```

Verify the configured chat and embedding model IDs against the inference server's `/v1/models` response.

## Smoke test

Always use an isolated dataset:

```bash
python3 backfill.py --limit 3 --dataset kb_smoke \
  --recall "What durable decisions appear in these sessions?"
```

Review:

1. `var/distilled/*.md` contains concise notes, not raw logs.
2. Cognee processing status reaches completed.
3. Recall returns a grounded answer.
4. Container logs show no structured-output retries or rollback.

Delete the smoke dataset through `/api/v1/forget`, Swagger, or the UI before the real run.

## Launch

```bash
nohup python3 backfill.py --dataset knowledge_base \
  > backfill.log 2>&1 < /dev/null &
echo $! > backfill.pid

nohup ./monitor.sh >/dev/null 2>&1 < /dev/null &
echo $! > monitor.pid
```

## Monitor

```bash
tail -f backfill.log
tail -n 30 monitor.log

python3 - <<'PY'
import json
from collections import Counter
p = json.load(open("progress.json"))
print(Counter(v["status"] for v in p.values()), len(p))
PY
```

For phase 2, inspect dataset status:

```bash
curl -s http://localhost:8010/api/v1/datasets
curl -s http://localhost:8010/api/v1/datasets/<dataset-id>/processing-status
```

## Pause and resume

```bash
kill "$(cat backfill.pid)"
# Later: run the identical launch command.
```

Resume is lossless because accepted notes already exist in `var/distilled/`. `progress.json` alone is not sufficient; back up both together.

## Review or reparse skipped sessions

Skipped sessions are never deleted from the source and their IDs remain in:

- `progress.json` — complete state machine;
- `var/skipped.json` — title, directory, reason, and prompt version for review.

Re-evaluate only skipped sessions:

```bash
python3 backfill.py --dataset knowledge_base --reparse-skipped
```

Re-distill all non-remembered sessions after a major prompt-policy change:

```bash
DISTILL_PROMPT_VERSION=work-history-v3 \
  python3 backfill.py --dataset knowledge_base --reparse-all
```

## Finish

When every dataset item is complete:

```bash
python3 backfill.py --dataset knowledge_base --improve \
  --recall "What decisions were made about authentication?" \
           "Which recurring failures have known fixes?"
```

Spot-check at least ten questions against the source history. Prefer questions with known exact answers, path names, or error strings.

## Backup

Connector checkpoint:

```bash
tar -czf connector-checkpoint.tgz progress.json var/distilled/
```

Cognee knowledge base:

```bash
docker run --rm \
  -v cognee-backfill_cognee_storage:/data \
  -v "$PWD":/backup alpine \
  tar -czf /backup/cognee-storage.tgz -C /data .
```

Stop writers or accept a crash-consistent rather than transaction-consistent volume archive.

## Cleanup

- Keep `var/distilled/` until ingestion and recall verification pass.
- After successful backup, it may be archived or deleted; Cognee retains its own processed document text and graph/vector state.
- Delete test datasets explicitly. They are intentionally not garbage-collected.
- `docker compose down` preserves the named volume. `docker compose down -v` destroys the knowledge base.
