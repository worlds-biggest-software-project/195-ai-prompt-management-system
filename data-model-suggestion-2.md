# Data Model Suggestion 2: Event-Sourced / Audit-First

> Project: AI Prompt Management System · Created: 2026-05-20

## Philosophy

This model treats every state change in the system as an immutable event appended to a central event store. The current state of any entity — a prompt, a deployment label, an evaluation run — is derived by replaying its events in order. Materialised read models (projections) provide fast query access for the UI and API, but the event log is the single source of truth.

This architecture is a natural fit for a prompt management system because the domain inherently demands full auditability. ISO/IEC 42001 requires documented change control for AI systems. Enterprise customers need to answer questions like "who changed this prompt, when, and what was the previous version?" and "what prompt text was live in production on March 15th at 2:00 PM?" An event-sourced system answers these questions by design rather than through bolted-on audit tables.

The CQRS (Command Query Responsibility Segregation) pattern complements event sourcing: write operations (commands) append events; read operations query purpose-built projections optimised for specific access patterns. This allows the system to maintain a prompt-version timeline, a deployment history, a cost dashboard, and evaluation analytics as independent read models — each optimised for its own query pattern — all derived from the same event stream.

**Best for:** Regulated environments requiring full audit trails, teams that need temporal queries ("what was true at time T?"), and organisations planning to build AI-powered analytics over prompt change patterns.

**Trade-offs:**
- (+) Complete, immutable audit trail by design — every change is a first-class record
- (+) Temporal queries are trivial: replay events to any point in time
- (+) Read models can be rebuilt or new ones created without touching the source of truth
- (+) Natural fit for streaming analytics and real-time dashboards
- (-) Higher implementation complexity — event replay, projection management, eventual consistency
- (-) Read models may lag behind writes (eventual consistency)
- (-) Schema evolution of events requires careful versioning (event upcasting)
- (-) Debugging requires understanding both the event stream and the projected state

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| ISO/IEC 42001:2023 (AIMS) | Event store IS the audit trail — every change to prompts, labels, and configs is an immutable event |
| OpenTelemetry GenAI Semantic Conventions | Trace events use OTel attribute names; trace projections align with GenAI span conventions |
| Semantic Versioning 2.0.0 | Version numbers derived from `PromptVersionCreated` event sequence |
| OWASP LLM Top 10 | Security evaluation events carry OWASP category mappings |
| NIST AI RMF | Event stream provides the Measure (evaluation events) and Manage (deployment events) audit evidence |
| OpenAI Chat Completions Schema | Prompt content within events uses the system/user/assistant message format |

---

## Event Store

```sql
-- ============================================================
-- CORE EVENT STORE
-- ============================================================

CREATE TABLE events (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    stream_id       UUID NOT NULL,                      -- aggregate root ID (e.g., prompt ID)
    stream_type     TEXT NOT NULL,                       -- prompt, experiment, dataset, trace
    event_type      TEXT NOT NULL,                       -- PromptCreated, VersionAdded, LabelAssigned, etc.
    event_version   INTEGER NOT NULL DEFAULT 1,          -- schema version of the event payload
    sequence_number BIGINT NOT NULL,                     -- global ordering (monotonic)
    payload         JSONB NOT NULL,                      -- event-specific data
    metadata        JSONB NOT NULL DEFAULT '{}',         -- actor, IP, correlation ID
    -- metadata example:
    -- {
    --   "actor_id": "uuid",
    --   "actor_email": "alice@company.com",
    --   "correlation_id": "uuid",
    --   "source_ip": "192.168.1.1",
    --   "user_agent": "PromptMgr-SDK/1.2.0"
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (stream_id, sequence_number)
);

-- Global ordering index for projections that consume all events
CREATE INDEX idx_events_sequence ON events(sequence_number);
-- Stream-specific replay
CREATE INDEX idx_events_stream ON events(stream_id, sequence_number);
-- Event type filtering for targeted projections
CREATE INDEX idx_events_type ON events(event_type, sequence_number);
-- Time-range queries
CREATE INDEX idx_events_created ON events(created_at);
```

## Event Type Catalogue

```sql
-- ============================================================
-- EVENT TYPE REFERENCE (documentation table, not enforced via FK)
-- ============================================================

-- Prompt lifecycle events:
--   PromptCreated          { project_id, name, slug, prompt_type, description, tags, created_by }
--   PromptUpdated          { name?, description?, tags? }
--   PromptDeleted          { deleted_by }
--   VersionCreated         { version_number, template_format, messages[], model_config{}, variables[], commit_message, created_by }
--   LabelAssigned          { label, version_id, previous_version_id, is_protected, assigned_by }
--   LabelRemoved           { label, removed_by }

-- Experiment events:
--   ExperimentCreated      { project_id, name, description, created_by }
--   ExperimentStarted      { variants: [{name, prompt_id, version_id, traffic_pct}] }
--   ExperimentPaused       { paused_by }
--   ExperimentCompleted    { winner_variant?, completed_by }
--   UserAssigned           { external_user_id, variant_name }

-- Evaluation events:
--   DatasetCreated         { project_id, name, description }
--   CaseAdded              { dataset_id, input{}, expected_output }
--   EvaluationRunStarted   { dataset_id, version_id, evaluator_ids[] }
--   EvaluationScoreRecorded { run_id, case_id, evaluator_id, score, passed, reasoning }
--   EvaluationRunCompleted { run_id, summary_scores{} }

-- Trace events (high-volume — consider separate stream or ClickHouse):
--   TraceStarted           { trace_id, external_user_id, session_id }
--   SpanRecorded           { span_id, parent_span_id, prompt_id, version_id, model, input_tokens, output_tokens, latency_ms, cost_usd }
--   ScoreAttached          { trace_id, span_id?, name, value, source }

-- Access control events:
--   ProjectCreated         { organisation_id, name, slug }
--   MemberAdded            { project_id, user_id, role }
--   MemberRemoved          { project_id, user_id }
--   ApiKeyCreated          { project_id, key_prefix, scopes[], environment }
--   ApiKeyRevoked          { key_id }
```

## Materialised Read Models (Projections)

```sql
-- ============================================================
-- PROJECTION: CURRENT PROMPT STATE
-- Rebuilt by replaying Prompt* and Version* events
-- ============================================================

CREATE TABLE proj_prompts (
    id              UUID PRIMARY KEY,                   -- = stream_id from events
    project_id      UUID NOT NULL,
    name            TEXT NOT NULL,
    slug            TEXT NOT NULL,
    prompt_type     TEXT NOT NULL,
    description     TEXT,
    tags            TEXT[] DEFAULT '{}',
    latest_version  INTEGER NOT NULL DEFAULT 0,
    is_deleted      BOOLEAN NOT NULL DEFAULT false,
    created_by      UUID,
    created_at      TIMESTAMPTZ NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL,
    UNIQUE (project_id, slug)
);

CREATE TABLE proj_prompt_versions (
    id              UUID PRIMARY KEY,
    prompt_id       UUID NOT NULL REFERENCES proj_prompts(id),
    version_number  INTEGER NOT NULL,
    template_format TEXT NOT NULL,
    messages        JSONB NOT NULL,                     -- full message array for fast retrieval
    -- messages example:
    -- [
    --   {"role": "system", "content": "You are a helpful assistant. User language: {{language}}"},
    --   {"role": "user", "content": "{{user_query}}"}
    -- ]
    model_config    JSONB NOT NULL DEFAULT '{}',
    -- model_config example:
    -- {
    --   "openai": {"model": "gpt-4o", "temperature": 0.7, "max_tokens": 2048},
    --   "anthropic": {"model": "claude-sonnet-4", "temperature": 0.7, "max_tokens": 2048}
    -- }
    variables       JSONB NOT NULL DEFAULT '[]',
    -- variables example:
    -- [
    --   {"name": "language", "type": "string", "required": true, "default": "en"},
    --   {"name": "user_query", "type": "string", "required": true}
    -- ]
    commit_message  TEXT,
    created_by      UUID,
    created_at      TIMESTAMPTZ NOT NULL,
    UNIQUE (prompt_id, version_number)
);

CREATE TABLE proj_deployment_labels (
    prompt_id       UUID NOT NULL REFERENCES proj_prompts(id),
    label           TEXT NOT NULL,
    version_id      UUID NOT NULL REFERENCES proj_prompt_versions(id),
    version_number  INTEGER NOT NULL,
    is_protected    BOOLEAN NOT NULL DEFAULT false,
    assigned_by     UUID,
    assigned_at     TIMESTAMPTZ NOT NULL,
    PRIMARY KEY (prompt_id, label)
);

-- ============================================================
-- PROJECTION: EXPERIMENT STATE
-- ============================================================

CREATE TABLE proj_experiments (
    id              UUID PRIMARY KEY,
    project_id      UUID NOT NULL,
    name            TEXT NOT NULL,
    description     TEXT,
    status          TEXT NOT NULL DEFAULT 'draft',
    variants        JSONB NOT NULL DEFAULT '[]',
    -- variants example:
    -- [
    --   {"name": "control", "prompt_id": "uuid", "version_id": "uuid", "traffic_pct": 50},
    --   {"name": "variant-a", "prompt_id": "uuid", "version_id": "uuid", "traffic_pct": 50}
    -- ]
    started_at      TIMESTAMPTZ,
    ended_at        TIMESTAMPTZ,
    created_by      UUID,
    created_at      TIMESTAMPTZ NOT NULL
);

-- ============================================================
-- PROJECTION: EVALUATION DASHBOARD
-- ============================================================

CREATE TABLE proj_evaluation_runs (
    id              UUID PRIMARY KEY,
    project_id      UUID NOT NULL,
    dataset_id      UUID NOT NULL,
    dataset_name    TEXT NOT NULL,                      -- denormalised for display
    prompt_id       UUID NOT NULL,
    prompt_name     TEXT NOT NULL,                      -- denormalised
    version_id      UUID NOT NULL,
    version_number  INTEGER NOT NULL,                   -- denormalised
    status          TEXT NOT NULL DEFAULT 'pending',
    total_cases     INTEGER NOT NULL DEFAULT 0,
    scored_cases    INTEGER NOT NULL DEFAULT 0,
    pass_rate       DOUBLE PRECISION,
    avg_score       DOUBLE PRECISION,
    avg_latency_ms  DOUBLE PRECISION,
    total_cost_usd  DOUBLE PRECISION,
    started_at      TIMESTAMPTZ,
    completed_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL
);

-- ============================================================
-- PROJECTION: COST ANALYTICS
-- ============================================================

CREATE TABLE proj_cost_daily (
    project_id      UUID NOT NULL,
    prompt_id       UUID,
    prompt_name     TEXT,
    version_number  INTEGER,
    provider        TEXT NOT NULL,
    model           TEXT NOT NULL,
    date            DATE NOT NULL,
    request_count   INTEGER NOT NULL DEFAULT 0,
    input_tokens    BIGINT NOT NULL DEFAULT 0,
    output_tokens   BIGINT NOT NULL DEFAULT 0,
    cost_usd        DOUBLE PRECISION NOT NULL DEFAULT 0,
    PRIMARY KEY (project_id, date, provider, model, prompt_id)
);

-- ============================================================
-- PROJECTION CHECKPOINT (tracks which events have been processed)
-- ============================================================

CREATE TABLE projection_checkpoints (
    projection_name TEXT PRIMARY KEY,                   -- e.g., 'prompts', 'experiments', 'cost_daily'
    last_sequence   BIGINT NOT NULL DEFAULT 0,
    last_processed  TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

## Snapshot Support

```sql
-- ============================================================
-- SNAPSHOTS (for aggregates with many events)
-- ============================================================

CREATE TABLE snapshots (
    stream_id       UUID NOT NULL,
    stream_type     TEXT NOT NULL,
    snapshot_version INTEGER NOT NULL,                  -- events up to this sequence
    state           JSONB NOT NULL,                     -- serialised aggregate state
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (stream_id, snapshot_version)
);
```

## Multi-Tenancy (also event-sourced)

```sql
-- ============================================================
-- PROJECTION: ORGANISATIONS, PROJECTS, USERS
-- (source of truth is Organisation* and Project* events)
-- ============================================================

CREATE TABLE proj_organisations (
    id              UUID PRIMARY KEY,
    name            TEXT NOT NULL,
    slug            TEXT NOT NULL UNIQUE,
    billing_plan    TEXT NOT NULL DEFAULT 'free',
    created_at      TIMESTAMPTZ NOT NULL
);

CREATE TABLE proj_users (
    id              UUID PRIMARY KEY,
    email           TEXT NOT NULL UNIQUE,
    name            TEXT NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL
);

CREATE TABLE proj_org_memberships (
    organisation_id UUID NOT NULL REFERENCES proj_organisations(id),
    user_id         UUID NOT NULL REFERENCES proj_users(id),
    role            TEXT NOT NULL DEFAULT 'member',
    PRIMARY KEY (organisation_id, user_id)
);

CREATE TABLE proj_projects (
    id              UUID PRIMARY KEY,
    organisation_id UUID NOT NULL REFERENCES proj_organisations(id),
    name            TEXT NOT NULL,
    slug            TEXT NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL,
    UNIQUE (organisation_id, slug)
);

CREATE TABLE proj_project_memberships (
    project_id      UUID NOT NULL REFERENCES proj_projects(id),
    user_id         UUID NOT NULL REFERENCES proj_users(id),
    role            TEXT NOT NULL DEFAULT 'viewer',
    PRIMARY KEY (project_id, user_id)
);

CREATE TABLE proj_api_keys (
    id              UUID PRIMARY KEY,
    project_id      UUID NOT NULL REFERENCES proj_projects(id),
    key_hash        TEXT NOT NULL UNIQUE,
    key_prefix      TEXT NOT NULL,
    scopes          TEXT[] NOT NULL DEFAULT '{read}',
    environment     TEXT,
    created_at      TIMESTAMPTZ NOT NULL
);
```

## Example Queries

### Temporal query: "What prompt was in production on March 15th?"

```sql
-- Replay LabelAssigned events to find which version was live at a given time
SELECT payload->>'version_id' AS version_id,
       payload->>'label' AS label,
       created_at
FROM events
WHERE stream_type = 'prompt'
  AND stream_id = '{{prompt_id}}'
  AND event_type = 'LabelAssigned'
  AND payload->>'label' = 'production'
  AND created_at <= '2026-03-15T14:00:00Z'
ORDER BY sequence_number DESC
LIMIT 1;
```

### Audit query: "Show me all changes to this prompt in the last 30 days"

```sql
SELECT event_type,
       payload,
       metadata->>'actor_email' AS changed_by,
       created_at
FROM events
WHERE stream_id = '{{prompt_id}}'
  AND created_at >= now() - INTERVAL '30 days'
ORDER BY sequence_number ASC;
```

### Rebuilding a projection from scratch

```sql
-- Reset checkpoint
UPDATE projection_checkpoints
SET last_sequence = 0, updated_at = now()
WHERE projection_name = 'prompts';

-- Truncate and replay
TRUNCATE proj_prompts, proj_prompt_versions, proj_deployment_labels;

-- Application code then replays all events with stream_type = 'prompt'
-- from sequence_number 0, updating proj_* tables as it goes.
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Event Store | 1 | Single `events` table — the source of truth |
| Event Metadata | 0 | Event types are documented, not enforced via tables |
| Snapshots | 1 | For aggregates with many events |
| Projection Infrastructure | 1 | projection_checkpoints |
| Projection: Prompts | 3 | proj_prompts, proj_prompt_versions, proj_deployment_labels |
| Projection: Experiments | 1 | proj_experiments (denormalised with JSONB variants) |
| Projection: Evaluations | 1 | proj_evaluation_runs (summary-level) |
| Projection: Cost | 1 | proj_cost_daily |
| Projection: Multi-Tenancy | 6 | proj_organisations, proj_users, proj_org_memberships, proj_projects, proj_project_memberships, proj_api_keys |
| **Total** | **15** | Plus the event type catalogue (documentation only) |

---

## Key Design Decisions

1. **Single events table** rather than per-aggregate event tables. This simplifies infrastructure (one table to partition, backup, and replicate) and allows cross-aggregate projections to consume from a single ordered stream. The `stream_type` column enables filtered reads.

2. **Global monotonic sequence_number** rather than per-stream versioning. This enables projections to checkpoint their position in the global stream and resume from where they left off, even when processing events from multiple aggregates.

3. **Projections are disposable** — they can be truncated and rebuilt from the event store at any time. This means the read model schema can evolve freely without data migration concerns. Adding a new dashboard? Create a new projection and replay.

4. **JSONB for event payloads** rather than typed columns. Events are schema-on-read; the event_version field allows the application to upcast old event formats to current versions during replay.

5. **Trace events noted but potentially external** — in a high-volume production system, trace/span events may overwhelm the PostgreSQL event store. The design anticipates that trace events may be stored in ClickHouse (as Langfuse v3 does) while prompt lifecycle events remain in PostgreSQL.

6. **Snapshot table** allows long-lived aggregates (e.g., a prompt with hundreds of versions) to avoid replaying all events on every load. The application stores periodic snapshots and replays only events after the last snapshot.

7. **Projection denormalisation is deliberate** — proj_evaluation_runs includes prompt_name and dataset_name directly, avoiding JOINs in the read path. This is the CQRS benefit: reads are fast and simple; writes go through the event store.

8. **Metadata captures actor context** on every event, providing the compliance audit trail required by ISO/IEC 42001 without a separate audit_log table.
