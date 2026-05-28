# Data Model Suggestion 1: Entity-Centric Normalized Relational

> Project: AI Prompt Management System · Created: 2026-05-20

## Philosophy

This model treats every concept in the prompt management lifecycle as a distinct, strongly-typed relational entity. Prompts, versions, labels, evaluations, experiments, traces, and cost records each get their own table with explicit foreign keys and referential integrity constraints. The schema is designed so that the database itself enforces business rules — a prompt version cannot exist without a parent prompt, an evaluation result cannot exist without both a dataset case and a prompt version, and a deployment label always points to exactly one version.

This approach mirrors how Langfuse and Braintrust structure their data: a clear object model (prompts, versions, labels, datasets, scores) with well-defined relationships. It is the natural choice for a platform where data integrity, complex cross-entity queries, and regulatory audit requirements are paramount. PostgreSQL's mature query planner handles the JOIN-heavy workload efficiently, and the explicit schema makes it straightforward for new engineers to understand the system.

The trade-off is rigidity: adding a new concept (e.g., a new type of evaluation metric, a new provider-specific configuration field) requires a schema migration. In a domain that is evolving rapidly, this can slow iteration.

**Best for:** Teams prioritising data integrity, regulatory compliance, and long-term maintainability over rapid schema evolution.

**Trade-offs:**
- (+) Strong referential integrity — the database prevents orphaned records and invalid states
- (+) Complex cross-entity queries are natural (e.g., "show me all prompt versions that scored below threshold X on dataset Y")
- (+) Standard tooling: ORMs, migration frameworks, and reporting tools work well
- (-) Schema migrations required for every new concept or field
- (-) Many tables and JOINs can make simple operations feel heavy
- (-) Provider-specific prompt configurations (tool definitions, response formats) are awkward to normalise

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| OpenAI Chat Completions Message Schema | `prompt_messages` table models system/user/assistant roles as rows |
| Semantic Versioning 2.0.0 | `prompt_versions.version_number` uses auto-incrementing integers; labels provide semantic routing |
| OpenTelemetry GenAI Semantic Conventions | `trace_spans` table columns map to `gen_ai.request.model`, `gen_ai.usage.input_tokens`, etc. |
| ISO/IEC 42001:2023 (AIMS) | Immutable version history and `deployment_labels` provide auditable change control |
| OWASP LLM Top 10 | `evaluation_results` can store red-team scores mapped to OWASP categories |
| OAuth 2.0 / JWT (RFC 6749/7519) | `api_keys` table with scoped permissions per project and environment |
| JSON Schema Draft 2020-12 | `prompt_variables` table validates variable definitions against declared types |
| Jinja2 / Mustache | `prompt_versions.template_format` declares which templating engine to use |

---

## Multi-Tenancy & Access Control

```sql
-- ============================================================
-- ORGANISATIONS AND PROJECTS
-- ============================================================

CREATE TABLE organisations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            TEXT NOT NULL,
    slug            TEXT NOT NULL UNIQUE,
    billing_plan    TEXT NOT NULL DEFAULT 'free',      -- free, team, enterprise
    sso_provider    TEXT,                               -- okta, azure_ad, google
    sso_config      JSONB,                              -- provider-specific SSO settings
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email           TEXT NOT NULL UNIQUE,
    name            TEXT NOT NULL,
    avatar_url      TEXT,
    auth_provider   TEXT NOT NULL DEFAULT 'email',     -- email, google, github, sso
    auth_provider_id TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE organisation_memberships (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    role            TEXT NOT NULL DEFAULT 'member',     -- owner, admin, member
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organisation_id, user_id)
);

CREATE TABLE projects (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id) ON DELETE CASCADE,
    name            TEXT NOT NULL,
    slug            TEXT NOT NULL,
    description     TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organisation_id, slug)
);

CREATE TABLE project_memberships (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    role            TEXT NOT NULL DEFAULT 'viewer',     -- admin, editor, viewer
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (project_id, user_id)
);

CREATE TABLE api_keys (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    name            TEXT NOT NULL,
    key_hash        TEXT NOT NULL UNIQUE,               -- bcrypt hash of the key
    key_prefix      TEXT NOT NULL,                      -- first 8 chars for identification
    scopes          TEXT[] NOT NULL DEFAULT '{read}',   -- read, write, admin
    environment     TEXT,                               -- null = all environments
    expires_at      TIMESTAMPTZ,
    last_used_at    TIMESTAMPTZ,
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_api_keys_project ON api_keys(project_id);
CREATE INDEX idx_api_keys_prefix ON api_keys(key_prefix);
```

## Prompt Management

```sql
-- ============================================================
-- PROMPTS AND VERSIONS
-- ============================================================

CREATE TABLE prompts (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    name            TEXT NOT NULL,                      -- unique within project
    slug            TEXT NOT NULL,                      -- URL-safe identifier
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
    version_number  INTEGER NOT NULL,                   -- auto-incrementing per prompt
    template_format TEXT NOT NULL DEFAULT 'jinja2',     -- jinja2, mustache, f-string
    commit_message  TEXT,                               -- human description of change
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (prompt_id, version_number)
);

-- For chat-type prompts: one row per message in the template
CREATE TABLE prompt_messages (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    version_id      UUID NOT NULL REFERENCES prompt_versions(id) ON DELETE CASCADE,
    position        INTEGER NOT NULL,                   -- ordering within the prompt
    role            TEXT NOT NULL,                      -- system, user, assistant (per OpenAI schema)
    content         TEXT NOT NULL,                      -- template text with {{variables}}
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (version_id, position)
);

-- For text-type prompts: single content block
CREATE TABLE prompt_text_content (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    version_id      UUID NOT NULL REFERENCES prompt_versions(id) ON DELETE CASCADE,
    content         TEXT NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (version_id)
);

CREATE TABLE prompt_variables (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    version_id      UUID NOT NULL REFERENCES prompt_versions(id) ON DELETE CASCADE,
    name            TEXT NOT NULL,                      -- variable name (e.g., "user_query")
    var_type        TEXT NOT NULL DEFAULT 'string',     -- string, number, boolean, json
    description     TEXT,
    default_value   TEXT,
    required        BOOLEAN NOT NULL DEFAULT true,
    UNIQUE (version_id, name)
);

CREATE TABLE prompt_model_config (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    version_id      UUID NOT NULL REFERENCES prompt_versions(id) ON DELETE CASCADE,
    provider        TEXT NOT NULL,                      -- openai, anthropic, google, etc.
    model           TEXT NOT NULL,                      -- gpt-4o, claude-sonnet-4, etc.
    temperature     DOUBLE PRECISION,
    max_tokens      INTEGER,
    top_p           DOUBLE PRECISION,
    frequency_penalty DOUBLE PRECISION,
    presence_penalty  DOUBLE PRECISION,
    stop_sequences  TEXT[],
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (version_id, provider)
);

CREATE INDEX idx_prompts_project ON prompts(project_id);
CREATE INDEX idx_prompt_versions_prompt ON prompt_versions(prompt_id);
CREATE INDEX idx_prompt_messages_version ON prompt_messages(version_id);
```

## Deployment & Labels

```sql
-- ============================================================
-- DEPLOYMENT LABELS AND ENVIRONMENT ROUTING
-- ============================================================

CREATE TABLE deployment_labels (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    prompt_id       UUID NOT NULL REFERENCES prompts(id) ON DELETE CASCADE,
    label           TEXT NOT NULL,                      -- production, staging, dev, experiment-a
    version_id      UUID NOT NULL REFERENCES prompt_versions(id),
    is_protected    BOOLEAN NOT NULL DEFAULT false,     -- only admins can reassign
    updated_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (prompt_id, label)
);

CREATE TABLE deployment_history (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    label_id        UUID NOT NULL REFERENCES deployment_labels(id) ON DELETE CASCADE,
    from_version_id UUID REFERENCES prompt_versions(id),
    to_version_id   UUID NOT NULL REFERENCES prompt_versions(id),
    changed_by      UUID REFERENCES users(id),
    change_reason   TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_deployment_labels_prompt ON deployment_labels(prompt_id);
CREATE INDEX idx_deployment_history_label ON deployment_history(label_id);
```

## A/B Testing & Experiments

```sql
-- ============================================================
-- A/B TESTING AND EXPERIMENTS
-- ============================================================

CREATE TABLE experiments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    name            TEXT NOT NULL,
    description     TEXT,
    status          TEXT NOT NULL DEFAULT 'draft',      -- draft, running, paused, completed
    started_at      TIMESTAMPTZ,
    ended_at        TIMESTAMPTZ,
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE experiment_variants (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    experiment_id   UUID NOT NULL REFERENCES experiments(id) ON DELETE CASCADE,
    name            TEXT NOT NULL,                      -- control, variant-a, variant-b
    prompt_id       UUID NOT NULL REFERENCES prompts(id),
    version_id      UUID NOT NULL REFERENCES prompt_versions(id),
    traffic_pct     INTEGER NOT NULL CHECK (traffic_pct >= 0 AND traffic_pct <= 100),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (experiment_id, name)
);

-- Constraint: traffic percentages within an experiment must sum to 100
-- (enforced at application level or via trigger)

CREATE TABLE experiment_assignments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    experiment_id   UUID NOT NULL REFERENCES experiments(id) ON DELETE CASCADE,
    variant_id      UUID NOT NULL REFERENCES experiment_variants(id),
    external_user_id TEXT NOT NULL,                     -- caller's user identifier
    assigned_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (experiment_id, external_user_id)
);

CREATE INDEX idx_experiments_project ON experiments(project_id);
CREATE INDEX idx_experiment_assignments_experiment ON experiment_assignments(experiment_id);
CREATE INDEX idx_experiment_assignments_user ON experiment_assignments(external_user_id);
```

## Evaluation & Datasets

```sql
-- ============================================================
-- EVALUATION DATASETS AND RESULTS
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
    input           JSONB NOT NULL,                     -- variable values for the prompt
    expected_output TEXT,                               -- ground truth (optional)
    metadata        JSONB DEFAULT '{}',                 -- tags, source, difficulty, etc.
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE evaluators (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    name            TEXT NOT NULL,
    evaluator_type  TEXT NOT NULL,                      -- llm_judge, code, human, regex
    config          JSONB NOT NULL,                     -- evaluator-specific configuration
    -- For llm_judge: {"model": "gpt-4o", "rubric": "...", "scale": [1,5]}
    -- For code: {"language": "python", "function_name": "evaluate"}
    -- For regex: {"pattern": "...", "flags": "i"}
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (project_id, name)
);

CREATE TABLE evaluation_runs (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    dataset_id      UUID NOT NULL REFERENCES datasets(id),
    version_id      UUID NOT NULL REFERENCES prompt_versions(id),
    status          TEXT NOT NULL DEFAULT 'pending',    -- pending, running, completed, failed
    started_at      TIMESTAMPTZ,
    completed_at    TIMESTAMPTZ,
    summary_scores  JSONB,                             -- aggregated results after completion
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE evaluation_results (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    run_id          UUID NOT NULL REFERENCES evaluation_runs(id) ON DELETE CASCADE,
    case_id         UUID NOT NULL REFERENCES dataset_cases(id),
    evaluator_id    UUID NOT NULL REFERENCES evaluators(id),
    score           DOUBLE PRECISION,                  -- numeric score
    passed          BOOLEAN,                           -- pass/fail threshold result
    reasoning       TEXT,                              -- LLM judge explanation
    output          TEXT,                              -- actual model output
    latency_ms      INTEGER,
    token_count_in  INTEGER,
    token_count_out INTEGER,
    cost_usd        DOUBLE PRECISION,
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
-- TRACES AND SPANS (aligned with OpenTelemetry GenAI)
-- ============================================================

CREATE TABLE traces (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    trace_id        TEXT NOT NULL,                      -- OTel trace ID (hex string)
    name            TEXT,
    external_user_id TEXT,                              -- caller's user identifier
    session_id      TEXT,
    metadata        JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (project_id, trace_id)
);

CREATE TABLE trace_spans (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    trace_id        UUID NOT NULL REFERENCES traces(id) ON DELETE CASCADE,
    span_id         TEXT NOT NULL,                      -- OTel span ID
    parent_span_id  TEXT,                               -- null for root spans
    name            TEXT NOT NULL,
    span_type       TEXT NOT NULL,                      -- generation, retrieval, tool, chain
    -- GenAI semantic convention fields
    gen_ai_system   TEXT,                               -- openai, anthropic, google
    gen_ai_model    TEXT,                               -- gen_ai.request.model
    input_tokens    INTEGER,                            -- gen_ai.usage.input_tokens
    output_tokens   INTEGER,                            -- gen_ai.usage.output_tokens
    finish_reason   TEXT,                               -- gen_ai.response.finish_reasons
    -- Prompt linkage
    prompt_id       UUID REFERENCES prompts(id),
    version_id      UUID REFERENCES prompt_versions(id),
    -- Timing
    started_at      TIMESTAMPTZ NOT NULL,
    ended_at        TIMESTAMPTZ,
    latency_ms      INTEGER,
    -- Cost
    cost_usd        DOUBLE PRECISION,
    -- Content (optional, can be disabled for privacy)
    input_content   TEXT,
    output_content  TEXT,
    metadata        JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE trace_scores (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    trace_id        UUID NOT NULL REFERENCES traces(id) ON DELETE CASCADE,
    span_id         UUID REFERENCES trace_spans(id),
    name            TEXT NOT NULL,                      -- score name (e.g., "relevance")
    score_type      TEXT NOT NULL,                      -- numeric, categorical, boolean
    value           DOUBLE PRECISION,
    string_value    TEXT,                               -- for categorical scores
    source          TEXT NOT NULL,                      -- api, human, llm_judge
    comment         TEXT,
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_traces_project ON traces(project_id);
CREATE INDEX idx_traces_created ON traces(project_id, created_at DESC);
CREATE INDEX idx_trace_spans_trace ON trace_spans(trace_id);
CREATE INDEX idx_trace_spans_prompt ON trace_spans(prompt_id);
CREATE INDEX idx_trace_scores_trace ON trace_scores(trace_id);
```

## Cost Tracking

```sql
-- ============================================================
-- MODEL PRICING AND COST AGGREGATION
-- ============================================================

CREATE TABLE model_pricing (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    provider        TEXT NOT NULL,                      -- openai, anthropic, google
    model           TEXT NOT NULL,                      -- gpt-4o, claude-sonnet-4
    input_cost_per_1k  DOUBLE PRECISION NOT NULL,      -- USD per 1K input tokens
    output_cost_per_1k DOUBLE PRECISION NOT NULL,      -- USD per 1K output tokens
    effective_from  DATE NOT NULL,
    effective_to    DATE,                               -- null = current pricing
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (provider, model, effective_from)
);

CREATE TABLE cost_daily_aggregates (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    prompt_id       UUID REFERENCES prompts(id),
    version_id      UUID REFERENCES prompt_versions(id),
    provider        TEXT NOT NULL,
    model           TEXT NOT NULL,
    date            DATE NOT NULL,
    request_count   INTEGER NOT NULL DEFAULT 0,
    total_input_tokens  BIGINT NOT NULL DEFAULT 0,
    total_output_tokens BIGINT NOT NULL DEFAULT 0,
    total_cost_usd  DOUBLE PRECISION NOT NULL DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (project_id, prompt_id, version_id, provider, model, date)
);

CREATE INDEX idx_cost_daily_project_date ON cost_daily_aggregates(project_id, date DESC);
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Multi-Tenancy & Auth | 6 | organisations, users, org_memberships, projects, project_memberships, api_keys |
| Prompt Management | 5 | prompts, prompt_versions, prompt_messages, prompt_text_content, prompt_variables |
| Model Configuration | 1 | prompt_model_config |
| Deployment | 2 | deployment_labels, deployment_history |
| A/B Testing | 3 | experiments, experiment_variants, experiment_assignments |
| Evaluation | 4 | datasets, dataset_cases, evaluators, evaluation_runs |
| Eval Results | 1 | evaluation_results |
| Tracing | 3 | traces, trace_spans, trace_scores |
| Cost Tracking | 2 | model_pricing, cost_daily_aggregates |
| **Total** | **27** | |

---

## Key Design Decisions

1. **Prompt messages stored as separate rows** rather than a single JSONB array. This enables querying individual messages (e.g., "find all prompts where the system message mentions 'JSON output'") and makes diffs between versions more granular.

2. **Deployment labels as a separate table** with a unique constraint on (prompt_id, label). This mirrors Langfuse's model where labels are mutable pointers — reassigning a label is an UPDATE, not an INSERT, and the deployment_history table captures every reassignment for audit purposes.

3. **Evaluation results are fully normalised** — each evaluator score for each dataset case is a separate row. This allows flexible aggregation (average score per evaluator, per case, per version) at the cost of more rows.

4. **Trace spans use OpenTelemetry GenAI field names** directly as column names (input_tokens, output_tokens, gen_ai_model) rather than storing them in a generic key-value table. This makes queries natural (`WHERE input_tokens > 1000`) but requires schema changes when new OTel attributes are standardised.

5. **Cost tracking uses a daily aggregate table** to avoid expensive real-time aggregation queries over the trace_spans table. The aggregate is updated incrementally as new spans arrive.

6. **Model pricing is temporal** — the effective_from/effective_to pattern allows tracking historical pricing so that cost calculations remain accurate even after providers change their rates.

7. **API keys store a hash, not the key itself** — following security best practice. The key_prefix column allows users to identify which key is which in the UI without exposing the full key.

8. **prompt_model_config is per-version per-provider** — allowing a single prompt version to have recommended configurations for multiple providers, supporting the cross-provider testing use case.
