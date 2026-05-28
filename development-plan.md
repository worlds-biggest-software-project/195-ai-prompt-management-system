# AI Prompt Management System — Phased Development Plan

> Project: 195-ai-prompt-management-system · Created: 2026-05-25
> Purpose: Provide sufficient detail for Claude Code (Opus) to implement each phase end-to-end.

---

## Technology Decisions

| Concern | Choice | Rationale |
|---------|--------|-----------|
| Primary Language | TypeScript (Node.js) | Prompt management is API- and frontend-heavy; TypeScript provides type safety across the full stack; the largest competitor SDKs (Langfuse, Braintrust, LangSmith) all ship JS/TS SDKs as primary clients; OpenAPI codegen and JSON Schema validation have excellent TypeScript tooling |
| API Framework | Fastify + @fastify/swagger | High-performance HTTP framework with built-in OpenAPI 3.1 spec generation from route schemas; JSON Schema request/response validation is native; plugin system supports clean modular architecture |
| Database | PostgreSQL 16 | Required for JSONB operators, GIN indexes, and the ltree extension used in the chosen data model; mature transaction support and referential integrity for audit-critical prompt versioning; Langfuse and Agenta both use PostgreSQL |
| ORM / Query Builder | Drizzle ORM | Type-safe SQL with zero runtime overhead; supports JSONB columns, custom types, and raw SQL escape hatches; migration generation from schema definitions; lighter than Prisma for JSONB-heavy schemas |
| Cache | Redis 7 | SDK-side prompt caching requires a fast TTL-based store; also serves as the task queue backend for async evaluation runs; pub/sub for real-time experiment assignment notifications |
| Task Queue | BullMQ (Redis-backed) | Handles async evaluation runs, cost aggregation, trace ingestion, and webhook delivery; priority queues for time-sensitive experiment assignments vs. batch evaluation jobs |
| Frontend | Next.js 15 (App Router) + shadcn/ui | React-based dashboard for prompt editing, evaluation results, experiment management, and cost analytics; server components reduce client bundle; shadcn/ui provides accessible, unstyled component primitives |
| Authentication | NextAuth.js v5 + API key middleware | NextAuth handles SSO (Google, GitHub, Okta/SAML) for the web UI; custom middleware validates hashed API keys for SDK/API access; scoped keys per project and environment per RFC 6749 |
| Testing | Vitest + Playwright | Vitest for unit and integration tests (compatible with Jest API, faster execution); Playwright for E2E browser tests of the dashboard; both have first-class TypeScript support |
| Code Quality | Biome (lint + format) + TypeScript strict mode | Single tool for linting and formatting (replaces ESLint + Prettier); TypeScript strict mode catches null/undefined bugs at compile time |
| Containerisation | Docker + docker-compose | Self-hosted deployment via multi-stage Dockerfile; docker-compose for local development with PostgreSQL + Redis; Kubernetes Helm chart in later phase |
| SDK Languages | TypeScript (primary), Python (secondary) | Match the two most common LLM application languages; TypeScript SDK auto-generated from OpenAPI spec; Python SDK hand-written with Pydantic models for type safety |
| Observability | OpenTelemetry SDK + OTLP export | Platform emits OTel-compatible traces with GenAI semantic conventions; also ingests OTel traces from customer applications; aligns with the standard adopted by Langfuse and Agenta |
| Template Engine | Mustache (default) + Jinja2 (opt-in) | Mustache is logic-less and available in every language (critical for SDK-side rendering); Jinja2 supported for teams needing conditionals/loops; template_format field on each version |
| Monorepo Tool | Turborepo | Manages packages (api, web, sdk-ts, sdk-py, shared); caches builds; parallelises test runs across packages |

### Project Structure

```
ai-prompt-management/
├── turbo.json
├── package.json                          # workspace root
├── docker-compose.yml                    # PostgreSQL + Redis for local dev
├── Dockerfile                            # multi-stage: api + web
├── .env.example
├── packages/
│   ├── shared/                           # shared types, constants, validation schemas
│   │   ├── src/
│   │   │   ├── types/
│   │   │   │   ├── prompt.ts
│   │   │   │   ├── evaluation.ts
│   │   │   │   ├── experiment.ts
│   │   │   │   ├── trace.ts
│   │   │   │   └── index.ts
│   │   │   ├── schemas/                  # JSON Schema / Zod validation
│   │   │   │   ├── prompt-messages.ts
│   │   │   │   ├── model-config.ts
│   │   │   │   └── variables.ts
│   │   │   └── constants/
│   │   │       ├── providers.ts
│   │   │       └── roles.ts
│   │   ├── package.json
│   │   └── tsconfig.json
│   ├── db/                               # database schema, migrations, seed data
│   │   ├── src/
│   │   │   ├── schema/
│   │   │   │   ├── organisations.ts
│   │   │   │   ├── projects.ts
│   │   │   │   ├── prompts.ts
│   │   │   │   ├── deployments.ts
│   │   │   │   ├── evaluations.ts
│   │   │   │   ├── experiments.ts
│   │   │   │   ├── traces.ts
│   │   │   │   ├── cost.ts
│   │   │   │   ├── graph.ts
│   │   │   │   └── index.ts
│   │   │   ├── migrations/
│   │   │   └── seed.ts
│   │   ├── drizzle.config.ts
│   │   ├── package.json
│   │   └── tsconfig.json
│   ├── api/                              # Fastify API server
│   │   ├── src/
│   │   │   ├── server.ts
│   │   │   ├── plugins/
│   │   │   │   ├── auth.ts
│   │   │   │   ├── db.ts
│   │   │   │   ├── redis.ts
│   │   │   │   └── openapi.ts
│   │   │   ├── routes/
│   │   │   │   ├── prompts/
│   │   │   │   ├── versions/
│   │   │   │   ├── labels/
│   │   │   │   ├── datasets/
│   │   │   │   ├── evaluations/
│   │   │   │   ├── experiments/
│   │   │   │   ├── traces/
│   │   │   │   ├── cost/
│   │   │   │   └── health.ts
│   │   │   ├── services/
│   │   │   │   ├── prompt.service.ts
│   │   │   │   ├── evaluation.service.ts
│   │   │   │   ├── experiment.service.ts
│   │   │   │   ├── trace.service.ts
│   │   │   │   ├── cost.service.ts
│   │   │   │   └── provider.service.ts
│   │   │   ├── workers/
│   │   │   │   ├── evaluation.worker.ts
│   │   │   │   ├── cost-aggregation.worker.ts
│   │   │   │   └── trace-ingestion.worker.ts
│   │   │   └── middleware/
│   │   │       ├── api-key.ts
│   │   │       ├── project-scope.ts
│   │   │       └── rate-limit.ts
│   │   ├── package.json
│   │   └── tsconfig.json
│   ├── web/                              # Next.js dashboard
│   │   ├── src/
│   │   │   ├── app/
│   │   │   │   ├── layout.tsx
│   │   │   │   ├── (auth)/
│   │   │   │   ├── (dashboard)/
│   │   │   │   │   ├── prompts/
│   │   │   │   │   ├── evaluations/
│   │   │   │   │   ├── experiments/
│   │   │   │   │   ├── traces/
│   │   │   │   │   ├── cost/
│   │   │   │   │   └── settings/
│   │   │   │   └── api/
│   │   │   ├── components/
│   │   │   │   ├── ui/                   # shadcn/ui components
│   │   │   │   ├── prompt-editor/
│   │   │   │   ├── evaluation-results/
│   │   │   │   ├── experiment-dashboard/
│   │   │   │   └── cost-charts/
│   │   │   └── lib/
│   │   │       ├── api-client.ts
│   │   │       └── auth.ts
│   │   ├── package.json
│   │   └── tsconfig.json
│   ├── sdk-ts/                           # TypeScript client SDK
│   │   ├── src/
│   │   │   ├── client.ts
│   │   │   ├── prompts.ts
│   │   │   ├── traces.ts
│   │   │   ├── cache.ts
│   │   │   └── index.ts
│   │   ├── package.json
│   │   └── tsconfig.json
│   └── sdk-py/                           # Python client SDK
│       ├── src/
│       │   └── promptmgr/
│       │       ├── __init__.py
│       │       ├── client.py
│       │       ├── prompts.py
│       │       ├── traces.py
│       │       └── cache.py
│       ├── pyproject.toml
│       └── tests/
├── tests/
│   ├── e2e/                              # Playwright E2E tests
│   ├── integration/                      # API integration tests
│   └── fixtures/                         # shared test data
└── docs/
    ├── openapi.yaml                      # generated OpenAPI spec
    └── architecture.md
```

---

## Phase 1: Foundation — Project Scaffolding, Database Schema, and Core Types

### Purpose

Establish the monorepo structure, install all dependencies, define the database schema in Drizzle ORM, create the shared type system, and verify that the local development environment (Docker, PostgreSQL, Redis) works end-to-end. After this phase, a developer can start the API server and connect to a running database with the full schema applied.

### Tasks

#### 1.1 — Monorepo Initialisation and Tooling

**What**: Create the Turborepo workspace with all packages, configure Biome, TypeScript strict mode, and Docker Compose.

**Design**:

Root `package.json` workspace definition:
```json
{
  "name": "ai-prompt-management",
  "private": true,
  "workspaces": ["packages/*"],
  "scripts": {
    "dev": "turbo run dev",
    "build": "turbo run build",
    "test": "turbo run test",
    "lint": "biome check .",
    "format": "biome format --write .",
    "db:migrate": "turbo run db:migrate --filter=@promptmgr/db",
    "db:seed": "turbo run db:seed --filter=@promptmgr/db"
  }
}
```

`docker-compose.yml`:
```yaml
services:
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: promptmgr
      POSTGRES_USER: promptmgr
      POSTGRES_PASSWORD: promptmgr_dev
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data
      - ./packages/db/init.sql:/docker-entrypoint-initdb.d/init.sql

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redisdata:/data

volumes:
  pgdata:
  redisdata:
```

`packages/db/init.sql` (enables required extensions):
```sql
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
CREATE EXTENSION IF NOT EXISTS "ltree";
CREATE EXTENSION IF NOT EXISTS "pgcrypto";
```

Environment configuration (`packages/api/src/config.ts`):
```typescript
import { z } from 'zod';

const envSchema = z.object({
  DATABASE_URL: z.string().url(),
  REDIS_URL: z.string().url().default('redis://localhost:6379'),
  PORT: z.coerce.number().default(3001),
  NODE_ENV: z.enum(['development', 'production', 'test']).default('development'),
  JWT_SECRET: z.string().min(32),
  API_KEY_SALT: z.string().min(16),
  CORS_ORIGINS: z.string().default('http://localhost:3000'),
});

export type Env = z.infer<typeof envSchema>;
export const env = envSchema.parse(process.env);
```

**Testing**:
- `Unit: envSchema.parse with valid env → Env object with correct types`
- `Unit: envSchema.parse with missing DATABASE_URL → ZodError listing the field`
- `Unit: envSchema.parse with PORT="abc" → ZodError on coercion`
- `Integration: docker-compose up → PostgreSQL accepting connections on 5432, Redis on 6379`
- `Integration: PostgreSQL has ltree and uuid-ossp extensions enabled`

#### 1.2 — Database Schema Definition (Drizzle ORM)

**What**: Define the complete database schema using Drizzle ORM, adopting the Hybrid Relational + JSONB model (Data Model Suggestion 3) with the graph layer from Suggestion 4 and the audit log from Suggestion 3.

**Design**:

The schema adopts Suggestion 3 (Hybrid Relational + JSONB) as the primary model because it balances development velocity with query power: JSONB columns for messages, variables, model_config, and tools enable single-query prompt retrieval without JOINs and avoid schema migrations when new providers are added. The graph layer (graph_nodes, graph_edges) from Suggestion 4 is added for prompt dependency tracking — a key differentiator identified in the features survey. The audit_log table from Suggestion 3 provides ISO/IEC 42001 compliance without the complexity of full event sourcing.

`packages/db/src/schema/organisations.ts`:
```typescript
import { pgTable, uuid, text, jsonb, timestamp, uniqueIndex } from 'drizzle-orm/pg-core';

export const organisations = pgTable('organisations', {
  id: uuid('id').primaryKey().defaultRandom(),
  name: text('name').notNull(),
  slug: text('slug').notNull().unique(),
  settings: jsonb('settings').notNull().default({}),
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
  updatedAt: timestamp('updated_at', { withTimezone: true }).notNull().defaultNow(),
});

export const users = pgTable('users', {
  id: uuid('id').primaryKey().defaultRandom(),
  email: text('email').notNull().unique(),
  name: text('name').notNull(),
  avatarUrl: text('avatar_url'),
  authProvider: text('auth_provider').notNull().default('email'),
  authProviderId: text('auth_provider_id'),
  preferences: jsonb('preferences').notNull().default({}),
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
  updatedAt: timestamp('updated_at', { withTimezone: true }).notNull().defaultNow(),
});

export const memberships = pgTable('memberships', {
  id: uuid('id').primaryKey().defaultRandom(),
  organisationId: uuid('organisation_id').notNull().references(() => organisations.id, { onDelete: 'cascade' }),
  projectId: uuid('project_id').references(() => projects.id, { onDelete: 'cascade' }),
  userId: uuid('user_id').notNull().references(() => users.id, { onDelete: 'cascade' }),
  role: text('role').notNull().default('member'),
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
}, (t) => ({
  uniqMembership: uniqueIndex('uniq_membership').on(t.organisationId, t.projectId, t.userId),
}));

export const projects = pgTable('projects', {
  id: uuid('id').primaryKey().defaultRandom(),
  organisationId: uuid('organisation_id').notNull().references(() => organisations.id, { onDelete: 'cascade' }),
  name: text('name').notNull(),
  slug: text('slug').notNull(),
  settings: jsonb('settings').notNull().default({}),
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
  updatedAt: timestamp('updated_at', { withTimezone: true }).notNull().defaultNow(),
}, (t) => ({
  uniqSlug: uniqueIndex('uniq_project_slug').on(t.organisationId, t.slug),
}));

export const apiKeys = pgTable('api_keys', {
  id: uuid('id').primaryKey().defaultRandom(),
  projectId: uuid('project_id').notNull().references(() => projects.id, { onDelete: 'cascade' }),
  name: text('name').notNull(),
  keyHash: text('key_hash').notNull().unique(),
  keyPrefix: text('key_prefix').notNull(),
  scopes: text('scopes').array().notNull().default(['read']),
  environment: text('environment'),
  expiresAt: timestamp('expires_at', { withTimezone: true }),
  lastUsedAt: timestamp('last_used_at', { withTimezone: true }),
  createdBy: uuid('created_by').references(() => users.id),
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
});
```

`packages/db/src/schema/prompts.ts`:
```typescript
import { pgTable, uuid, text, integer, jsonb, timestamp, uniqueIndex, index, boolean } from 'drizzle-orm/pg-core';
import { projects } from './organisations';
import { users } from './organisations';

export const prompts = pgTable('prompts', {
  id: uuid('id').primaryKey().defaultRandom(),
  projectId: uuid('project_id').notNull().references(() => projects.id, { onDelete: 'cascade' }),
  name: text('name').notNull(),
  slug: text('slug').notNull(),
  promptType: text('prompt_type').notNull().default('chat'),
  description: text('description'),
  tags: text('tags').array().default([]),
  path: text('path'),  // ltree stored as text, cast in queries
  createdBy: uuid('created_by').references(() => users.id),
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
  updatedAt: timestamp('updated_at', { withTimezone: true }).notNull().defaultNow(),
}, (t) => ({
  uniqSlug: uniqueIndex('uniq_prompt_slug').on(t.projectId, t.slug),
  projectIdx: index('idx_prompts_project').on(t.projectId),
}));

export const promptVersions = pgTable('prompt_versions', {
  id: uuid('id').primaryKey().defaultRandom(),
  promptId: uuid('prompt_id').notNull().references(() => prompts.id, { onDelete: 'cascade' }),
  versionNumber: integer('version_number').notNull(),
  templateFormat: text('template_format').notNull().default('mustache'),
  messages: jsonb('messages').notNull(),
  variables: jsonb('variables').notNull().default([]),
  modelConfig: jsonb('model_config').notNull().default({}),
  tools: jsonb('tools'),
  commitMessage: text('commit_message'),
  createdBy: uuid('created_by').references(() => users.id),
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
}, (t) => ({
  uniqVersion: uniqueIndex('uniq_prompt_version').on(t.promptId, t.versionNumber),
  promptIdx: index('idx_prompt_versions_prompt').on(t.promptId),
}));

export const deploymentLabels = pgTable('deployment_labels', {
  id: uuid('id').primaryKey().defaultRandom(),
  promptId: uuid('prompt_id').notNull().references(() => prompts.id, { onDelete: 'cascade' }),
  label: text('label').notNull(),
  versionId: uuid('version_id').notNull().references(() => promptVersions.id),
  isProtected: boolean('is_protected').notNull().default(false),
  updatedBy: uuid('updated_by').references(() => users.id),
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
  updatedAt: timestamp('updated_at', { withTimezone: true }).notNull().defaultNow(),
}, (t) => ({
  uniqLabel: uniqueIndex('uniq_deployment_label').on(t.promptId, t.label),
}));
```

Full table list (20 tables total, matching Suggestion 3 + graph layer from Suggestion 4):

| Table | Source Model |
|-------|-------------|
| organisations | Suggestion 3 |
| users | Suggestion 3 |
| memberships | Suggestion 3 (unified) |
| projects | Suggestion 3 |
| api_keys | Suggestion 3 |
| prompts | Suggestion 3 + ltree path from Suggestion 4 |
| prompt_versions | Suggestion 3 (JSONB messages, variables, model_config, tools) |
| deployment_labels | Suggestion 3 |
| experiments | Suggestion 3 (JSONB variants, targeting, results) |
| experiment_assignments | Suggestion 3 |
| datasets | Suggestion 3 |
| dataset_cases | Suggestion 3 |
| evaluators | Suggestion 3 (JSONB config) |
| evaluation_runs | Suggestion 3 (JSONB summary) |
| evaluation_results | Suggestion 3 (JSONB metrics) |
| traces | Suggestion 3 |
| trace_spans | Suggestion 3 (dual relational + JSONB attributes) |
| trace_scores | Suggestion 3 |
| model_pricing | Suggestion 3 |
| audit_log | Suggestion 3 |
| graph_nodes | Suggestion 4 |
| graph_edges | Suggestion 4 |
| applications | Suggestion 4 |

**Testing**:
- `Unit: Drizzle schema compiles with no TypeScript errors`
- `Integration: drizzle-kit generate produces migration SQL without errors`
- `Integration: drizzle-kit push applies schema to empty PostgreSQL database`
- `Integration: INSERT into prompts with valid data → row created, UUID returned`
- `Integration: INSERT into prompts with duplicate (project_id, slug) → unique constraint violation`
- `Integration: INSERT into prompt_versions with JSONB messages → row created, messages queryable via ->> operator`
- `Integration: DELETE from projects cascades to prompts, versions, and labels`
- `Integration: ltree extension available, path column accepts dotted paths`

#### 1.3 — Shared Type Definitions

**What**: Define TypeScript types and Zod validation schemas for all domain objects, shared across API and web packages.

**Design**:

`packages/shared/src/types/prompt.ts`:
```typescript
export interface PromptMessage {
  role: 'system' | 'user' | 'assistant' | 'tool';
  content: string;
  name?: string;
  tool_call_id?: string;
}

export interface PromptVariable {
  name: string;
  type: 'string' | 'number' | 'boolean' | 'json';
  required: boolean;
  default?: string;
  description?: string;
}

export interface ModelConfig {
  [provider: string]: {
    model: string;
    temperature?: number;
    max_tokens?: number;
    top_p?: number;
    stop?: string[];
    [key: string]: unknown;  // provider-specific params
  };
}

export interface ToolDefinition {
  type: 'function';
  function: {
    name: string;
    description: string;
    parameters: Record<string, unknown>;  // JSON Schema
  };
}

export interface Prompt {
  id: string;
  projectId: string;
  name: string;
  slug: string;
  promptType: 'chat' | 'text';
  description: string | null;
  tags: string[];
  path: string | null;
  createdBy: string | null;
  createdAt: string;
  updatedAt: string;
}

export interface PromptVersion {
  id: string;
  promptId: string;
  versionNumber: number;
  templateFormat: 'mustache' | 'jinja2' | 'f-string';
  messages: PromptMessage[];
  variables: PromptVariable[];
  modelConfig: ModelConfig;
  tools: ToolDefinition[] | null;
  commitMessage: string | null;
  createdBy: string | null;
  createdAt: string;
}

export interface DeploymentLabel {
  id: string;
  promptId: string;
  label: string;
  versionId: string;
  isProtected: boolean;
  updatedBy: string | null;
  createdAt: string;
  updatedAt: string;
}
```

`packages/shared/src/schemas/prompt-messages.ts` (Zod validation):
```typescript
import { z } from 'zod';

export const promptMessageSchema = z.object({
  role: z.enum(['system', 'user', 'assistant', 'tool']),
  content: z.string().min(1),
  name: z.string().optional(),
  tool_call_id: z.string().optional(),
});

export const promptVariableSchema = z.object({
  name: z.string().regex(/^[a-zA-Z_][a-zA-Z0-9_]*$/),
  type: z.enum(['string', 'number', 'boolean', 'json']),
  required: z.boolean(),
  default: z.string().optional(),
  description: z.string().optional(),
});

export const modelConfigEntrySchema = z.object({
  model: z.string().min(1),
  temperature: z.number().min(0).max(2).optional(),
  max_tokens: z.number().int().positive().optional(),
  top_p: z.number().min(0).max(1).optional(),
  stop: z.array(z.string()).optional(),
}).passthrough();  // allow provider-specific fields

export const modelConfigSchema = z.record(z.string(), modelConfigEntrySchema);

export const createVersionSchema = z.object({
  templateFormat: z.enum(['mustache', 'jinja2', 'f-string']).default('mustache'),
  messages: z.array(promptMessageSchema).min(1),
  variables: z.array(promptVariableSchema).default([]),
  modelConfig: modelConfigSchema.default({}),
  tools: z.array(z.object({
    type: z.literal('function'),
    function: z.object({
      name: z.string(),
      description: z.string(),
      parameters: z.record(z.unknown()),
    }),
  })).nullable().default(null),
  commitMessage: z.string().max(500).optional(),
});
```

**Testing**:
- `Unit: promptMessageSchema.parse with valid system message → success`
- `Unit: promptMessageSchema.parse with role="invalid" → ZodError`
- `Unit: promptVariableSchema.parse with name="123bad" → ZodError (invalid regex)`
- `Unit: modelConfigSchema.parse with extra provider fields → success (passthrough)`
- `Unit: createVersionSchema.parse with empty messages array → ZodError (min 1)`
- `Unit: createVersionSchema.parse with defaults applied → templateFormat is "mustache", variables is []`

---

## Phase 2: Core API — Prompt CRUD, Versioning, and Deployment Labels

### Purpose

Build the Fastify API server with the core prompt management endpoints: create prompts, add versions, manage deployment labels, and retrieve prompts by name + label. This is the "hot path" that SDKs will call in production. After this phase, a developer can create prompts, version them, assign labels, roll back, and retrieve the current production version via REST API.

### Tasks

#### 2.1 — Fastify Server Bootstrap and Plugin Architecture

**What**: Set up the Fastify server with database connection, Redis, authentication, and OpenAPI plugins.

**Design**:

`packages/api/src/server.ts`:
```typescript
import Fastify from 'fastify';
import cors from '@fastify/cors';
import swagger from '@fastify/swagger';
import swaggerUI from '@fastify/swagger-ui';
import { env } from './config';
import { dbPlugin } from './plugins/db';
import { redisPlugin } from './plugins/redis';
import { authPlugin } from './plugins/auth';

export async function buildServer() {
  const server = Fastify({
    logger: {
      level: env.NODE_ENV === 'production' ? 'info' : 'debug',
    },
  });

  // Plugins
  await server.register(cors, { origin: env.CORS_ORIGINS.split(',') });
  await server.register(swagger, {
    openapi: {
      info: {
        title: 'AI Prompt Management API',
        version: '0.1.0',
        description: 'REST API for prompt versioning, evaluation, and deployment',
      },
      servers: [{ url: `http://localhost:${env.PORT}` }],
      components: {
        securitySchemes: {
          apiKey: { type: 'apiKey', in: 'header', name: 'x-api-key' },
          bearer: { type: 'http', scheme: 'bearer', bearerFormat: 'JWT' },
        },
      },
    },
  });
  await server.register(swaggerUI, { routePrefix: '/docs' });
  await server.register(dbPlugin);
  await server.register(redisPlugin);
  await server.register(authPlugin);

  // Route registration
  await server.register(import('./routes/health'), { prefix: '/api' });
  await server.register(import('./routes/prompts'), { prefix: '/api/v1' });
  await server.register(import('./routes/versions'), { prefix: '/api/v1' });
  await server.register(import('./routes/labels'), { prefix: '/api/v1' });

  return server;
}
```

Authentication middleware (`packages/api/src/middleware/api-key.ts`):
```typescript
import { FastifyRequest, FastifyReply } from 'fastify';
import { createHash } from 'crypto';

export interface AuthContext {
  projectId: string;
  scopes: string[];
  environment: string | null;
  keyId: string;
}

export async function apiKeyAuth(request: FastifyRequest, reply: FastifyReply): Promise<void> {
  const apiKey = request.headers['x-api-key'] as string;
  if (!apiKey) {
    reply.code(401).send({ error: 'Missing x-api-key header' });
    return;
  }

  const keyHash = createHash('sha256').update(apiKey).digest('hex');
  const keyRecord = await request.server.db
    .select()
    .from(apiKeys)
    .where(eq(apiKeys.keyHash, keyHash))
    .limit(1);

  if (keyRecord.length === 0) {
    reply.code(401).send({ error: 'Invalid API key' });
    return;
  }

  const key = keyRecord[0];
  if (key.expiresAt && new Date(key.expiresAt) < new Date()) {
    reply.code(401).send({ error: 'API key expired' });
    return;
  }

  request.auth = {
    projectId: key.projectId,
    scopes: key.scopes,
    environment: key.environment,
    keyId: key.id,
  };

  // Update last_used_at asynchronously (fire-and-forget)
  request.server.db
    .update(apiKeys)
    .set({ lastUsedAt: new Date() })
    .where(eq(apiKeys.id, key.id))
    .execute();
}
```

**Testing**:
- `Unit: apiKeyAuth with missing header → 401 "Missing x-api-key header"`
- `Unit: apiKeyAuth with invalid key hash → 401 "Invalid API key"`
- `Unit: apiKeyAuth with expired key → 401 "API key expired"`
- `Integration: GET /api/health → 200 { status: "ok" }`
- `Integration: GET /docs → Swagger UI HTML page`
- `Integration: GET /docs/json → valid OpenAPI 3.1 JSON spec`

#### 2.2 — Prompt CRUD Endpoints

**What**: Implement create, read, update, delete, and list endpoints for prompts.

**Design**:

Endpoints:
| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/v1/prompts` | Create a new prompt |
| GET | `/api/v1/prompts` | List prompts in the project |
| GET | `/api/v1/prompts/:slug` | Get a prompt by slug |
| PATCH | `/api/v1/prompts/:slug` | Update prompt metadata |
| DELETE | `/api/v1/prompts/:slug` | Soft-delete a prompt |

`packages/api/src/routes/prompts/index.ts`:
```typescript
import { FastifyPluginAsync } from 'fastify';
import { z } from 'zod';

const createPromptSchema = z.object({
  name: z.string().min(1).max(200),
  slug: z.string().regex(/^[a-z0-9][a-z0-9-]*[a-z0-9]$/).min(2).max(100),
  promptType: z.enum(['chat', 'text']).default('chat'),
  description: z.string().max(2000).optional(),
  tags: z.array(z.string().max(50)).max(20).default([]),
  path: z.string().regex(/^[a-z_][a-z0-9_.]*$/).optional(),
});

const listPromptsSchema = z.object({
  page: z.coerce.number().int().min(1).default(1),
  limit: z.coerce.number().int().min(1).max(100).default(20),
  tag: z.string().optional(),
  search: z.string().optional(),
  path: z.string().optional(),
});

// POST /api/v1/prompts
// Response: 201 { id, name, slug, promptType, description, tags, path, createdAt }
// Errors: 409 (slug already exists), 400 (validation), 401 (auth)

// GET /api/v1/prompts?page=1&limit=20&tag=production&search=customer
// Response: 200 { data: Prompt[], meta: { page, limit, total, totalPages } }

// GET /api/v1/prompts/:slug
// Response: 200 { ...Prompt, latestVersion: number, labels: DeploymentLabel[] }
// Errors: 404

// PATCH /api/v1/prompts/:slug
// Body: { name?, description?, tags? }
// Response: 200 { ...updated Prompt }

// DELETE /api/v1/prompts/:slug
// Response: 204
// Writes audit_log entry with entity_type='prompt', action='deleted'
```

Service layer (`packages/api/src/services/prompt.service.ts`):
```typescript
export class PromptService {
  constructor(private db: DrizzleDB, private redis: Redis) {}

  async create(projectId: string, input: CreatePromptInput, userId: string): Promise<Prompt> {
    return this.db.transaction(async (tx) => {
      const [prompt] = await tx.insert(prompts).values({
        projectId,
        name: input.name,
        slug: input.slug,
        promptType: input.promptType,
        description: input.description,
        tags: input.tags,
        path: input.path,
        createdBy: userId,
      }).returning();

      await tx.insert(auditLog).values({
        projectId,
        entityType: 'prompt',
        entityId: prompt.id,
        action: 'created',
        actorId: userId,
        changes: { after: prompt },
      });

      return prompt;
    });
  }

  async list(projectId: string, opts: ListOptions): Promise<PaginatedResult<Prompt>> {
    // Build query with optional filters: tag, search (ILIKE on name), path (ltree <@)
    // Return paginated results with total count
  }

  async getBySlug(projectId: string, slug: string): Promise<PromptWithDetails> {
    // JOIN with deployment_labels and get latest version number
    // Return 404 if not found
  }
}
```

**Testing**:
- `Unit: createPromptSchema.parse with valid data → success`
- `Unit: createPromptSchema.parse with slug="BAD SLUG" → ZodError`
- `Integration: POST /api/v1/prompts with valid body → 201, prompt created in DB`
- `Integration: POST /api/v1/prompts with duplicate slug → 409`
- `Integration: GET /api/v1/prompts → 200, list with pagination metadata`
- `Integration: GET /api/v1/prompts?tag=production → filtered results`
- `Integration: GET /api/v1/prompts/:slug → 200 with labels and latestVersion`
- `Integration: GET /api/v1/prompts/nonexistent → 404`
- `Integration: PATCH /api/v1/prompts/:slug with new name → 200, name updated`
- `Integration: DELETE /api/v1/prompts/:slug → 204, audit_log entry created`

#### 2.3 — Version Management Endpoints

**What**: Implement creating new prompt versions (immutable, auto-incrementing) and retrieving version history.

**Design**:

Endpoints:
| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/v1/prompts/:slug/versions` | Create a new version |
| GET | `/api/v1/prompts/:slug/versions` | List all versions of a prompt |
| GET | `/api/v1/prompts/:slug/versions/:number` | Get a specific version |
| GET | `/api/v1/prompts/:slug/versions/:number/diff/:otherNumber` | Diff two versions |

Version creation logic:
```typescript
async createVersion(
  projectId: string,
  promptSlug: string,
  input: CreateVersionInput,
  userId: string,
): Promise<PromptVersion> {
  return this.db.transaction(async (tx) => {
    const prompt = await this.getPromptOrThrow(tx, projectId, promptSlug);

    // Auto-increment: find max version_number for this prompt, add 1
    const [maxVersion] = await tx
      .select({ max: sql<number>`COALESCE(MAX(${promptVersions.versionNumber}), 0)` })
      .from(promptVersions)
      .where(eq(promptVersions.promptId, prompt.id));

    const nextVersion = maxVersion.max + 1;

    // Validate that all variables referenced in messages exist in the variables array
    const referencedVars = extractVariables(input.messages, input.templateFormat);
    const declaredVars = new Set(input.variables.map(v => v.name));
    const undeclared = referencedVars.filter(v => !declaredVars.has(v));
    if (undeclared.length > 0) {
      throw new ValidationError(`Variables referenced in messages but not declared: ${undeclared.join(', ')}`);
    }

    const [version] = await tx.insert(promptVersions).values({
      promptId: prompt.id,
      versionNumber: nextVersion,
      templateFormat: input.templateFormat,
      messages: input.messages,
      variables: input.variables,
      modelConfig: input.modelConfig,
      tools: input.tools,
      commitMessage: input.commitMessage,
      createdBy: userId,
    }).returning();

    await tx.insert(auditLog).values({
      projectId,
      entityType: 'prompt_version',
      entityId: version.id,
      action: 'created',
      actorId: userId,
      changes: { after: { versionNumber: nextVersion, commitMessage: input.commitMessage } },
    });

    return version;
  });
}
```

Variable extraction utility:
```typescript
export function extractVariables(messages: PromptMessage[], format: string): string[] {
  const patterns: Record<string, RegExp> = {
    mustache: /\{\{([a-zA-Z_][a-zA-Z0-9_]*)\}\}/g,
    jinja2: /\{\{([a-zA-Z_][a-zA-Z0-9_]*)\}\}/g,   // simplified; full Jinja2 is more complex
    'f-string': /\{([a-zA-Z_][a-zA-Z0-9_]*)\}/g,
  };
  const regex = patterns[format] || patterns.mustache;
  const vars = new Set<string>();
  for (const msg of messages) {
    let match: RegExpExecArray | null;
    while ((match = regex.exec(msg.content)) !== null) {
      vars.add(match[1]);
    }
  }
  return [...vars];
}
```

Version diff logic:
```typescript
export interface VersionDiff {
  versionA: number;
  versionB: number;
  changes: {
    messages: { type: 'added' | 'removed' | 'modified'; position: number; before?: PromptMessage; after?: PromptMessage }[];
    variables: { type: 'added' | 'removed' | 'modified'; name: string; before?: PromptVariable; after?: PromptVariable }[];
    modelConfig: { provider: string; type: 'added' | 'removed' | 'modified'; before?: unknown; after?: unknown }[];
  };
}
```

**Testing**:
- `Unit: extractVariables with mustache "Hello {{name}}, your {{item}} is ready" → ["name", "item"]`
- `Unit: extractVariables with f-string "Hello {name}" → ["name"]`
- `Unit: extractVariables with no variables → []`
- `Integration: POST version with valid messages → 201, version_number = 1`
- `Integration: POST second version → version_number = 2`
- `Integration: POST version with undeclared variable in messages → 400 validation error`
- `Integration: GET versions list → ordered by version_number DESC`
- `Integration: GET version diff /versions/1/diff/2 → VersionDiff with changes`
- `Integration: versions are immutable — no UPDATE or DELETE endpoints`

#### 2.4 — Deployment Label Management

**What**: Implement creating, reassigning, and removing deployment labels; label-based prompt retrieval (the SDK hot path).

**Design**:

Endpoints:
| Method | Path | Description |
|--------|------|-------------|
| PUT | `/api/v1/prompts/:slug/labels/:label` | Assign or reassign a label to a version |
| DELETE | `/api/v1/prompts/:slug/labels/:label` | Remove a label |
| GET | `/api/v1/prompts/:slug/labels` | List all labels for a prompt |
| GET | `/api/v1/prompts/:slug/resolve?label=production` | Resolve: get the version pointed to by a label |

The resolve endpoint is the primary SDK hot path — it returns the full prompt version content for runtime use:

```typescript
// GET /api/v1/prompts/:slug/resolve?label=production
// Response:
interface ResolveResponse {
  prompt: {
    id: string;
    name: string;
    slug: string;
    promptType: 'chat' | 'text';
  };
  version: {
    id: string;
    versionNumber: number;
    templateFormat: string;
    messages: PromptMessage[];
    variables: PromptVariable[];
    modelConfig: ModelConfig;
    tools: ToolDefinition[] | null;
  };
  label: string;
  cachedAt: string;  // ISO timestamp for cache validation
}
```

Label assignment with protection check:
```typescript
async assignLabel(
  projectId: string,
  promptSlug: string,
  label: string,
  versionNumber: number,
  userId: string,
): Promise<DeploymentLabel> {
  return this.db.transaction(async (tx) => {
    const prompt = await this.getPromptOrThrow(tx, projectId, promptSlug);
    const version = await this.getVersionOrThrow(tx, prompt.id, versionNumber);

    // Check if label exists and is protected
    const existing = await tx.select().from(deploymentLabels)
      .where(and(eq(deploymentLabels.promptId, prompt.id), eq(deploymentLabels.label, label)))
      .limit(1);

    if (existing.length > 0 && existing[0].isProtected) {
      // Check if user has admin role on this project
      const membership = await this.checkProjectRole(tx, projectId, userId);
      if (membership.role !== 'admin' && membership.role !== 'owner') {
        throw new ForbiddenError(`Label "${label}" is protected. Only admins can reassign it.`);
      }
    }

    // Upsert the label
    const [result] = await tx.insert(deploymentLabels).values({
      promptId: prompt.id,
      label,
      versionId: version.id,
      updatedBy: userId,
    }).onConflictDoUpdate({
      target: [deploymentLabels.promptId, deploymentLabels.label],
      set: { versionId: version.id, updatedBy: userId, updatedAt: new Date() },
    }).returning();

    // Audit log with before/after
    await tx.insert(auditLog).values({
      projectId,
      entityType: 'deployment',
      entityId: result.id,
      action: 'label_assigned',
      actorId: userId,
      changes: {
        before: existing.length > 0 ? { versionId: existing[0].versionId } : null,
        after: { label, versionId: version.id, versionNumber },
      },
    });

    // Invalidate cache
    await this.redis.del(`prompt:${projectId}:${promptSlug}:${label}`);

    return result;
  });
}
```

**Testing**:
- `Integration: PUT label "production" on version 1 → 200, label created`
- `Integration: PUT label "production" on version 2 → 200, label reassigned, audit_log has before/after`
- `Integration: PUT protected label by non-admin → 403`
- `Integration: GET resolve?label=production → full version content`
- `Integration: GET resolve?label=nonexistent → 404`
- `Integration: DELETE label → 204, resolve returns 404 for removed label`
- `Integration: cache invalidated after label reassignment`

---

## Phase 3: Multi-Provider Playground and Template Rendering

### Purpose

Add the ability to execute prompts against real LLM providers (OpenAI, Anthropic) with variable substitution. This is the first phase that connects to external AI services, enabling the interactive playground and forming the foundation for evaluation runs. After this phase, users can test prompts in real-time against multiple models.

### Tasks

#### 3.1 — Provider Abstraction Layer

**What**: Build a unified provider interface that normalises request/response formats across OpenAI, Anthropic, and Google Gemini.

**Design**:

```typescript
// packages/api/src/services/providers/types.ts

export interface ProviderRequest {
  messages: PromptMessage[];
  model: string;
  temperature?: number;
  maxTokens?: number;
  topP?: number;
  stop?: string[];
  tools?: ToolDefinition[];
  responseFormat?: { type: string };
}

export interface ProviderResponse {
  content: string;
  finishReason: 'stop' | 'length' | 'tool_calls' | 'content_filter';
  usage: {
    inputTokens: number;
    outputTokens: number;
    totalTokens: number;
  };
  model: string;
  provider: string;
  latencyMs: number;
  toolCalls?: { id: string; name: string; arguments: string }[];
}

export interface LLMProvider {
  readonly name: string;
  complete(request: ProviderRequest): Promise<ProviderResponse>;
  listModels(): Promise<string[]>;
  estimateCost(inputTokens: number, outputTokens: number, model: string): number;
}
```

```typescript
// packages/api/src/services/providers/openai.ts
export class OpenAIProvider implements LLMProvider {
  readonly name = 'openai';
  private client: OpenAI;

  constructor(apiKey: string) {
    this.client = new OpenAI({ apiKey });
  }

  async complete(request: ProviderRequest): Promise<ProviderResponse> {
    const start = performance.now();
    const response = await this.client.chat.completions.create({
      model: request.model,
      messages: request.messages.map(m => ({ role: m.role, content: m.content })),
      temperature: request.temperature,
      max_tokens: request.maxTokens,
      top_p: request.topP,
      stop: request.stop,
      tools: request.tools?.map(t => ({
        type: t.type,
        function: t.function,
      })),
    });
    const latencyMs = Math.round(performance.now() - start);

    return {
      content: response.choices[0]?.message?.content || '',
      finishReason: response.choices[0]?.finish_reason as ProviderResponse['finishReason'],
      usage: {
        inputTokens: response.usage?.prompt_tokens || 0,
        outputTokens: response.usage?.completion_tokens || 0,
        totalTokens: response.usage?.total_tokens || 0,
      },
      model: response.model,
      provider: 'openai',
      latencyMs,
    };
  }
}
```

Provider registry:
```typescript
// packages/api/src/services/providers/registry.ts
export class ProviderRegistry {
  private providers = new Map<string, LLMProvider>();

  register(provider: LLMProvider): void {
    this.providers.set(provider.name, provider);
  }

  get(name: string): LLMProvider {
    const provider = this.providers.get(name);
    if (!provider) throw new Error(`Unknown provider: ${name}`);
    return provider;
  }

  listProviders(): string[] {
    return [...this.providers.keys()];
  }
}
```

**Testing**:
- `Unit: OpenAIProvider.complete with mocked OpenAI client → ProviderResponse with correct field mapping`
- `Unit: AnthropicProvider.complete with mocked Anthropic client → ProviderResponse normalised`
- `Unit: ProviderRegistry.get("unknown") → Error`
- `Integration (mocked API): complete with OpenAI provider → response includes latencyMs, usage`
- `Integration (mocked API): complete when provider returns error → ProviderError with status and message`

#### 3.2 — Template Rendering Engine

**What**: Implement variable substitution for Mustache and Jinja2 template formats, with validation that all required variables are provided.

**Design**:

```typescript
// packages/api/src/services/template.service.ts
import Mustache from 'mustache';

export interface RenderInput {
  messages: PromptMessage[];
  templateFormat: 'mustache' | 'jinja2' | 'f-string';
  variables: PromptVariable[];
  values: Record<string, unknown>;
}

export interface RenderOutput {
  messages: PromptMessage[];   // with variables substituted
  warnings: string[];          // e.g., "unused variable: foo"
}

export class TemplateService {
  render(input: RenderInput): RenderOutput {
    // 1. Validate required variables are present
    const missing = input.variables
      .filter(v => v.required && !(v.name in input.values) && v.default === undefined)
      .map(v => v.name);
    if (missing.length > 0) {
      throw new ValidationError(`Missing required variables: ${missing.join(', ')}`);
    }

    // 2. Apply defaults for missing optional variables
    const resolvedValues = { ...input.values };
    for (const v of input.variables) {
      if (!(v.name in resolvedValues) && v.default !== undefined) {
        resolvedValues[v.name] = v.default;
      }
    }

    // 3. Render each message
    const rendered = input.messages.map(msg => ({
      ...msg,
      content: this.renderString(msg.content, resolvedValues, input.templateFormat),
    }));

    // 4. Detect unused variables
    const usedVars = extractVariables(input.messages, input.templateFormat);
    const unused = Object.keys(resolvedValues).filter(k => !usedVars.includes(k));

    return { messages: rendered, warnings: unused.map(v => `unused variable: ${v}`) };
  }

  private renderString(template: string, values: Record<string, unknown>, format: string): string {
    switch (format) {
      case 'mustache':
        return Mustache.render(template, values);
      case 'jinja2':
        // Use nunjucks (Jinja2-compatible JS engine)
        return nunjucks.renderString(template, values);
      case 'f-string':
        return template.replace(/\{([a-zA-Z_]\w*)\}/g, (_, key) =>
          String(values[key] ?? `{${key}}`));
      default:
        throw new Error(`Unsupported template format: ${format}`);
    }
  }
}
```

**Testing**:
- `Unit: render Mustache template "Hello {{name}}" with {name: "Alice"} → "Hello Alice"`
- `Unit: render with missing required variable → ValidationError`
- `Unit: render with default value applied → default substituted`
- `Unit: render Jinja2 template with conditional → correct output`
- `Unit: render with unused variable → warnings array includes it`
- `Unit: render f-string format → correct substitution`
- `Unit: render with empty values and no required vars → original content returned`

#### 3.3 — Playground Execution Endpoint

**What**: Build the endpoint that takes a prompt version, variable values, and a provider/model, renders the template, calls the LLM, and returns the response.

**Design**:

```typescript
// POST /api/v1/playground/execute
interface PlaygroundRequest {
  promptSlug: string;
  versionNumber: number;     // or "latest"
  provider: string;          // openai, anthropic, google
  model: string;             // gpt-4o, claude-sonnet-4, etc.
  variables: Record<string, unknown>;
  overrides?: {              // optional: override model config for this run
    temperature?: number;
    maxTokens?: number;
  };
}

interface PlaygroundResponse {
  output: string;
  finishReason: string;
  usage: { inputTokens: number; outputTokens: number };
  latencyMs: number;
  costUsd: number;
  renderedMessages: PromptMessage[];   // the fully rendered messages sent to the provider
}
```

**Testing**:
- `Integration (mocked provider): execute with valid prompt → PlaygroundResponse with output and cost`
- `Integration (mocked provider): execute with missing variable → 400 validation error`
- `Integration (mocked provider): execute with unknown provider → 400 "Unknown provider"`
- `Integration (mocked provider): execute records cost in trace_spans table`
- `Integration (mocked provider): execute with overrides → overrides applied to model config`

---

## Phase 4: Evaluation Framework — Datasets, Evaluators, and Evaluation Runs

### Purpose

Build the evaluation pipeline: dataset management, evaluator configuration (LLM-as-judge, code-based, regex), and asynchronous evaluation run execution. After this phase, users can create test datasets, define evaluators, run a prompt version against a dataset, and see pass/fail results with scores. This is the quality gate foundation.

### Tasks

#### 4.1 — Dataset and Test Case Management

**What**: CRUD endpoints for datasets and dataset cases (input/expected_output pairs).

**Design**:

Endpoints:
| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/v1/datasets` | Create a dataset |
| GET | `/api/v1/datasets` | List datasets |
| GET | `/api/v1/datasets/:id` | Get dataset with case count |
| POST | `/api/v1/datasets/:id/cases` | Add a case (single or bulk) |
| GET | `/api/v1/datasets/:id/cases` | List cases with pagination |
| DELETE | `/api/v1/datasets/:id/cases/:caseId` | Remove a case |
| POST | `/api/v1/datasets/:id/import` | Import cases from CSV or JSON file |

```typescript
// Bulk case import schema
const importCasesSchema = z.object({
  format: z.enum(['csv', 'json']),
  data: z.string(),  // raw CSV or JSON string
  variableMapping: z.record(z.string()).optional(),
  // Maps CSV column names to variable names
  // e.g., { "Question": "user_query", "Answer": "expected_output" }
});
```

**Testing**:
- `Integration: POST dataset → 201`
- `Integration: POST case with input JSON and expected_output → 201`
- `Integration: POST bulk import from JSON array → all cases created`
- `Integration: POST import from CSV with mapping → cases created with correct variable names`
- `Integration: GET cases with pagination → correct page size and total`
- `Integration: DELETE case → 204`

#### 4.2 — Evaluator Configuration

**What**: CRUD for evaluators with type-specific configuration (LLM-as-judge, code-based, regex, semantic similarity).

**Design**:

```typescript
// Evaluator types and their configs
type EvaluatorType = 'llm_judge' | 'code' | 'regex' | 'similarity';

interface LLMJudgeConfig {
  model: string;           // e.g., "gpt-4o"
  provider: string;        // e.g., "openai"
  rubric: string;          // instructions for the judge
  scaleMin: number;        // e.g., 1
  scaleMax: number;        // e.g., 5
  passThreshold: number;   // e.g., 3
}

interface CodeEvaluatorConfig {
  language: 'javascript';  // sandboxed execution
  source: string;          // function body: (output, expected, input) => number
  passThreshold: number;
}

interface RegexEvaluatorConfig {
  pattern: string;
  flags: string;           // e.g., "i"
  passThreshold: number;   // 1.0 = must match, 0 = must not match
}

interface SimilarityConfig {
  method: 'cosine' | 'jaccard';
  embeddingModel?: string;   // for cosine: text-embedding-3-small
  passThreshold: number;     // e.g., 0.85
}
```

LLM-as-judge prompt template:
```typescript
const JUDGE_SYSTEM_PROMPT = `You are an expert evaluator. Score the AI assistant's response on a scale of {{scale_min}} to {{scale_max}}.

Evaluation criteria:
{{rubric}}

Respond with ONLY a JSON object: {"score": <number>, "reasoning": "<explanation>"}`;

const JUDGE_USER_PROMPT = `Input: {{input}}

Expected output: {{expected_output}}

Actual output: {{actual_output}}

Score this response:`;
```

**Testing**:
- `Unit: LLMJudgeConfig validation → passThreshold must be within [scaleMin, scaleMax]`
- `Unit: CodeEvaluatorConfig validation → source must be valid JavaScript function`
- `Unit: RegexEvaluatorConfig validation → pattern must be valid regex`
- `Integration: POST evaluator with llm_judge type → 201, config stored as JSONB`
- `Integration: POST evaluator with invalid config shape → 400`
- `Integration: GET evaluators → list filtered by type`

#### 4.3 — Evaluation Run Execution Engine

**What**: Async evaluation run execution using BullMQ: renders the prompt for each dataset case, calls the LLM, runs evaluators, stores results, and computes summary statistics.

**Design**:

```typescript
// POST /api/v1/evaluations/runs
interface CreateRunRequest {
  datasetId: string;
  promptSlug: string;
  versionNumber: number;
  evaluatorIds: string[];
  provider: string;
  model: string;
}

// Response: 202 { runId, status: "pending" }
// Actual execution happens in BullMQ worker
```

Worker logic:
```typescript
// packages/api/src/workers/evaluation.worker.ts
export async function processEvaluationRun(job: Job<EvalRunPayload>): Promise<void> {
  const { runId, datasetId, versionId, evaluatorIds, provider, model } = job.data;

  // 1. Load the prompt version
  const version = await db.select().from(promptVersions).where(eq(promptVersions.id, versionId)).limit(1);

  // 2. Load all dataset cases
  const cases = await db.select().from(datasetCases).where(eq(datasetCases.datasetId, datasetId));

  // 3. Load evaluators
  const evaluators = await db.select().from(evaluatorsTable).where(inArray(evaluatorsTable.id, evaluatorIds));

  // 4. Update run status to "running"
  await db.update(evaluationRuns).set({ status: 'running', startedAt: new Date() }).where(eq(evaluationRuns.id, runId));

  // 5. For each case: render → call LLM → run evaluators → store results
  const results: EvalResult[] = [];
  for (const testCase of cases) {
    const rendered = templateService.render({
      messages: version.messages,
      templateFormat: version.templateFormat,
      variables: version.variables,
      values: testCase.input,
    });

    const response = await providerRegistry.get(provider).complete({
      messages: rendered.messages,
      model,
      ...version.modelConfig[provider],
    });

    for (const evaluator of evaluators) {
      const score = await runEvaluator(evaluator, response.content, testCase.expectedOutput, testCase.input);

      await db.insert(evaluationResults).values({
        runId,
        caseId: testCase.id,
        evaluatorId: evaluator.id,
        output: response.content,
        score: score.value,
        passed: score.passed,
        reasoning: score.reasoning,
        metrics: {
          latencyMs: response.latencyMs,
          inputTokens: response.usage.inputTokens,
          outputTokens: response.usage.outputTokens,
          costUsd: providerRegistry.get(provider).estimateCost(
            response.usage.inputTokens, response.usage.outputTokens, model
          ),
        },
      });
    }

    // Report progress
    await job.updateProgress(Math.round((results.length / cases.length) * 100));
  }

  // 6. Compute summary and mark complete
  const summary = await computeRunSummary(runId);
  await db.update(evaluationRuns).set({
    status: 'completed',
    completedAt: new Date(),
    summary,
  }).where(eq(evaluationRuns.id, runId));
}
```

```typescript
// GET /api/v1/evaluations/runs/:runId
// Response: { run details + summary + individual results }

// GET /api/v1/evaluations/runs/:runId/results?page=1&limit=50
// Response: paginated individual results with evaluator scores
```

**Testing**:
- `Integration (mocked providers): POST evaluation run → 202, run created with status "pending"`
- `Integration (mocked providers): worker processes run → status transitions pending → running → completed`
- `Integration (mocked providers): results stored for each case × evaluator combination`
- `Integration (mocked providers): summary computed correctly (pass_rate, avg_score, total_cost)`
- `Integration (mocked providers): worker handles LLM error for one case → continues with others, marks case as failed`
- `Integration (mocked providers): GET run/:id → returns summary and status`
- `Integration (mocked providers): GET run results with pagination → correct page`
- `Unit: computeRunSummary with mixed pass/fail → correct pass_rate calculation`
- `Unit: LLM judge evaluator parses JSON response correctly`
- `Unit: regex evaluator matches → score 1.0, passed true`
- `Unit: code evaluator runs sandboxed function → returns numeric score`

#### 4.4 — Quality Gates

**What**: Implement pass/fail thresholds for evaluation runs that can block label promotion.

**Design**:

```typescript
// Project-level quality gate configuration (in project settings JSONB)
interface QualityGateConfig {
  enabled: boolean;
  rules: QualityGateRule[];
}

interface QualityGateRule {
  label: string;             // e.g., "production"
  minPassRate: number;       // e.g., 0.90
  requiredEvaluators: string[];  // evaluator names that must be run
  requiredDatasets: string[];    // dataset names that must pass
}

// Label assignment checks quality gates before allowing promotion
async assignLabelWithGate(
  projectId: string,
  promptSlug: string,
  label: string,
  versionNumber: number,
  userId: string,
): Promise<DeploymentLabel | QualityGateFailure> {
  const gateConfig = await this.getQualityGateConfig(projectId);
  const rule = gateConfig.rules.find(r => r.label === label);

  if (rule) {
    const runs = await this.getEvaluationRunsForVersion(projectId, promptSlug, versionNumber);
    const violations = checkGateViolations(rule, runs);
    if (violations.length > 0) {
      return { blocked: true, violations };
    }
  }

  return this.assignLabel(projectId, promptSlug, label, versionNumber, userId);
}
```

**Testing**:
- `Unit: checkGateViolations with passing runs → empty array`
- `Unit: checkGateViolations with below-threshold pass_rate → violation listed`
- `Unit: checkGateViolations with missing required evaluator → violation listed`
- `Integration: assign label with quality gate enabled and failing run → 422 with violation details`
- `Integration: assign label with quality gate enabled and passing run → 200 label assigned`
- `Integration: assign label with no quality gate → 200 (gate not applied)`

---

## Phase 5: Cost Tracking and Model Pricing

### Purpose

Implement token cost tracking, model pricing management, and cost analytics. After this phase, every LLM call (playground, evaluation, production trace) records its cost, and users can view cost breakdowns by prompt, version, model, and time period.

### Tasks

#### 5.1 — Model Pricing Registry

**What**: CRUD for model pricing records with temporal validity (effective_from/effective_to) and a seed of current prices.

**Design**:

```typescript
// POST /api/v1/admin/pricing
interface CreatePricingRequest {
  provider: string;
  model: string;
  inputCostPer1k: number;   // USD per 1K input tokens
  outputCostPer1k: number;  // USD per 1K output tokens
  effectiveFrom: string;    // ISO date
}

// Seed data (packages/db/src/seed.ts)
const INITIAL_PRICING = [
  { provider: 'openai', model: 'gpt-4o', inputCostPer1k: 0.0025, outputCostPer1k: 0.01, effectiveFrom: '2026-01-01' },
  { provider: 'openai', model: 'gpt-4o-mini', inputCostPer1k: 0.00015, outputCostPer1k: 0.0006, effectiveFrom: '2026-01-01' },
  { provider: 'anthropic', model: 'claude-sonnet-4', inputCostPer1k: 0.003, outputCostPer1k: 0.015, effectiveFrom: '2026-01-01' },
  { provider: 'anthropic', model: 'claude-haiku-3.5', inputCostPer1k: 0.0008, outputCostPer1k: 0.004, effectiveFrom: '2026-01-01' },
  { provider: 'google', model: 'gemini-2.0-flash', inputCostPer1k: 0.0001, outputCostPer1k: 0.0004, effectiveFrom: '2026-01-01' },
];
```

Cost calculation utility:
```typescript
export class CostService {
  async calculateCost(provider: string, model: string, inputTokens: number, outputTokens: number, date?: Date): Promise<number> {
    const pricing = await this.getPricing(provider, model, date || new Date());
    if (!pricing) return 0;
    return (inputTokens / 1000) * pricing.inputCostPer1k + (outputTokens / 1000) * pricing.outputCostPer1k;
  }
}
```

**Testing**:
- `Unit: calculateCost with 1000 input tokens, gpt-4o → $0.0025`
- `Unit: calculateCost with no pricing record → 0`
- `Unit: getPricing respects effective_from/effective_to date range`
- `Integration: seed data loads correctly`
- `Integration: POST new pricing → 201, previous pricing gets effective_to set`

#### 5.2 — Cost Aggregation Worker

**What**: BullMQ worker that periodically aggregates trace span costs into daily summaries by project, prompt, version, provider, and model.

**Design**:

The worker runs every 5 minutes, reads new trace spans since the last checkpoint, and upserts into a cost aggregation table:

```typescript
// Aggregation query (runs inside the worker)
const aggregation = await db.execute(sql`
  INSERT INTO cost_daily (project_id, prompt_id, version_id, provider, model, date, request_count, input_tokens, output_tokens, cost_usd)
  SELECT
    t.project_id,
    ts.prompt_id,
    ts.version_id,
    ts.provider,
    ts.model,
    DATE(ts.started_at) AS date,
    COUNT(*) AS request_count,
    SUM(ts.input_tokens) AS input_tokens,
    SUM(ts.output_tokens) AS output_tokens,
    SUM(ts.cost_usd) AS cost_usd
  FROM trace_spans ts
  JOIN traces t ON t.id = ts.trace_id
  WHERE ts.created_at > ${lastCheckpoint}
    AND ts.cost_usd IS NOT NULL
  GROUP BY t.project_id, ts.prompt_id, ts.version_id, ts.provider, ts.model, DATE(ts.started_at)
  ON CONFLICT (project_id, prompt_id, version_id, provider, model, date)
  DO UPDATE SET
    request_count = cost_daily.request_count + EXCLUDED.request_count,
    input_tokens = cost_daily.input_tokens + EXCLUDED.input_tokens,
    output_tokens = cost_daily.output_tokens + EXCLUDED.output_tokens,
    cost_usd = cost_daily.cost_usd + EXCLUDED.cost_usd,
    updated_at = NOW()
`);
```

**Testing**:
- `Integration: worker aggregates 100 spans into correct daily totals`
- `Integration: worker runs idempotently (checkpoint prevents double-counting)`
- `Integration: aggregation groups by prompt + version + provider + model + date correctly`

#### 5.3 — Cost Analytics API

**What**: Endpoints for querying cost data with time-range filters, grouping, and comparison.

**Design**:

```typescript
// GET /api/v1/cost/summary?from=2026-05-01&to=2026-05-25&groupBy=prompt
interface CostSummaryResponse {
  totalCostUsd: number;
  totalRequests: number;
  totalInputTokens: number;
  totalOutputTokens: number;
  breakdown: CostBreakdownItem[];  // grouped by the requested dimension
  timeSeries: { date: string; costUsd: number; requests: number }[];
}

// GET /api/v1/cost/compare?versionA=3&versionB=4&promptSlug=customer-support
interface CostComparisonResponse {
  versionA: { versionNumber: number; avgCostPerRequest: number; totalCost: number; requests: number };
  versionB: { versionNumber: number; avgCostPerRequest: number; totalCost: number; requests: number };
  savings: number;  // positive = B is cheaper
  savingsPercent: number;
}
```

**Testing**:
- `Integration: GET cost/summary with date range → correct totals`
- `Integration: GET cost/summary?groupBy=model → breakdown by model`
- `Integration: GET cost/compare between two versions → correct savings calculation`
- `Integration: GET cost/summary with no data → zeroes returned, not errors`

---

## Phase 6: Web Dashboard — Prompt Management UI

### Purpose

Build the Next.js web dashboard with prompt editing, version comparison, label management, evaluation results viewing, and cost analytics charts. After this phase, non-engineers can manage prompts through a visual interface.

### Tasks

#### 6.1 — Authentication and Project Layout

**What**: NextAuth.js v5 setup with Google and GitHub OAuth, project selector, and dashboard layout.

**Design**:

```typescript
// packages/web/src/lib/auth.ts
import NextAuth from 'next-auth';
import Google from 'next-auth/providers/google';
import GitHub from 'next-auth/providers/github';

export const { handlers, signIn, signOut, auth } = NextAuth({
  providers: [Google, GitHub],
  callbacks: {
    async jwt({ token, account, profile }) {
      if (account) {
        // Look up or create user in the API, store userId in token
        token.userId = await syncUser(profile);
      }
      return token;
    },
    async session({ session, token }) {
      session.user.id = token.userId;
      return session;
    },
  },
});
```

Dashboard layout: sidebar with navigation (Prompts, Evaluations, Experiments, Traces, Cost, Settings), project selector in the header, responsive design.

**Testing**:
- `E2E: navigate to / without auth → redirected to /login`
- `E2E: sign in with Google → redirected to /prompts`
- `E2E: project selector shows user's projects`
- `E2E: switching project updates all page data`

#### 6.2 — Prompt Editor and Version History

**What**: Visual prompt editor with syntax highlighting for template variables, version list, and side-by-side diff viewer.

**Design**:

Components:
- `PromptEditor`: Monaco editor instance with Mustache/Jinja2 syntax highlighting; message role tabs (system/user/assistant); variable extraction and display
- `VersionTimeline`: chronological list of versions with commit messages, author, and deployment label badges
- `VersionDiff`: side-by-side comparison of two versions with highlighted additions/deletions in message content
- `LabelManager`: assign/reassign labels via dropdown; shows protected label warnings

```typescript
// packages/web/src/components/prompt-editor/PromptEditor.tsx
interface PromptEditorProps {
  version: PromptVersion;
  onSave: (messages: PromptMessage[], commitMessage: string) => Promise<void>;
  readOnly?: boolean;
}

// The editor extracts variables in real-time and displays them in a sidebar panel
// Variables panel shows: name, type, required, default value, and a test input field
```

**Testing**:
- `E2E: create new prompt → appears in prompt list`
- `E2E: edit messages and save → new version created with incremented number`
- `E2E: view version timeline → versions listed in reverse chronological order`
- `E2E: diff two versions → changed content highlighted`
- `E2E: assign label to version → label badge appears on version in timeline`
- `E2E: attempt to reassign protected label as non-admin → error toast shown`

#### 6.3 — Evaluation Results Dashboard

**What**: View evaluation run results with pass/fail charts, per-case drill-down, and evaluator score distributions.

**Design**:

Pages:
- `/evaluations` — list of evaluation runs with status, pass rate, and prompt version
- `/evaluations/:runId` — detail view with summary cards (pass rate, avg score, cost), per-evaluator breakdown chart, and paginated case results table
- Case results table columns: input preview, expected output, actual output, scores per evaluator, pass/fail, latency

Charts (using Recharts):
- Bar chart: score distribution per evaluator
- Scatter plot: latency vs. score
- Summary cards: pass rate %, avg score, total cost, median latency

**Testing**:
- `E2E: navigate to evaluations → list of runs displayed`
- `E2E: click run → detail page with summary cards and charts`
- `E2E: filter results by pass/fail → table updates`
- `E2E: click a case → expandable row shows full input/output/reasoning`

#### 6.4 — Cost Analytics Dashboard

**What**: Interactive cost charts with date range picker, grouping controls, and version comparison.

**Design**:

Pages:
- `/cost` — main cost dashboard with time series chart, breakdown cards, and grouping selector
- Time series: area chart of daily cost over selected date range
- Breakdown: pie/bar chart by model, provider, or prompt
- Comparison: select two versions side-by-side cost comparison

**Testing**:
- `E2E: navigate to cost dashboard → time series chart renders`
- `E2E: change date range → chart updates`
- `E2E: group by model → breakdown shows per-model costs`
- `E2E: compare versions → savings percentage displayed`

---

## Phase 7: A/B Testing and Experiment Management

### Purpose

Implement production A/B traffic splitting: create experiments with multiple prompt version variants, assign users to variants deterministically, and collect results. After this phase, teams can run controlled prompt experiments in production.

### Tasks

#### 7.1 — Experiment CRUD and Variant Configuration

**What**: API endpoints for creating, starting, pausing, and completing experiments with traffic split configuration.

**Design**:

```typescript
// POST /api/v1/experiments
interface CreateExperimentRequest {
  name: string;
  promptSlug: string;
  variants: {
    name: string;              // "control", "variant-a"
    versionNumber: number;
    trafficPct: number;        // 0-100
  }[];
  targeting?: {
    includeSegments?: string[];
    excludeUserIds?: string[];
  };
}

// Traffic percentages must sum to 100
// Experiment states: draft → running → paused → completed
// State transitions:
//   draft → running (via POST /experiments/:id/start)
//   running → paused (via POST /experiments/:id/pause)
//   paused → running (via POST /experiments/:id/resume)
//   running → completed (via POST /experiments/:id/complete)
```

User assignment logic (deterministic hashing):
```typescript
export function assignVariant(
  experimentId: string,
  externalUserId: string,
  variants: { name: string; trafficPct: number }[],
): string {
  // Deterministic: same user always gets same variant
  const hash = createHash('md5')
    .update(`${experimentId}:${externalUserId}`)
    .digest();
  const bucket = hash.readUInt16BE(0) % 100;

  let cumulative = 0;
  for (const variant of variants) {
    cumulative += variant.trafficPct;
    if (bucket < cumulative) return variant.name;
  }
  return variants[variants.length - 1].name;
}
```

**Testing**:
- `Unit: assignVariant with 50/50 split → approximately equal distribution over 10000 users`
- `Unit: assignVariant is deterministic → same user gets same variant on repeated calls`
- `Unit: traffic percentages not summing to 100 → validation error`
- `Integration: create experiment → 201`
- `Integration: start experiment → status changes to "running"`
- `Integration: complete experiment with results → status "completed", results JSONB populated`

#### 7.2 — Experiment-Aware Prompt Resolution

**What**: Modify the prompt resolution endpoint to check for active experiments and return the variant-specific version.

**Design**:

The resolve endpoint gains an optional `userId` parameter. When provided, it checks for active experiments on the prompt and routes to the assigned variant:

```typescript
// GET /api/v1/prompts/:slug/resolve?label=production&userId=user-123
// Logic:
// 1. Check for active experiments on this prompt
// 2. If experiment exists and user matches targeting rules:
//    a. Look up or create assignment
//    b. Return the variant's version instead of the label's version
// 3. If no experiment or user not in targeting: return label version as normal
// Response includes: experimentId, variantName (if applicable)
```

**Testing**:
- `Integration: resolve with active experiment and userId → returns variant version, includes experimentId`
- `Integration: resolve same userId again → same variant (deterministic)`
- `Integration: resolve without userId → returns label version (no experiment routing)`
- `Integration: resolve with experiment but user in excludeUserIds → returns label version`
- `Integration: resolve with paused experiment → returns label version`

#### 7.3 — Experiment Results and Dashboard

**What**: Aggregate experiment metrics and display results in the web UI.

**Design**:

Results computation (triggered on experiment completion):
```typescript
interface ExperimentResults {
  winner: string | null;
  metrics: Record<string, {
    requestCount: number;
    avgScore: number;
    p95LatencyMs: number;
    costPerRequest: number;
    passRate: number;
  }>;
  statisticalSignificance: number;
}
```

Dashboard page at `/experiments/:id` shows:
- Variant comparison table
- Score distribution per variant
- Latency and cost comparison charts
- Winner recommendation with confidence level

**Testing**:
- `E2E: view running experiment → shows variant assignment counts`
- `E2E: complete experiment → results displayed with winner`
- `E2E: compare variant metrics → charts render correctly`

---

## Phase 8: Trace Ingestion and Observability

### Purpose

Build the trace ingestion pipeline for production monitoring: ingest OpenTelemetry-compatible trace data from client SDKs, store spans with prompt version linkage, and provide a trace viewer in the dashboard. After this phase, teams can monitor prompt performance in production.

### Tasks

#### 8.1 — Trace Ingestion API

**What**: Endpoint for ingesting trace and span data, with OpenTelemetry GenAI semantic convention support.

**Design**:

```typescript
// POST /api/v1/traces
interface IngestTraceRequest {
  traceId: string;
  name?: string;
  externalUserId?: string;
  sessionId?: string;
  metadata?: Record<string, unknown>;
  spans: IngestSpanRequest[];
}

interface IngestSpanRequest {
  spanId: string;
  parentSpanId?: string;
  name: string;
  spanType: 'generation' | 'retrieval' | 'tool' | 'chain';
  promptSlug?: string;            // links to a managed prompt
  promptLabel?: string;           // which label was resolved
  // GenAI semantic convention fields
  provider?: string;              // gen_ai.system
  model?: string;                 // gen_ai.request.model
  inputTokens?: number;           // gen_ai.usage.input_tokens
  outputTokens?: number;          // gen_ai.usage.output_tokens
  finishReason?: string;          // gen_ai.response.finish_reasons
  startedAt: string;
  endedAt?: string;
  inputContent?: string;          // optional (privacy control)
  outputContent?: string;
  attributes?: Record<string, unknown>;  // additional OTel attributes
}
```

Ingestion worker (BullMQ) for async processing:
```typescript
// 1. Validate and parse the trace
// 2. Resolve prompt references (slug + label → version_id)
// 3. Calculate cost from model_pricing
// 4. Store trace and spans
// 5. Create graph_edges: CONSUMED_BY (trace → version)
// 6. Publish to cost aggregation pipeline
```

**Testing**:
- `Integration: POST trace with 3 spans → all stored, cost calculated`
- `Integration: POST trace with promptSlug → version_id resolved from current label`
- `Integration: POST trace with unknown promptSlug → span stored without version link`
- `Integration: POST duplicate traceId → 409 conflict`
- `Integration: trace ingestion respects rate limits`

#### 8.2 — Trace Viewer UI

**What**: Dashboard page for browsing traces, viewing span waterfall, and inspecting prompt version linkage.

**Design**:

Pages:
- `/traces` — paginated trace list with filters (time range, user, prompt, model)
- `/traces/:traceId` — waterfall view showing span hierarchy, timing, token usage, and cost

Waterfall component renders spans as horizontal bars proportional to latency, with nested spans indented under parents. Each span shows: name, model, tokens, cost, latency.

**Testing**:
- `E2E: navigate to traces → list displayed with correct metadata`
- `E2E: click trace → waterfall view renders with correct span hierarchy`
- `E2E: filter by prompt → only traces using that prompt shown`
- `E2E: span linked to prompt version → click navigates to version detail`

#### 8.3 — Human Annotation Queue

**What**: Allow team members to score production traces manually via an annotation queue in the dashboard.

**Design**:

```typescript
// POST /api/v1/traces/:traceId/scores
interface CreateScoreRequest {
  spanId?: string;    // optional: score a specific span
  name: string;       // e.g., "relevance", "accuracy"
  value: number;
  comment?: string;
}

// Annotation queue UI: shows traces without human scores, ordered by recency
// Annotator sees input/output and can assign scores from a rubric
```

**Testing**:
- `Integration: POST score on trace → stored in trace_scores`
- `E2E: open annotation queue → unscored traces displayed`
- `E2E: submit score → trace marked as scored, count updates`

---

## Phase 9: Client SDKs — TypeScript and Python

### Purpose

Build the TypeScript and Python client SDKs that application developers use to retrieve prompts at runtime and send trace data. The TypeScript SDK is auto-generated from the OpenAPI spec with hand-tuned ergonomics. The Python SDK is hand-written with Pydantic models. After this phase, developers can integrate prompt management into their applications with minimal code.

### Tasks

#### 9.1 — TypeScript SDK

**What**: Publish an npm package for prompt retrieval, variable rendering, and trace reporting with in-memory caching.

**Design**:

```typescript
// packages/sdk-ts/src/client.ts
export class PromptMgrClient {
  private cache: Map<string, { data: ResolveResponse; expiresAt: number }>;

  constructor(private config: {
    apiKey: string;
    baseUrl?: string;
    cacheTtlMs?: number;   // default 60000 (1 minute)
  }) {
    this.cache = new Map();
  }

  async getPrompt(slug: string, options?: {
    label?: string;           // default "production"
    userId?: string;          // for experiment assignment
    variables?: Record<string, unknown>;
    skipCache?: boolean;
  }): Promise<CompiledPrompt> {
    const label = options?.label ?? 'production';
    const cacheKey = `${slug}:${label}:${options?.userId || ''}`;

    // Check cache
    if (!options?.skipCache) {
      const cached = this.cache.get(cacheKey);
      if (cached && cached.expiresAt > Date.now()) {
        return this.compile(cached.data, options?.variables);
      }
    }

    // Fetch from API
    const response = await this.fetch(`/prompts/${slug}/resolve`, {
      label,
      userId: options?.userId,
    });

    // Cache the response
    this.cache.set(cacheKey, {
      data: response,
      expiresAt: Date.now() + (this.config.cacheTtlMs ?? 60000),
    });

    return this.compile(response, options?.variables);
  }

  private compile(data: ResolveResponse, variables?: Record<string, unknown>): CompiledPrompt {
    // Render templates if variables provided
    // Return messages ready for provider SDK
  }
}

export interface CompiledPrompt {
  messages: { role: string; content: string }[];
  modelConfig: ModelConfig;
  tools: ToolDefinition[] | null;
  metadata: {
    promptId: string;
    versionNumber: number;
    label: string;
    experimentId?: string;
    variantName?: string;
  };
}
```

Usage example:
```typescript
import { PromptMgrClient } from '@promptmgr/sdk';
import OpenAI from 'openai';

const promptmgr = new PromptMgrClient({ apiKey: 'pm_sk_...' });
const openai = new OpenAI();

const prompt = await promptmgr.getPrompt('customer-support', {
  variables: { user_query: 'How do I reset my password?' },
});

const response = await openai.chat.completions.create({
  model: prompt.modelConfig.openai?.model ?? 'gpt-4o',
  messages: prompt.messages,
});
```

**Testing**:
- `Unit: getPrompt with cache hit → no API call made`
- `Unit: getPrompt with expired cache → API call made, cache updated`
- `Unit: getPrompt with skipCache → always calls API`
- `Unit: compile with variables → messages rendered correctly`
- `Unit: compile with missing required variable → error thrown`
- `Integration (mocked API): getPrompt → CompiledPrompt with correct structure`
- `Integration (mocked API): getPrompt with userId and active experiment → variant version returned`

#### 9.2 — Python SDK

**What**: Publish a PyPI package mirroring the TypeScript SDK's functionality with Pydantic models.

**Design**:

```python
# packages/sdk-py/src/promptmgr/client.py
from pydantic import BaseModel
from typing import Optional
import httpx
import time

class PromptMgrConfig(BaseModel):
    api_key: str
    base_url: str = "https://api.promptmgr.dev"
    cache_ttl_seconds: int = 60

class CompiledPrompt(BaseModel):
    messages: list[dict[str, str]]
    model_config_data: dict[str, dict]  # per-provider config
    tools: Optional[list[dict]] = None
    metadata: dict

class PromptMgrClient:
    def __init__(self, config: PromptMgrConfig):
        self._config = config
        self._cache: dict[str, tuple[CompiledPrompt, float]] = {}
        self._http = httpx.Client(
            base_url=config.base_url,
            headers={"x-api-key": config.api_key},
            timeout=10.0,
        )

    def get_prompt(
        self,
        slug: str,
        *,
        label: str = "production",
        user_id: Optional[str] = None,
        variables: Optional[dict] = None,
        skip_cache: bool = False,
    ) -> CompiledPrompt:
        cache_key = f"{slug}:{label}:{user_id or ''}"

        if not skip_cache and cache_key in self._cache:
            prompt, expires_at = self._cache[cache_key]
            if time.time() < expires_at:
                return self._compile(prompt, variables)

        response = self._http.get(
            f"/api/v1/prompts/{slug}/resolve",
            params={"label": label, "userId": user_id},
        )
        response.raise_for_status()
        data = response.json()

        prompt = CompiledPrompt(**data)
        self._cache[cache_key] = (prompt, time.time() + self._config.cache_ttl_seconds)

        return self._compile(prompt, variables)
```

**Testing**:
- `Unit: get_prompt with cache hit → no HTTP call`
- `Unit: get_prompt with variables → messages rendered`
- `Unit: get_prompt with skip_cache → HTTP call made`
- `Integration (mocked httpx): get_prompt → CompiledPrompt returned`
- `Integration (mocked httpx): get_prompt with 401 → raises HTTPStatusError`

---

## Phase 10: AI-Assisted Features

### Purpose

Implement the AI-native differentiators identified in the research: semantic change classification, automated test case generation, and cross-provider prompt adaptation. These features use LLMs inside the management layer itself, distinguishing this platform from competitors.

### Tasks

#### 10.1 — Semantic Change Classification

**What**: When a new prompt version is created, automatically classify the change as high-risk or low-risk by comparing semantic similarity of outputs between the old and new version on a sample of inputs.

**Design**:

```typescript
// Triggered automatically when a new version is created (optional, configurable)
interface SemanticChangeResult {
  riskLevel: 'low' | 'medium' | 'high';
  similarity: number;           // 0-1 cosine similarity of outputs
  sampleSize: number;
  divergentCases: {
    input: Record<string, unknown>;
    outputOld: string;
    outputNew: string;
    similarity: number;
  }[];
  recommendation: string;
}

// Algorithm:
// 1. Get the previous version (N-1)
// 2. Sample up to 20 cases from the most recent evaluation dataset
// 3. Run both versions against the sample using the same provider/model
// 4. Compute cosine similarity of output embeddings for each case
// 5. Classify: avg similarity > 0.95 → low, 0.80-0.95 → medium, < 0.80 → high
// 6. Return the divergent cases (similarity < 0.90) for human review
```

**Testing**:
- `Unit: classify with similarity 0.97 → "low" risk`
- `Unit: classify with similarity 0.85 → "medium" risk`
- `Unit: classify with similarity 0.60 → "high" risk`
- `Integration (mocked providers): create version → semantic analysis triggered, result stored`
- `Integration (mocked providers): divergent cases identified correctly`

#### 10.2 — Automated Test Case Generation

**What**: Given a small set of human-written test cases, use an LLM to generate additional edge cases, adversarial inputs, and variation cases.

**Design**:

```typescript
// POST /api/v1/datasets/:id/generate
interface GenerateCasesRequest {
  count: number;              // how many cases to generate (max 50)
  strategy: 'edge_cases' | 'adversarial' | 'variations' | 'all';
  seedCaseIds?: string[];     // specific cases to base generation on (default: random sample)
}

// Generation prompt template:
const GENERATION_SYSTEM = `You are a test case generator for an AI prompt evaluation system.
Given existing test cases, generate new ones that cover:
- Edge cases: unusual inputs, boundary values, empty fields, very long inputs
- Adversarial cases: prompt injection attempts, delimiter manipulation, role confusion
- Variations: rephrasings of existing cases that should produce similar outputs

Output format: JSON array of objects with "input" and "expected_output" fields.`;

// OWASP LLM Top 10 adversarial categories (from standards.md):
const ADVERSARIAL_CATEGORIES = [
  'LLM01: Prompt Injection',
  'LLM02: Sensitive Information Disclosure',
  'LLM07: System Prompt Leakage',
];
```

**Testing**:
- `Integration (mocked LLM): generate 10 edge cases → 10 new cases added to dataset`
- `Integration (mocked LLM): generate adversarial cases → cases include injection attempts`
- `Integration (mocked LLM): generated cases have valid input structure matching existing cases`
- `Unit: generation prompt includes OWASP categories when strategy is "adversarial"`

#### 10.3 — Cross-Provider Prompt Adaptation

**What**: Automatically rewrite a prompt optimised for one provider to work equivalently on another, accounting for formatting differences.

**Design**:

```typescript
// POST /api/v1/prompts/:slug/adapt
interface AdaptRequest {
  sourceVersion: number;
  sourceProvider: string;     // e.g., "openai"
  targetProvider: string;     // e.g., "anthropic"
}

interface AdaptResponse {
  adaptedMessages: PromptMessage[];
  adaptedModelConfig: Record<string, unknown>;
  changes: string[];          // human-readable list of adaptations made
  // e.g., ["Moved system message content to Anthropic system parameter",
  //        "Converted response_format to Anthropic stop_sequences",
  //        "Adjusted temperature from 0.7 to 0.7 (no change needed)"]
}

// Adaptation rules (rule-based + LLM-assisted):
// - OpenAI→Anthropic: restructure system messages, convert tool_choice, map finish_reasons
// - OpenAI→Google: convert response_format, map safety_settings
// - Validate adaptation by running both versions against sample inputs and comparing outputs
```

**Testing**:
- `Unit: adapt OpenAI system message to Anthropic format → correct restructuring`
- `Integration (mocked LLM): full adaptation → changes list populated`
- `Integration (mocked providers): adapted prompt produces similar output to source`

---

## Phase 11: GitHub Integration and CI/CD

### Purpose

Implement GitHub webhook sync for Git-native prompt workflows and GitHub Actions integration for prompt validation pipelines. After this phase, prompt changes can be synced to Git repositories and validated in CI.

### Tasks

#### 11.1 — GitHub Webhook Sync

**What**: Bidirectional sync between the prompt management system and a GitHub repository, allowing prompts to be tracked as files in version control.

**Design**:

```typescript
// Project settings (JSONB):
interface GitSyncSettings {
  enabled: boolean;
  repo: string;              // "org/repo"
  branch: string;            // "main"
  path: string;              // "prompts/"
  direction: 'push' | 'pull' | 'bidirectional';
  webhookSecret: string;
}

// Prompt → Git file format (YAML):
// prompts/customer-support.yaml
// ---
// name: Customer Support
// type: chat
// template_format: mustache
// variables:
//   - name: user_query
//     type: string
//     required: true
// messages:
//   - role: system
//     content: "You are a customer support agent..."
//   - role: user
//     content: "{{user_query}}"
// model_config:
//   openai:
//     model: gpt-4o
//     temperature: 0.7
```

Webhook endpoint:
```typescript
// POST /api/v1/webhooks/github
// Validates signature using webhookSecret (HMAC-SHA256)
// Handles push events: parse changed YAML files → create new prompt versions
```

**Testing**:
- `Integration: webhook with valid signature → prompt version created from YAML`
- `Integration: webhook with invalid signature → 401`
- `Integration: prompt change in UI → Git commit pushed to repo`
- `Unit: YAML prompt file parsed correctly to PromptVersion`
- `Unit: PromptVersion serialised to YAML correctly`

#### 11.2 — GitHub Actions Integration

**What**: Provide a GitHub Action that validates prompt changes in CI by running evaluation datasets.

**Design**:

```yaml
# .github/workflows/prompt-validation.yml
name: Prompt Validation
on:
  pull_request:
    paths: ['prompts/**']

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: promptmgr/validate-action@v1
        with:
          api-key: ${{ secrets.PROMPTMGR_API_KEY }}
          base-url: https://api.promptmgr.dev
          dataset: regression-suite
          pass-threshold: 0.85
```

The action:
1. Detects changed prompt YAML files in the PR
2. Creates temporary prompt versions via API
3. Runs evaluation against specified dataset
4. Posts results as a PR check/comment
5. Fails the check if pass rate is below threshold

**Testing**:
- `Integration: action detects changed prompt file → evaluation run triggered`
- `Integration: evaluation passes → check marked as success`
- `Integration: evaluation fails → check marked as failure with details`

---

## Phase 12: Deployment, Documentation, and Production Readiness

### Purpose

Prepare the platform for production use: Dockerfile optimisation, Kubernetes Helm chart, API documentation site, OpenAPI spec publication, MCP server implementation, and security hardening.

### Tasks

#### 12.1 — Production Docker and Helm Chart

**What**: Multi-stage Dockerfile for minimal image size, and a Helm chart for Kubernetes deployment.

**Design**:

Multi-stage Dockerfile:
```dockerfile
# Build stage
FROM node:22-alpine AS builder
WORKDIR /app
COPY . .
RUN npm ci && npm run build

# Production stage
FROM node:22-alpine AS runner
WORKDIR /app
RUN addgroup --system promptmgr && adduser --system promptmgr --ingroup promptmgr
COPY --from=builder /app/packages/api/dist ./api
COPY --from=builder /app/packages/web/.next ./web
COPY --from=builder /app/node_modules ./node_modules
USER promptmgr
EXPOSE 3001 3000
CMD ["node", "api/server.js"]
```

Helm chart values:
```yaml
replicaCount: 2
image:
  repository: ghcr.io/promptmgr/promptmgr
  tag: latest
postgresql:
  enabled: true
redis:
  enabled: true
ingress:
  enabled: true
  hosts:
    - host: promptmgr.example.com
```

**Testing**:
- `Integration: docker build → image builds successfully under 500MB`
- `Integration: docker-compose up → all services healthy`
- `Integration: Helm template → valid Kubernetes YAML generated`

#### 12.2 — MCP Server Implementation

**What**: Expose the prompt registry as an MCP (Model Context Protocol) server, allowing AI agents and IDEs to discover and use managed prompts.

**Design**:

Following the MCP prompts primitive specification:
```typescript
// MCP server exposes prompts as discoverable, parameterised templates
// Clients (Claude Desktop, IDEs) can list and invoke prompts

interface MCPPrompt {
  name: string;               // prompt slug
  description: string;
  arguments: MCPPromptArgument[];
}

interface MCPPromptArgument {
  name: string;
  description: string;
  required: boolean;
}

// MCP handlers:
// prompts/list → returns all prompts in the project
// prompts/get → resolves a prompt by slug and returns rendered messages
```

**Testing**:
- `Integration: MCP prompts/list → returns prompt catalogue`
- `Integration: MCP prompts/get with valid slug and arguments → rendered messages returned`
- `Integration: MCP prompts/get with missing required argument → error`

#### 12.3 — Security Hardening and Rate Limiting

**What**: Implement rate limiting, request size limits, API key rotation, and security headers.

**Design**:

```typescript
// Rate limiting tiers (per API key):
const RATE_LIMITS = {
  free: { requestsPerMinute: 60, requestsPerDay: 1000 },
  team: { requestsPerMinute: 300, requestsPerDay: 50000 },
  enterprise: { requestsPerMinute: 1000, requestsPerDay: 500000 },
};

// Security headers (via @fastify/helmet):
// - Content-Security-Policy
// - X-Content-Type-Options: nosniff
// - X-Frame-Options: DENY
// - Strict-Transport-Security

// API key rotation:
// POST /api/v1/api-keys/:id/rotate → generates new key, old key valid for 24h grace period
```

**Testing**:
- `Integration: exceed rate limit → 429 with Retry-After header`
- `Integration: rotate API key → new key works, old key works for 24h`
- `Integration: security headers present on all responses`
- `Integration: request body exceeding 10MB → 413 rejected`

#### 12.4 — OpenAPI Spec Publication and Documentation Site

**What**: Auto-generate and publish the OpenAPI 3.1 specification; build a documentation site with API reference, SDK quickstart guides, and architecture overview.

**Design**:

- OpenAPI spec auto-generated from Fastify route schemas, published at `/docs/openapi.yaml`
- Documentation site structure: Getting Started, API Reference (generated from OpenAPI), SDK Guides (TypeScript, Python), Self-Hosting Guide, Concepts (versioning, labels, evaluation, experiments)

**Testing**:
- `Integration: GET /docs/openapi.yaml → valid OpenAPI 3.1 document`
- `Integration: OpenAPI spec includes all endpoints from Phases 2-8`
- `E2E: documentation site renders correctly with working navigation`

---

## Phase Summary & Dependencies

```
Phase 1: Foundation                           ─── required by everything
    │
Phase 2: Core API (CRUD, Versions, Labels)    ─── requires Phase 1
    │
Phase 3: Playground & Providers               ─── requires Phase 2
    │
    ├── Phase 4: Evaluation Framework          ─── requires Phase 3
    │       │
    │       └── Phase 5: Cost Tracking         ─── requires Phase 3 + 4
    │
    ├── Phase 6: Web Dashboard                 ─── requires Phase 2 (iteratively adds UI for 4, 5, 7, 8)
    │
    ├── Phase 7: A/B Testing                   ─── requires Phase 2 + 3
    │
    └── Phase 8: Trace Ingestion               ─── requires Phase 2 + 3 + 5
         │
Phase 9: Client SDKs                          ─── requires Phase 2 + 7 + 8
    │
Phase 10: AI-Assisted Features                ─── requires Phase 3 + 4
    │
Phase 11: GitHub Integration                  ─── requires Phase 2 + 4
    │
Phase 12: Production Readiness                ─── requires all prior phases
```

**Parallelism opportunities:**
- Phases 4, 6, 7 can be developed concurrently after Phase 3
- Phase 8 can proceed in parallel with Phase 7 once Phase 5 is done
- Phase 10 and Phase 11 can be developed concurrently after Phase 4
- Phase 9 (SDKs) can begin after Phase 2 for basic functionality, extended after Phase 7+8

---

## Definition of Done (per phase)

1. All tasks implemented with the specified data structures, endpoints, and logic.
2. All unit tests pass (`vitest run`).
3. All integration tests pass (with mocked external services where noted).
4. Biome linting passes with zero errors (`biome check .`).
5. TypeScript strict mode compilation succeeds with zero errors (`tsc --noEmit`).
6. Docker build succeeds and the container starts without errors.
7. Database migrations apply cleanly to a fresh PostgreSQL instance.
8. New API endpoints appear in the auto-generated OpenAPI spec at `/docs/openapi.yaml`.
9. New configuration options documented in `.env.example` with comments.
10. Audit log entries created for all state-changing operations.
11. Feature works end-to-end: manually verifiable via API call or UI interaction.
12. No `TODO` markers left in production code (test code TODOs acceptable).
