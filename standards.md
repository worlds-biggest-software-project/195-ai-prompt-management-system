# Standards & API Reference

> Project: AI Prompt Management System · Generated: 2026-05-03

## Industry Standards & Specifications

### ISO Standards

**ISO/IEC 42001:2023 — AI Management Systems (AIMS)**
- URL: https://www.iso.org/standard/42001
- The first global certifiable standard for AI management systems. Requires documented change control, audit trails, and approval processes for AI systems — directly relevant to prompt versioning, governance, and approval workflows in production AI applications. Organisations in regulated industries (healthcare, finance) increasingly need AIMS certification, which requires that prompt changes are auditable artefacts with traceable version history.

**ISO/IEC 25010 — Systems and Software Quality Models**
- URL: https://www.iso.org/standard/35733.html
- Software quality model covering reliability, maintainability, security, and usability. Applicable when defining evaluation metrics for prompt quality, particularly for dimensions like functional correctness (accuracy), reliability (consistency across runs), and security (resistance to injection attacks).

---

### W3C & IETF Standards

**RFC 7230–7235 — HTTP/1.1 (and RFC 9110–9114 for HTTP/2 and HTTP/3)**
- URL: https://httpwg.org/specs/
- The foundational HTTP specifications underpinning all REST APIs in this space. Relevant for designing prompt retrieval endpoints, caching headers (ETag, Cache-Control), and conditional request semantics for SDK-side prompt caching.

**RFC 6749 — OAuth 2.0 Authorization Framework**
- URL: https://datatracker.ietf.org/doc/html/rfc6749
- Industry standard for delegated API access. Relevant for multi-tenant prompt management systems where teams need scoped access tokens to read/write prompts in specific projects or environments.

**RFC 7519 — JSON Web Tokens (JWT)**
- URL: https://datatracker.ietf.org/doc/html/rfc7519
- Standard for compact, self-contained tokens. Widely used alongside OAuth 2.0 for API authentication in SaaS prompt management tools, including for scoped environment-level access (e.g. read-only production token vs. write-enabled staging token).

**RFC 8288 — Web Linking**
- URL: https://datatracker.ietf.org/doc/html/rfc8288
- Defines the Link header for expressing relationships between resources. Relevant for hypermedia-driven prompt APIs that link a prompt version to its evaluation results, deployment history, or parent prompt.

---

### Data Model & API Specifications

**OpenAPI Specification 3.1**
- URL: https://spec.openapis.org/oas/v3.1.0
- The de facto standard for describing REST APIs. Langfuse, LangSmith, and Vellum all publish OpenAPI specs for their prompt management APIs. An open-source prompt management tool should publish a versioned OpenAPI 3.1 spec to enable SDK auto-generation, API explorer tools, and third-party integrations.

**JSON Schema (Draft 2020-12)**
- URL: https://json-schema.org/specification.html
- Standard for describing and validating JSON data structures. Directly applicable for defining prompt template schemas, variable type validation, and evaluation result payloads. Used internally by OpenAPI 3.1 for request/response validation.

**Semantic Versioning 2.0.0 (SemVer)**
- URL: https://semver.org/
- De facto standard for communicating breaking vs. non-breaking changes. Applied by several tools (e.g. Langfuse) to prompt template versions. A prompt management system should adopt SemVer or a compatible convention to distinguish backwards-compatible variable additions from breaking template restructures.

**Jinja2 Template Specification**
- URL: https://jinja.palletsprojects.com/en/stable/templates/
- De facto standard templating engine used by LangChain, PromptLayer, Agenta, and others for parameterised prompt templates. Supports variables, conditionals, and loops for constructing dynamic prompts. An alternative is Mustache (https://mustache.github.io/), which is logic-less and available across more languages.

**OpenAI Chat Completions API — Message Schema**
- URL: https://platform.openai.com/docs/api-reference/chat
- The de facto cross-provider schema for prompt messages (system/user/assistant roles, tool calls, structured content parts). Adopted by Anthropic, Google, Mistral, and most inference providers. A prompt management tool should store and serve prompts in this format or provide adapters to and from it.

---

### Security & Authentication Standards

**OWASP Top 10 for Large Language Model Applications 2025**
- URL: https://owasp.org/www-project-top-10-for-large-language-model-applications/
- The authoritative community-maintained list of LLM security risks. LLM01:2025 (Prompt Injection) is the highest-priority risk for prompt management systems: a system that stores and serves prompts must defend against indirect injection from untrusted content entering prompt templates. LLM07:2025 (System Prompt Leakage) and LLM02:2025 (Sensitive Information Disclosure) are also directly relevant.

**NIST AI Risk Management Framework (AI RMF)**
- URL: https://www.nist.gov/system/files/documents/2023/01/26/AI_RMF_1_0.pdf
- Voluntary US framework for AI risk management organised around Govern, Map, Measure, and Manage functions. Relevant for teams building AI governance into their prompt management process, particularly the Measure function (evaluation) and Manage function (deployment with rollback). Promptfoo maps its red-team outputs to this framework.

**NIST SP 800-63 — Digital Identity Guidelines**
- URL: https://pages.nist.gov/800-63-4/
- NIST standard for identity and authentication. Relevant when designing the authentication layer for a prompt management API, particularly for enterprise deployments requiring multi-factor authentication and strong API key management practices.

**OAuth 2.0 Scopes and OpenID Connect 1.0**
- URL: https://openid.net/specs/openid-connect-core-1_0.html
- Extension of OAuth 2.0 providing identity tokens. Used in enterprise SaaS tools for SSO integration (Google Workspace, Okta, Azure AD). Relevant for a multi-tenant prompt management system requiring per-organisation isolation and enterprise IAM integration.

---

### OpenTelemetry & Observability Standards

**OpenTelemetry GenAI Semantic Conventions (Stable as of early 2026)**
- URL: https://opentelemetry.io/docs/specs/semconv/gen-ai/
- Standardised attribute names and types for LLM spans, metrics, and events — covering token usage (gen_ai.usage.input_tokens, gen_ai.usage.output_tokens), model identifiers, request parameters, and prompt/completion content. Adopted by Langfuse, Agenta, and others. A prompt management tool should emit OTel-compatible traces linking each prompt retrieval and inference call to the specific prompt version used, enabling correlation across the observability stack.

**OpenTelemetry Specification**
- URL: https://opentelemetry.io/docs/specs/otel/
- The full OTel specification covering traces, metrics, logs, and the SDK/exporter model. The OTLP (OpenTelemetry Protocol) wire format is the standard for shipping telemetry data. A prompt management tool should support OTLP export to allow customers to route trace data to their existing observability backends (Grafana, Datadog, Honeycomb, etc.).

---

### MCP Server Specifications

**Model Context Protocol (MCP) — Prompts Primitive**
- URL: https://modelcontextprotocol.io/specification/2025-11-25
- MCP defines three server-side primitives: tools (actions), resources (read-only context), and prompts (reusable templates). The prompts primitive is directly applicable to a prompt management system: an MCP server can expose stored prompt templates as selectable, parameterised interactions that MCP clients (Claude Desktop, IDEs, agents) can invoke. This enables prompt management as a live service to agentic AI workflows without custom integrations.
- URL for prompts concept: https://modelcontextprotocol.info/docs/concepts/prompts/

---

## Similar Products — Developer Documentation & APIs

### Langfuse
- **Description:** Open-source LLM engineering platform with prompt versioning, deployment labels, tracing, evaluation, and a GitHub integration for Git-native prompt workflows.
- **API Documentation:** https://api.reference.langfuse.com/
- **SDKs/Libraries:** Python SDK, JS/TS SDK (both on PyPI/npm); auto-generated from OpenAPI spec
- **Developer Guide:** https://langfuse.com/docs
- **Standards:** REST/JSON; OpenAPI 3.x spec published at https://cloud.langfuse.com/generated/api/openapi.yml; OpenTelemetry-compatible tracing
- **Authentication:** API key (project-scoped public/secret key pair)

### PromptLayer
- **Description:** SaaS prompt registry with Git-inspired versioning, production A/B traffic splitting, cost tracking, and a visual editor for non-engineers.
- **API Documentation:** https://docs.promptlayer.com/reference/rest-api-reference
- **SDKs/Libraries:** Python (pip install promptlayer); JavaScript (REST API direct usage)
- **Developer Guide:** https://docs.promptlayer.com/
- **Standards:** REST/JSON; no public OpenAPI spec identified
- **Authentication:** API key (header-based)

### Vellum
- **Description:** Enterprise LLM platform with structured prompt versioning, workflow orchestration, multi-environment promotion with quality gates, and a low-code visual builder.
- **API Documentation:** https://docs.vellum.ai/
- **SDKs/Libraries:** Python (https://github.com/vellum-ai/vellum-python-sdks), Node.js (https://github.com/vellum-ai/vellum-client-node), Go (https://github.com/vellum-ai/vellum-client-go)
- **Developer Guide:** https://docs.vellum.ai/developers/getting-started/overview
- **Standards:** REST/JSON; SDKs are MIT-licensed open-source
- **Authentication:** API key (Workspace Settings → API Key)

### Agenta
- **Description:** Open-source LLMOps platform with branch-based prompt versioning, collaborative playground, evaluation framework, and OpenTelemetry-compatible observability.
- **API Documentation:** https://agenta.ai/docs/
- **SDKs/Libraries:** Python SDK; JavaScript/TypeScript SDK (Vercel AI SDK integration)
- **Developer Guide:** https://agenta.ai/docs/prompt-engineering/quick-start
- **Standards:** REST/JSON; OpenTelemetry GenAI semantic conventions; Unified Invoke API at https://cloud.agenta.ai/services/completion/v0/invoke
- **Authentication:** API key (Authorization: ApiKey {api_key} header)

### Braintrust
- **Description:** AI observability and evaluation platform with dataset-driven prompt management, environment promotion with quality gates, and an AI assistant (Loop) for automated optimisation.
- **API Documentation:** https://www.braintrust.dev/docs/guides/api
- **SDKs/Libraries:** Python (https://github.com/braintrustdata/braintrust-api-py), JavaScript/TypeScript (https://github.com/braintrustdata/braintrust-sdk), Java (https://github.com/braintrustdata/braintrust-java)
- **Developer Guide:** https://www.braintrust.dev/docs/
- **Standards:** REST/JSON; OpenAPI-described endpoints; Vercel AI SDK observability integration
- **Authentication:** Bearer token (API key)

### Promptfoo
- **Description:** Open-source CLI tool for evaluating prompts, agents, and RAG pipelines, with red-teaming capabilities and CI/CD integration. Now part of OpenAI.
- **API Documentation:** https://www.promptfoo.dev/docs/intro/
- **SDKs/Libraries:** CLI (npx promptfoo); Node.js library; Docker image
- **Developer Guide:** https://www.promptfoo.dev/docs/
- **Standards:** YAML declarative configuration; OWASP LLM Top 10, NIST AI RMF, MITRE ATLAS, EU AI Act compliance mapping; MCP testing support
- **Authentication:** API keys for connected LLM providers; no separate Promptfoo auth layer

### LangSmith
- **Description:** LangChain's observability, evaluation, and prompt management platform with online/offline evaluation, agent tracing, and 30+ reusable evaluator templates.
- **API Documentation:** https://api.smith.langchain.com/docs (Swagger UI); https://api.smith.langchain.com/redoc (ReDoc)
- **SDKs/Libraries:** Python, TypeScript, Go, Java — all in https://github.com/langchain-ai/langsmith-sdk
- **Developer Guide:** https://docs.langchain.com/langsmith/home
- **Standards:** REST/JSON; OpenTelemetry-compatible tracing; API base URL: https://api.smith.langchain.com
- **Authentication:** API key (x-api-key header)

### Maxim AI
- **Description:** Enterprise-grade end-to-end AI quality platform covering prompt management, pre-production simulation, and production observability with SOC 2/HIPAA/GDPR compliance.
- **API Documentation:** https://www.getmaxim.ai/ (enterprise docs behind account)
- **SDKs/Libraries:** REST API and SDKs; framework integrations for LangGraph, LangChain, CrewAI
- **Developer Guide:** Available via enterprise account
- **Standards:** REST/JSON; framework-agnostic provider integrations; SOC 2, HIPAA, GDPR compliance
- **Authentication:** API key; SSO (Okta, Azure AD, Google Workspace); RBAC

---

## Notes

**Emerging: OpenTelemetry GenAI Conventions as the unified observability contract.** The GenAI semantic conventions stabilised in early 2026, establishing standardised attribute names for LLM calls across the industry. Tools that adopt this standard gain interoperability with the broader OTel ecosystem (Grafana, Honeycomb, Datadog) without custom exporters.

**MCP Prompts primitive is underutilised.** While MCP is widely adopted for tools and resources, the prompts primitive (reusable, parameterised prompt templates surfaced to LLM clients) has seen limited tooling support. There is an opportunity for a prompt management system to expose its prompt registry as an MCP server, enabling direct integration with agent frameworks and AI-enabled IDEs.

**No single open data model standard for prompt templates.** The OpenAI Chat Completions message schema is the de facto interchange format for prompt content, but there is no standardised schema for prompt metadata (versioning, deployment labels, variable definitions, evaluation criteria). An open-source project that defines and publishes such a schema (as a JSON Schema or OpenAPI component) could become an important interoperability layer.

**EU AI Act compliance requirements are maturing.** For systems deployed in Europe or processing data of EU citizens, the EU AI Act (effective August 2024, enforcement from 2026) may require documented change control for high-risk AI system prompts. This creates demand for audit-trail and approval-workflow features that few current tools provide adequately.
