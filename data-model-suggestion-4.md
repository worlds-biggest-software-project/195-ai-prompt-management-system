# Data Model Suggestion 4: Graph-Relational (Prompt Dependency & Lineage Graph)

> Project: AI Prompt Management System · Created: 2026-05-20

## Philosophy

This model extends a relational core with a property graph layer that captures the rich web of relationships between prompts, versions, applications, evaluations, and users. The key differentiator is the prompt dependency graph — a first-class data structure that answers questions no other tool in the market currently addresses: "Which applications depend on this prompt?", "If I change this prompt, what downstream prompts or workflows are affected?", "Show me the full lineage of this prompt version from creation through evaluation to production deployment."

The insight from the features survey is clear: prompt dependency graphs are an underserved capability. No existing tool tracks which application components use which prompt versions, making breaking-change detection difficult. This model makes dependencies a core data structure rather than an afterthought.

The graph layer uses PostgreSQL's `ltree` extension for hierarchical paths and a flexible `graph_edges` table for arbitrary typed relationships between entities. This avoids the operational complexity of a separate graph database (Neo4j) while providing the relationship traversal capabilities needed for dependency analysis, impact assessment, and lineage tracking. For teams that outgrow PostgreSQL's graph capabilities, the edge table can be mirrored to a dedicated graph database without changing the relational core.

**Best for:** Teams managing complex prompt ecosystems where prompts depend on other prompts, multiple applications consume the same prompts, and understanding change impact is critical for safe deployments.

**Trade-offs:**
- (+) Prompt dependency tracking answers "what breaks if I change this?" — a unique capability
- (+) Full lineage from creation to deployment is queryable via graph traversal
- (+) Impact analysis before deployment: traverse dependents to assess blast radius
- (+) Conflict-of-interest and cross-team visibility: "which teams use this prompt?"
- (-) Graph queries (recursive CTEs, ltree operations) are more complex than standard SQL
- (-) Edge table grows with the square of entities — needs pruning for large installations
- (-) Developers must maintain edges as a side-effect of other operations (registration step)
- (-) PostgreSQL graph performance degrades for very deep traversals (>10 levels)

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| OpenAI Chat Completions Message Schema | `prompt_versions.messages` JSONB stores the message array |
| Semantic Versioning 2.0.0 | `prompt_versions.version_number` auto-increments; dependency edges carry version constraints |
| OpenTelemetry GenAI Semantic Conventions | Trace spans link to prompts; lineage edges connect traces to versions |
| ISO/IEC 42001:2023 (AIMS) | Lineage graph provides auditable change impact evidence |
| OWASP LLM Top 10 | Security evaluation edges connect red-team results to prompt versions |
| JSON Schema Draft 2020-12 | Variable schemas and edge properties documented as JSON Schemas |
| ltree (PostgreSQL extension) | Hierarchical prompt paths for namespace organisation |

---

## Multi-Tenancy & Core Tables

```sql
-- ============================================================
-- EXTENSIONS
-- ============================================================

CREATE EXTENSION IF NOT EXISTS "ltree";

-- ============================================================
-- ORGANISATIONS, PROJECTS, USERS
-- ============================================================

CREATE TABLE organisations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            TEXT NOT NULL,
    slug            TEXT NOT NULL UNIQUE,
    settings        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email           TEXT NOT NULL UNIQUE,
    name            TEXT NOT NULL,
    avatar_url      TEXT,
    auth_provider   TEXT NOT NULL DEFAULT 'email',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE memberships (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id) ON DELETE CASCADE,
    project_id      UUID REFERENCES projects(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    role            TEXT NOT NULL DEFAULT 'member',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organisation_id, project_id, user_id)
);

CREATE TABLE projects (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id) ON DELETE CASCADE,
    name            TEXT NOT NULL,
    slug            TEXT NOT NULL,
    settings        JSONB NOT NULL DEFAULT '{}',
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
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

## Prompt Management with Hierarchical Paths

```sql
-- ============================================================
-- PROMPTS WITH ltree NAMESPACE PATHS
-- ============================================================

CREATE TABLE prompts (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    name            TEXT NOT NULL,
    slug            TEXT NOT NULL,
    prompt_type     TEXT NOT NULL DEFAULT 'chat',
    description     TEXT,
    tags            TEXT[] DEFAULT '{}',

    -- ltree path for hierarchical organisation
    path            ltree NOT NULL,
    -- Examples:
    --   "customer_support.ticket_classification"
    --   "customer_support.response_generation.refund"
    --   "internal.code_review.security_check"
    -- This enables queries like "find all prompts under customer_support.*"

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
    messages        JSONB NOT NULL,
    variables       JSONB NOT NULL DEFAULT '[]',
    model_config    JSONB NOT NULL DEFAULT '{}',
    tools           JSONB,
    commit_message  TEXT,
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (prompt_id, version_number)
);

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

-- ltree index for hierarchical queries
CREATE INDEX idx_prompts_path ON prompts USING GIST (path);
CREATE INDEX idx_prompts_project ON prompts(project_id);
CREATE INDEX idx_prompt_versions_prompt ON prompt_versions(prompt_id);
```

## Graph Layer: Nodes and Edges

```sql
-- ============================================================
-- ENTITY REGISTRY (graph nodes)
-- All major entities register here for graph connectivity
-- ============================================================

CREATE TABLE graph_nodes (
    id              UUID PRIMARY KEY,                   -- same as the entity's own PK
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    node_type       TEXT NOT NULL,                       -- prompt, version, application, dataset,
                                                        -- evaluator, experiment, user, trace
    display_name    TEXT NOT NULL,                       -- human-readable label for graph UI
    properties      JSONB NOT NULL DEFAULT '{}',         -- type-specific metadata
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- ============================================================
-- TYPED EDGES (graph relationships)
-- ============================================================

CREATE TABLE graph_edges (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    source_id       UUID NOT NULL REFERENCES graph_nodes(id) ON DELETE CASCADE,
    target_id       UUID NOT NULL REFERENCES graph_nodes(id) ON DELETE CASCADE,
    edge_type       TEXT NOT NULL,
    -- Edge types:
    --   DEPENDS_ON          application → prompt (this app uses this prompt)
    --   INCLUDES            prompt → prompt (this prompt includes/chains another)
    --   DERIVED_FROM        version → version (this version was forked from that one)
    --   EVALUATED_BY        version → evaluator (this version was scored by this evaluator)
    --   EVALUATED_ON        version → dataset (this version was tested against this dataset)
    --   DEPLOYED_AS         version → deployment_label (this version is live as "production")
    --   CREATED_BY          version → user (who authored this version)
    --   CONSUMED_BY         trace → version (this trace used this prompt version)
    --   COMPETES_WITH       version → version (these versions are in the same A/B experiment)
    --   REPLACED            version → version (this version replaced that one in production)

    properties      JSONB NOT NULL DEFAULT '{}',
    -- Edge-specific metadata:
    -- DEPENDS_ON:   {"min_version": 3, "pinned": false, "environment": "production"}
    -- EVALUATED_BY: {"run_id": "uuid", "score": 4.2, "passed": true}
    -- REPLACED:     {"label": "production", "replaced_at": "2026-03-15T14:00:00Z"}

    weight          DOUBLE PRECISION DEFAULT 1.0,       -- for ranking/scoring traversals
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Prevent duplicate edges of the same type between the same nodes
CREATE UNIQUE INDEX idx_graph_edges_unique ON graph_edges(source_id, target_id, edge_type);
-- Fast traversal from a node
CREATE INDEX idx_graph_edges_source ON graph_edges(source_id, edge_type);
CREATE INDEX idx_graph_edges_target ON graph_edges(target_id, edge_type);
-- Project-scoped edge queries
CREATE INDEX idx_graph_edges_project ON graph_edges(project_id, edge_type);
CREATE INDEX idx_graph_nodes_project ON graph_nodes(project_id, node_type);
```

## Application Registry (Dependency Tracking)

```sql
-- ============================================================
-- APPLICATIONS (consumers of prompts)
-- ============================================================

CREATE TABLE applications (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    name            TEXT NOT NULL,
    slug            TEXT NOT NULL,
    description     TEXT,
    repository_url  TEXT,                               -- GitHub/GitLab repo
    team            TEXT,                               -- owning team name
    contact_email   TEXT,
    metadata        JSONB DEFAULT '{}',
    -- {
    --   "language": "python",
    --   "framework": "langchain",
    --   "deployment": "kubernetes",
    --   "environment": "production"
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (project_id, slug)
);

-- Applications register as graph nodes and create DEPENDS_ON edges to prompts
-- This is done via API when an application first fetches a prompt
```

## Evaluation, Tracing, Experiments

```sql
-- ============================================================
-- EVALUATION (standard relational, with graph edges for lineage)
-- ============================================================

CREATE TABLE datasets (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    name            TEXT NOT NULL,
    description     TEXT,
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (project_id, name)
);

CREATE TABLE dataset_cases (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    dataset_id      UUID NOT NULL REFERENCES datasets(id) ON DELETE CASCADE,
    input           JSONB NOT NULL,
    expected_output TEXT,
    metadata        JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE evaluators (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    name            TEXT NOT NULL,
    evaluator_type  TEXT NOT NULL,
    config          JSONB NOT NULL,
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (project_id, name)
);

CREATE TABLE evaluation_runs (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    dataset_id      UUID NOT NULL REFERENCES datasets(id),
    version_id      UUID NOT NULL REFERENCES prompt_versions(id),
    evaluator_ids   UUID[] NOT NULL,
    status          TEXT NOT NULL DEFAULT 'pending',
    summary         JSONB,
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
    output          TEXT,
    score           DOUBLE PRECISION,
    passed          BOOLEAN,
    reasoning       TEXT,
    metrics         JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- ============================================================
-- EXPERIMENTS
-- ============================================================

CREATE TABLE experiments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    name            TEXT NOT NULL,
    prompt_id       UUID NOT NULL REFERENCES prompts(id),
    variants        JSONB NOT NULL,
    targeting       JSONB NOT NULL DEFAULT '{}',
    status          TEXT NOT NULL DEFAULT 'draft',
    results         JSONB,
    started_at      TIMESTAMPTZ,
    ended_at        TIMESTAMPTZ,
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE experiment_assignments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    experiment_id   UUID NOT NULL REFERENCES experiments(id) ON DELETE CASCADE,
    external_user_id TEXT NOT NULL,
    variant_name    TEXT NOT NULL,
    assigned_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (experiment_id, external_user_id)
);

-- ============================================================
-- TRACES
-- ============================================================

CREATE TABLE traces (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    trace_id        TEXT NOT NULL,
    name            TEXT,
    external_user_id TEXT,
    session_id      TEXT,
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
    span_type       TEXT NOT NULL,
    prompt_id       UUID REFERENCES prompts(id),
    version_id      UUID REFERENCES prompt_versions(id),
    provider        TEXT,
    model           TEXT,
    input_tokens    INTEGER,
    output_tokens   INTEGER,
    latency_ms      INTEGER,
    cost_usd        DOUBLE PRECISION,
    attributes      JSONB NOT NULL DEFAULT '{}',
    started_at      TIMESTAMPTZ NOT NULL,
    ended_at        TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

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

CREATE INDEX idx_traces_project ON traces(project_id, created_at DESC);
CREATE INDEX idx_trace_spans_trace ON trace_spans(trace_id);
CREATE INDEX idx_trace_spans_prompt ON trace_spans(prompt_id) WHERE prompt_id IS NOT NULL;
CREATE INDEX idx_evaluation_runs_version ON evaluation_runs(version_id);
CREATE INDEX idx_evaluation_results_run ON evaluation_results(run_id);
```

## Example Graph Queries

### Impact analysis: "What applications are affected if I change this prompt?"

```sql
-- Find all applications that depend on a given prompt (directly or transitively)
WITH RECURSIVE dependents AS (
    -- Direct dependents
    SELECT e.source_id, e.target_id, e.edge_type, n.node_type, n.display_name, 1 AS depth
    FROM graph_edges e
    JOIN graph_nodes n ON n.id = e.source_id
    WHERE e.target_id = '{{prompt_node_id}}'
      AND e.edge_type = 'DEPENDS_ON'

    UNION ALL

    -- Transitive dependents (prompts that include this prompt, and their dependents)
    SELECT e.source_id, e.target_id, e.edge_type, n.node_type, n.display_name, d.depth + 1
    FROM graph_edges e
    JOIN graph_nodes n ON n.id = e.source_id
    JOIN dependents d ON d.source_id = e.target_id
    WHERE e.edge_type IN ('DEPENDS_ON', 'INCLUDES')
      AND d.depth < 10  -- prevent infinite loops
)
SELECT DISTINCT node_type, display_name, depth
FROM dependents
ORDER BY depth, node_type;
```

### Lineage: "Show me the full history of this prompt version"

```sql
-- Trace the lineage of a version: who created it, what it was derived from,
-- how it was evaluated, when it was deployed
SELECT e.edge_type,
       src.node_type AS from_type, src.display_name AS from_name,
       tgt.node_type AS to_type, tgt.display_name AS to_name,
       e.properties,
       e.created_at
FROM graph_edges e
JOIN graph_nodes src ON src.id = e.source_id
JOIN graph_nodes tgt ON tgt.id = e.target_id
WHERE e.source_id = '{{version_node_id}}'
   OR e.target_id = '{{version_node_id}}'
ORDER BY e.created_at;
```

### Namespace query: "Find all prompts under customer_support"

```sql
SELECT name, slug, path
FROM prompts
WHERE project_id = '{{project_id}}'
  AND path <@ 'customer_support'
ORDER BY path;
```

### Breaking change detection: "Which versions would be affected by changing the variable schema?"

```sql
-- Find all versions that depend on a specific prompt and might break
-- if the prompt's variable interface changes
SELECT p.name, pv.version_number, pv.variables,
       e.properties->>'min_version' AS min_version,
       e.properties->>'pinned' AS pinned
FROM graph_edges e
JOIN graph_nodes n ON n.id = e.source_id
JOIN prompts p ON p.id = n.id
JOIN deployment_labels dl ON dl.prompt_id = p.id AND dl.label = 'production'
JOIN prompt_versions pv ON pv.id = dl.version_id
WHERE e.target_id = '{{prompt_node_id}}'
  AND e.edge_type = 'INCLUDES'
  AND (e.properties->>'pinned')::boolean = false;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Multi-Tenancy & Auth | 5 | organisations, users, memberships, projects, api_keys |
| Prompt Management | 3 | prompts (with ltree), prompt_versions, deployment_labels |
| Graph Layer | 2 | graph_nodes, graph_edges |
| Applications | 1 | applications (dependency tracking) |
| Evaluation | 4 | datasets, dataset_cases, evaluators, evaluation_runs |
| Eval Results | 1 | evaluation_results |
| Experiments | 2 | experiments, experiment_assignments |
| Tracing | 2 | traces, trace_spans |
| Cost | 1 | model_pricing |
| **Total** | **21** | Plus ltree extension |

---

## Key Design Decisions

1. **Graph layer as an overlay, not a replacement** — the relational tables (prompts, versions, evaluations) remain the operational data store. The graph_nodes and graph_edges tables provide a queryable relationship layer on top. This means the system works as a standard relational app even if the graph features are not used.

2. **ltree for prompt namespacing** — instead of a separate `folders` or `categories` table with recursive self-references, ltree provides built-in hierarchical queries (`<@`, `@>`, `~`) with GiST index support. This enables "find all prompts under customer_support" as a single indexed query.

3. **Application registry as a first-class entity** — the `applications` table tracks which external services consume prompts. When an application first calls the prompt retrieval API, it can optionally register itself and create a DEPENDS_ON edge. This is the foundation of the dependency graph.

4. **Typed edges with properties** — edges carry both a type (DEPENDS_ON, INCLUDES, EVALUATED_BY, etc.) and a JSONB properties bag. This allows edges to carry context: a DEPENDS_ON edge can specify a minimum version constraint; an EVALUATED_BY edge can carry the score.

5. **Recursive CTE for transitive traversal** — PostgreSQL's recursive CTEs handle multi-hop graph queries (e.g., "find all transitive dependents") without a separate graph database. The depth limit prevents runaway queries.

6. **REPLACED edges for deployment lineage** — when a new version replaces an old one in production, a REPLACED edge is created. This builds a deployment timeline that is queryable as a graph: "show me the sequence of production versions for this prompt over the last 6 months."

7. **Graph nodes are denormalised** — the graph_nodes table duplicates display_name and some properties from the source tables. This is intentional: graph traversal queries should not need to JOIN back to the source tables for display information. The properties JSONB carries enough context for graph visualisation.

8. **Edge uniqueness constraint** — the composite unique index on (source_id, target_id, edge_type) prevents duplicate relationships. A prompt can DEPEND_ON another prompt only once, though different edge types between the same pair are allowed (e.g., DEPENDS_ON and INCLUDES can coexist).
