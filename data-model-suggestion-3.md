# Data Model Suggestion 3: Hybrid Relational + JSONB

> Project: AI Prompt Management System · Created: 2026-05-20

## Philosophy

This model uses relational tables for the structural backbone — entities, relationships, foreign keys, and core indexed columns — while delegating variable, provider-specific, and rapidly-evolving data to JSONB columns. The result is a schema that is far leaner than a fully normalised model (fewer tables, fewer JOINs) while retaining the query power of PostgreSQL's JSONB operators and GIN indexes.

The key insight driving this design is that prompt management spans multiple LLM providers, each with different configuration parameters, message formats, and tool-calling conventions. A fully normalised model would need separate tables or columns for every provider's quirks. A JSONB hybrid stores the common fields (name, version, type) relationally and the variable parts (model config, tool definitions, response format instructions) as typed JSONB. When a new provider appears or an existing provider adds a new parameter, no schema migration is needed — just update the JSONB structure.

This is the approach most SaaS startups take in practice. It optimises for development velocity: a small team can ship an MVP quickly, add provider support without migrations, and still write efficient queries against the relational core. The JSONB columns are not opaque blobs — PostgreSQL's `@>`, `?`, `->`, and `->>` operators, combined with GIN indexes, make them queryable and indexable.

**Best for:** Rapid MVP development, multi-provider support with provider-specific configuration, teams that want relational integrity without migration overhead for every new field.

**Trade-offs:**
- (+) Fewer tables than a normalised model (roughly half)
- (+) Adding new provider configs or metadata fields requires no migration
- (+) JSONB columns are queryable via PostgreSQL operators and indexable via GIN
- (+) Single-query prompt retrieval (no JOINs to assemble messages + config + variables)
- (-) JSONB fields lack database-enforced type constraints — validation must happen at application level
- (-) Complex JSONB queries can be slower than equivalent relational queries on indexed columns
- (-) Schema documentation burden: JSONB structures must be documented separately (JSON Schema)
- (-) ORMs may not fully leverage JSONB query capabilities

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| OpenAI Chat Completions Message Schema | `prompt_versions.messages` JSONB stores the full message array in OpenAI format |
| JSON Schema Draft 2020-12 | JSONB column structures are documented as JSON Schemas for validation |
| Semantic Versioning 2.0.0 | `prompt_versions.version_number` auto-increments per prompt |
| OpenTelemetry GenAI Semantic Conventions | `trace_spans.attributes` JSONB uses OTel attribute names as keys |
| ISO/IEC 42001:2023 (AIMS) | `audit_log` table with JSONB payloads provides change control evidence |
| Jinja2 / Mustache | `prompt_versions.template_format` declares the templating engine |
| OAuth 2.0 / JWT | `api_keys` table with scoped access per project |

---

## Multi-Tenancy & Access Control

```sql
-- ============================================================
-- ORGANISATIONS, PROJECTS, USERS
-- ============================================================

CREATE TABLE organisations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            TEXT NOT NULL,
    slug            TEXT NOT NULL UNIQUE,
    settings        JSONB NOT NULL DEFAULT '{}',
    -- settings example:
    -- {
    --   "billing_plan": "team",
    --   "sso": {"provider": "okta", "domain": "company.okta.com", "client_id": "..."},
    --   "default_model": "gpt-4o",
    --   "data_retention_days": 90
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email           TEXT NOT NULL UNIQUE,
    name            TEXT NOT NULL,
    avatar_url      TEXT,
    auth_provider   TEXT NOT NULL DEFAULT 'email',
    auth_provider_id TEXT,
    preferences     JSONB NOT NULL DEFAULT '{}',
    -- preferences example:
    -- {"theme": "dark", "default_project": "uuid", "notification_prefs": {"email": true, "slack": false}}
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE memberships (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id) ON DELETE CASCADE,
    project_id      UUID REFERENCES projects(id) ON DELETE CASCADE,  -- null = org-level membership
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    role            TEXT NOT NULL DEFAULT 'member',     -- owner, admin, editor, viewer
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organisation_id, project_id, user_id)
);

CREATE TABLE projects (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id) ON DELETE CASCADE,
    name            TEXT NOT NULL,
    slug            TEXT NOT NULL,
    settings        JSONB NOT NULL DEFAULT '{}',
    -- settings example:
    -- {
    --   "default_provider": "openai",
    --   "default_model": "gpt-4o",
    --   "environments": ["production", "staging", "dev"],
    --   "protected_labels": ["production"],
    --   "webhook_url": "https://company.com/hooks/prompt-changes",
    --   "git_sync": {"repo": "company/prompts", "branch": "main", "enabled": true}
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organisation_id, slug)
);

CREATE TABLE api_keys (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    name            TEXT NOT NULL,
    key_hash        TEXT NOT NULL UNIQUE,
    key_prefix      TEXT NOT NULL,
    scopes          TEXT[] NOT NULL DEFAULT '{read}',
    environment     TEXT,
    expires_at      TIMESTAMPTZ,
    last_used_at    TIMESTAMPTZ,
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_memberships_user ON memberships(user_id);
CREATE INDEX idx_memberships_org ON memberships(organisation_id);
CREATE INDEX idx_api_keys_project ON api_keys(project_id);
CREATE INDEX idx_api_keys_prefix ON api_keys(key_prefix);
```

## Prompt Management

```sql
-- ============================================================
-- PROMPTS AND VERSIONS (JSONB for messages, config, variables)
-- ============================================================

CREATE TABLE prompts (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    name            TEXT NOT NULL,
    slug            TEXT NOT NULL,
    prompt_type     TEXT NOT NULL DEFAULT 'chat',       -- chat, text
    description     TEXT,
    tags            TEXT[] DEFAULT '{}',
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (project_id, slug)
);

CREATE TABLE prompt_versions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    prompt_id       UUID NOT NULL REFERENCES prompts(id) ON DELETE CASCADE,
    version_number  INTEGER NOT NULL,
    template_format TEXT NOT NULL DEFAULT 'jinja2',

    -- JSONB: full prompt content in one column
    messages        JSONB NOT NULL,
    -- Chat prompt example:
    -- [
    --   {"role": "system", "content": "You are a {{persona}}. Always respond in {{language}}."},
    --   {"role": "user", "content": "{{user_query}}"}
    -- ]
    -- Text prompt example:
    -- [{"role": "user", "content": "Summarise the following: {{document}}"}]

    -- JSONB: variable definitions
    variables       JSONB NOT NULL DEFAULT '[]',
    -- [
    --   {"name": "persona", "type": "string", "required": true, "default": "helpful assistant"},
    --   {"name": "language", "type": "string", "required": true, "default": "English"},
    --   {"name": "user_query", "type": "string", "required": true}
    -- ]

    -- JSONB: per-provider model configuration
    model_config    JSONB NOT NULL DEFAULT '{}',
    -- {
    --   "openai": {
    --     "model": "gpt-4o",
    --     "temperature": 0.7,
    --     "max_tokens": 2048,
    --     "response_format": {"type": "json_object"}
    --   },
    --   "anthropic": {
    --     "model": "claude-sonnet-4",
    --     "temperature": 0.7,
    --     "max_tokens": 2048,
    --     "thinking": {"type": "enabled", "budget_tokens": 1024}
    --   },
    --   "google": {
    --     "model": "gemini-2.0-flash",
    --     "temperature": 0.7,
    --     "maxOutputTokens": 2048
    --   }
    -- }

    -- JSONB: tool definitions (if the prompt uses function calling)
    tools           JSONB,
    -- [
    --   {
    --     "type": "function",
    --     "function": {
    --       "name": "search_documents",
    --       "description": "Search the knowledge base",
    --       "parameters": {"type": "object", "properties": {"query": {"type": "string"}}}
    --     }
    --   }
    -- ]

    commit_message  TEXT,
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (prompt_id, version_number)
);

-- GIN index on messages for content search
CREATE INDEX idx_prompt_versions_messages ON prompt_versions USING GIN (messages);
-- GIN index on model_config for provider queries
CREATE INDEX idx_prompt_versions_model_config ON prompt_versions USING GIN (model_config);

CREATE INDEX idx_prompts_project ON prompts(project_id);
CREATE INDEX idx_prompts_tags ON prompts USING GIN (tags);
CREATE INDEX idx_prompt_versions_prompt ON prompt_versions(prompt_id);
```

## Deployment & Labels

```sql
-- ============================================================
-- DEPLOYMENT LABELS
-- ============================================================

CREATE TABLE deployment_labels (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    prompt_id       UUID NOT NULL REFERENCES prompts(id) ON DELETE CASCADE,
    label           TEXT NOT NULL,
    version_id      UUID NOT NULL REFERENCES prompt_versions(id),
    is_protected    BOOLEAN NOT NULL DEFAULT false,
    updated_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (prompt_id, label)
);

CREATE INDEX idx_deployment_labels_prompt ON deployment_labels(prompt_id);
```

## A/B Testing & Experiments

```sql
-- ============================================================
-- EXPERIMENTS (variants stored as JSONB array)
-- ============================================================

CREATE TABLE experiments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    name            TEXT NOT NULL,
    description     TEXT,
    status          TEXT NOT NULL DEFAULT 'draft',       -- draft, running, paused, completed
    prompt_id       UUID NOT NULL REFERENCES prompts(id),

    -- JSONB: variant definitions with traffic splits
    variants        JSONB NOT NULL,
    -- [
    --   {"name": "control", "version_id": "uuid", "traffic_pct": 50},
    --   {"name": "variant-a", "version_id": "uuid", "traffic_pct": 30},
    --   {"name": "variant-b", "version_id": "uuid", "traffic_pct": 20}
    -- ]

    -- JSONB: targeting rules for user segment filtering
    targeting       JSONB NOT NULL DEFAULT '{}',
    -- {
    --   "include_segments": ["enterprise", "beta"],
    --   "exclude_user_ids": ["user-123"],
    --   "geo": ["US", "EU"]
    -- }

    -- JSONB: result summary (populated on completion)
    results         JSONB,
    -- {
    --   "winner": "variant-a",
    --   "metrics": {
    --     "control": {"avg_score": 0.82, "p95_latency_ms": 1200, "cost_per_request": 0.0034},
    --     "variant-a": {"avg_score": 0.91, "p95_latency_ms": 980, "cost_per_request": 0.0028}
    --   },
    --   "statistical_significance": 0.95
    -- }

    started_at      TIMESTAMPTZ,
    ended_at        TIMESTAMPTZ,
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE experiment_assignments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    experiment_id   UUID NOT NULL REFERENCES experiments(id) ON DELETE CASCADE,
    external_user_id TEXT NOT NULL,
    variant_name    TEXT NOT NULL,                       -- matches variants[].name
    assigned_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (experiment_id, external_user_id)
);

CREATE INDEX idx_experiments_project ON experiments(project_id);
CREATE INDEX idx_experiments_prompt ON experiments(prompt_id);
CREATE INDEX idx_experiment_assignments_user ON experiment_assignments(external_user_id);
```

## Evaluation

```sql
-- ============================================================
-- DATASETS, EVALUATORS, AND EVALUATION RUNS
-- ============================================================

CREATE TABLE datasets (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    name            TEXT NOT NULL,
    description     TEXT,
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (project_id, name)
);

CREATE TABLE dataset_cases (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    dataset_id      UUID NOT NULL REFERENCES datasets(id) ON DELETE CASCADE,
    input           JSONB NOT NULL,                     -- variable values: {"user_query": "...", "language": "en"}
    expected_output TEXT,
    metadata        JSONB DEFAULT '{}',                 -- {"difficulty": "hard", "category": "edge-case", "source": "production"}
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE evaluators (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    name            TEXT NOT NULL,
    evaluator_type  TEXT NOT NULL,                       -- llm_judge, code, human, regex, similarity

    -- JSONB: evaluator-specific configuration
    config          JSONB NOT NULL,
    -- llm_judge example:
    -- {
    --   "model": "gpt-4o",
    --   "rubric": "Rate the response on a scale of 1-5 for accuracy...",
    --   "scale_min": 1, "scale_max": 5,
    --   "pass_threshold": 3
    -- }
    -- code example:
    -- {
    --   "language": "python",
    --   "source": "def evaluate(output, expected):\n    return len(output) > 10",
    --   "pass_threshold": 1.0
    -- }
    -- similarity example:
    -- {
    --   "method": "cosine",
    --   "embedding_model": "text-embedding-3-small",
    --   "pass_threshold": 0.85
    -- }

    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (project_id, name)
);

CREATE TABLE evaluation_runs (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    dataset_id      UUID NOT NULL REFERENCES datasets(id),
    version_id      UUID NOT NULL REFERENCES prompt_versions(id),
    evaluator_ids   UUID[] NOT NULL,                    -- references evaluators(id)
    status          TEXT NOT NULL DEFAULT 'pending',
    provider        TEXT,                               -- which provider was used for this run
    model           TEXT,                               -- which model was used

    -- JSONB: aggregated results
    summary         JSONB,
    -- {
    --   "total_cases": 50,
    --   "passed": 42,
    --   "failed": 8,
    --   "pass_rate": 0.84,
    --   "by_evaluator": {
    --     "accuracy": {"avg": 4.2, "min": 1, "max": 5, "pass_rate": 0.88},
    --     "relevance": {"avg": 3.8, "min": 2, "max": 5, "pass_rate": 0.80}
    --   },
    --   "avg_latency_ms": 1450,
    --   "total_cost_usd": 0.85
    -- }

    started_at      TIMESTAMPTZ,
    completed_at    TIMESTAMPTZ,
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE evaluation_results (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    run_id          UUID NOT NULL REFERENCES evaluation_runs(id) ON DELETE CASCADE,
    case_id         UUID NOT NULL REFERENCES dataset_cases(id),
    evaluator_id    UUID NOT NULL REFERENCES evaluators(id),
    output          TEXT,                                -- actual model output
    score           DOUBLE PRECISION,
    passed          BOOLEAN,
    reasoning       TEXT,                                -- LLM judge explanation

    -- JSONB: per-result metrics
    metrics         JSONB DEFAULT '{}',
    -- {
    --   "latency_ms": 1234,
    --   "input_tokens": 450,
    --   "output_tokens": 200,
    --   "cost_usd": 0.0032,
    --   "finish_reason": "stop"
    -- }

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_datasets_project ON datasets(project_id);
CREATE INDEX idx_dataset_cases_dataset ON dataset_cases(dataset_id);
CREATE INDEX idx_evaluation_runs_version ON evaluation_runs(version_id);
CREATE INDEX idx_evaluation_results_run ON evaluation_results(run_id);
```

## Tracing & Observability

```sql
-- ============================================================
-- TRACES AND SPANS (with JSONB for OTel attributes)
-- ============================================================

CREATE TABLE traces (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    trace_id        TEXT NOT NULL,
    name            TEXT,
    external_user_id TEXT,
    session_id      TEXT,
    tags            TEXT[] DEFAULT '{}',
    metadata        JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (project_id, trace_id)
);

CREATE TABLE trace_spans (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    trace_id        UUID NOT NULL REFERENCES traces(id) ON DELETE CASCADE,
    span_id         TEXT NOT NULL,
    parent_span_id  TEXT,
    name            TEXT NOT NULL,
    span_type       TEXT NOT NULL,                       -- generation, retrieval, tool, chain

    -- Core relational fields for common queries
    prompt_id       UUID REFERENCES prompts(id),
    version_id      UUID REFERENCES prompt_versions(id),
    provider        TEXT,
    model           TEXT,
    input_tokens    INTEGER,
    output_tokens   INTEGER,
    latency_ms      INTEGER,
    cost_usd        DOUBLE PRECISION,
    started_at      TIMESTAMPTZ NOT NULL,
    ended_at        TIMESTAMPTZ,

    -- JSONB: full OTel attributes (superset of the relational fields above)
    attributes      JSONB NOT NULL DEFAULT '{}',
    -- {
    --   "gen_ai.system": "openai",
    --   "gen_ai.request.model": "gpt-4o",
    --   "gen_ai.usage.input_tokens": 450,
    --   "gen_ai.usage.output_tokens": 200,
    --   "gen_ai.response.finish_reasons": ["stop"],
    --   "gen_ai.request.temperature": 0.7,
    --   "gen_ai.request.max_tokens": 2048
    -- }

    -- JSONB: input/output content (optional, may be disabled for privacy)
    input_content   JSONB,
    output_content  JSONB,

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE trace_scores (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    trace_id        UUID NOT NULL REFERENCES traces(id) ON DELETE CASCADE,
    span_id         UUID REFERENCES trace_spans(id),
    name            TEXT NOT NULL,
    value           DOUBLE PRECISION,
    string_value    TEXT,
    source          TEXT NOT NULL,                       -- api, human, llm_judge
    comment         TEXT,
    metadata        JSONB DEFAULT '{}',
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_traces_project ON traces(project_id);
CREATE INDEX idx_traces_created ON traces(project_id, created_at DESC);
CREATE INDEX idx_traces_user ON traces(external_user_id) WHERE external_user_id IS NOT NULL;
CREATE INDEX idx_trace_spans_trace ON trace_spans(trace_id);
CREATE INDEX idx_trace_spans_prompt ON trace_spans(prompt_id) WHERE prompt_id IS NOT NULL;
CREATE INDEX idx_trace_spans_model ON trace_spans(provider, model);
CREATE INDEX idx_trace_spans_attributes ON trace_spans USING GIN (attributes);
CREATE INDEX idx_trace_scores_trace ON trace_scores(trace_id);
```

## Cost Tracking & Audit

```sql
-- ============================================================
-- MODEL PRICING AND COST AGGREGATION
-- ============================================================

CREATE TABLE model_pricing (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    provider        TEXT NOT NULL,
    model           TEXT NOT NULL,
    input_cost_per_1k  DOUBLE PRECISION NOT NULL,
    output_cost_per_1k DOUBLE PRECISION NOT NULL,
    effective_from  DATE NOT NULL,
    effective_to    DATE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (provider, model, effective_from)
);

-- ============================================================
-- AUDIT LOG (lightweight, JSONB-based)
-- ============================================================

CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    entity_type     TEXT NOT NULL,                       -- prompt, experiment, dataset, deployment
    entity_id       UUID NOT NULL,
    action          TEXT NOT NULL,                       -- created, updated, deleted, label_assigned, etc.
    actor_id        UUID REFERENCES users(id),
    changes         JSONB NOT NULL,                      -- before/after diff
    -- changes example:
    -- {
    --   "before": {"label": "production", "version_id": "uuid-old"},
    --   "after": {"label": "production", "version_id": "uuid-new"}
    -- }
    metadata        JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_audit_log_project ON audit_log(project_id, created_at DESC);
CREATE INDEX idx_audit_log_entity ON audit_log(entity_type, entity_id);
```

## Example Queries

### Retrieve a prompt by name and label (the hot path)

```sql
SELECT pv.messages, pv.model_config, pv.variables, pv.tools
FROM prompts p
JOIN deployment_labels dl ON dl.prompt_id = p.id AND dl.label = 'production'
JOIN prompt_versions pv ON pv.id = dl.version_id
WHERE p.project_id = '{{project_id}}'
  AND p.slug = '{{prompt_slug}}';
```

### Find all prompts configured for Anthropic

```sql
SELECT p.name, pv.version_number, pv.model_config->'anthropic'->>'model' AS model
FROM prompt_versions pv
JOIN prompts p ON p.id = pv.prompt_id
WHERE pv.model_config ? 'anthropic';
```

### Search prompt content for specific instructions

```sql
SELECT p.name, pv.version_number
FROM prompt_versions pv
JOIN prompts p ON p.id = pv.prompt_id
WHERE pv.messages @> '[{"content": "JSON"}]'::jsonb;
-- Note: this uses GIN index containment check
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Multi-Tenancy & Auth | 5 | organisations, users, memberships (unified), projects, api_keys |
| Prompt Management | 2 | prompts, prompt_versions (messages/config/variables all in JSONB) |
| Deployment | 1 | deployment_labels |
| A/B Testing | 2 | experiments (variants in JSONB), experiment_assignments |
| Evaluation | 4 | datasets, dataset_cases, evaluators, evaluation_runs |
| Eval Results | 1 | evaluation_results (metrics in JSONB) |
| Tracing | 3 | traces, trace_spans (attributes in JSONB), trace_scores |
| Cost & Audit | 2 | model_pricing, audit_log |
| **Total** | **20** | ~26% fewer tables than the normalised model |

---

## Key Design Decisions

1. **Prompt messages, variables, model_config, and tools in JSONB** — this is the single biggest simplification. A normalised model needs prompt_messages, prompt_variables, prompt_model_config, and prompt_tools as separate tables. The hybrid model stores them all on the prompt_versions row, enabling single-query prompt retrieval with no JOINs.

2. **Unified memberships table** — instead of separate organisation_memberships and project_memberships tables, a single memberships table with a nullable project_id handles both org-level and project-level roles. This reduces table count and simplifies permission checks.

3. **Organisation and project settings in JSONB** — SSO configuration, Git sync settings, webhook URLs, protected label lists, and other settings that vary by deployment are stored as JSONB rather than as separate columns or tables. This avoids frequent ALTER TABLE migrations as the settings surface evolves.

4. **Experiment variants as JSONB array** — traffic splits, variant definitions, and results are all stored as JSONB on the experiments table. Only the experiment_assignments table (which needs fast lookups by external_user_id) is relational.

5. **Dual representation for trace span attributes** — common query fields (provider, model, input_tokens, output_tokens, latency_ms) are extracted into relational columns for fast indexed queries, while the full OTel attribute set is stored in a JSONB `attributes` column. This avoids schema changes when new OTel attributes are standardised.

6. **Lightweight audit_log instead of event sourcing** — for teams that need audit trails but not full event replay, a simple audit_log table with JSONB before/after diffs provides compliance evidence without the complexity of event sourcing infrastructure.

7. **GIN indexes on key JSONB columns** — messages, model_config, and trace attributes all have GIN indexes to support containment queries (`@>`) and key existence checks (`?`). This makes JSONB columns queryable at near-relational speed for common access patterns.

8. **Evaluator config in JSONB** — different evaluator types (llm_judge, code, regex, similarity) have fundamentally different configuration shapes. JSONB accommodates all of them without separate tables or polymorphic columns.
