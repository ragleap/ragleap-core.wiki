# RagLeap Core — Wiki Home

Welcome to the `ragleap-core` monorepo wiki. This repo hosts the open,
pip-installable layer of the RagLeap ecosystem: focused, independently
versioned Python libraries published to PyPI, plus the standalone
self-hostable app they're built alongside.

This wiki and `packages.ragleap.com` cover the open-source project. RagLeap is currently open source only; a managed cloud version is planned.

---

## Live packages

| Package | Purpose | PyPI version | Tests | Docs |
|---|---|---|---|---|
| [`ragleap-rag`](https://pypi.org/project/ragleap-rag/) | Core retrieval — 6 vector backends, guardrails, query rewriting, structured output, cost tracking, metadata-aware ingest() | **v0.15.0** | 350 passed, 18 skipped (CI) | [packages.ragleap.com](https://packages.ragleap.com) |
| [`ragleap-graph`](https://pypi.org/project/ragleap-graph/) | Neo4j knowledge-graph retrieval — entity/relation extraction, cross-chunk relation extraction, ontology cross-validation, lineage tracing, audit logging, concurrent-write safety, schema migrations | **v0.10.0** | 108 (92 passed without live credentials, 16 skipped) | [packages.ragleap.com](https://packages.ragleap.com) |
| [`ragleap-vectorstores`](https://pypi.org/project/ragleap-vectorstores/) | Pluggable vector backends beyond `ragleap-rag` core's 6 — Chroma, LanceDB (embedded/local), Redis (RediSearch/Redis Stack), Upstash Vector (managed serverless), and OpenSearch (k-NN) | **v0.5.2** | 48 passing (+14 live-only Upstash tests, +16 live-only OpenSearch tests) | [packages.ragleap.com](https://packages.ragleap.com) |
| [`ragleap-tools`](https://pypi.org/project/ragleap-tools/) | Standalone, dependency-light tools for LLM tool-calling — 12 stateless tools, sandboxed file ops (symlink-escape protected), search_documents (hybrid vector+keyword search, optional per-document filename= scoping), search_web (pluggable BYOK providers - Tavily, Serper), search_github_repositories (optional token), describe_image (pluggable BYOK vision providers - Gemini, Anthropic), optional ragleap-rag-backed ingestion; every HTTP provider has a response-size cap and a hard total deadline; a @tool decorator turns a type-annotated function into a tool and a Toolkit dispatches a model's call safely (arguments validated before the handler runs, no exception escapes; the generated schemas are not live-checked against any provider) | **v0.5.1** | 362 passing | [packages.ragleap.com](https://packages.ragleap.com) |
| [`ragleap-integrations`](https://pypi.org/project/ragleap-integrations/) | MCP client over Streamable HTTP returning `ragleap-tools` Tool objects - owner-configured servers and an exact tool allowlist, modern (2026-07-28) and legacy (2025-06-18) protocol paths, stdlib-only bounded HTTPS transport (public-address check, pinned IP, verified TLS, wall-clock deadline). Live-checked against public servers: the legacy path (DeepWiki) and the modern 2026-07-28 path for discovery only (Google Cloud MCP endpoints). Also live-checked on the mock MCP servers of mcpplaygroundonline.com (2026-10-17 with 0.1.1, 2026-10-24 with the published 0.2.0 wheel): modern tools/call, bearer auth and the legacy fallback worked. Not yet live-verified: x-mcp-header mirroring, pagination and the client's handling of a live -32022 reply. Version 0.2.0 adds connect() and governance (untrusted tool hints, approval hook, audit events). Live-checked on 2026-10-25 against Google Cloud's Pub/Sub MCP endpoint (tools/list only, no credentials): connect() discovery, the annotation parsing and the approval flags matched an independent calculation from the real hints. The approve hook, its denial text and the per-call audit events are tested against fake servers only. Version 0.3.0 adds multi-tenant use (McpHub: a token per request for each Scope, narrowed allowlists, per-tenant approval and rate limits, scoped audit events). Live-checked on 2026-10-26 with the branch source and on 2026-10-27 with the published wheel against a mock MCP auth server (it cannot tell tenants apart, so separation is shown from the requests sent); approve_scoped, allow_for, policy_for and a real audit log were tested against fake servers only | **v0.3.0** | 331 passing | [packages.ragleap.com](https://packages.ragleap.com) |
| [`ragleap-agents`](https://pypi.org/project/ragleap-agents/) | Single-agent act-observe loop over `ragleap-tools` Tool objects: schema-checked actions, untrusted tool results, a taint rule that forces approval for outbound tools after untrusted content, pause/resume through a pluggable store (in-memory and SQLite included). Verified with scripted models and a local fake server, and run against Groq with three models; since 0.5.0, sub-agents through a delegate tool; in a live delegation check the taint rule held a send for approval in 3 of 8 runs whose prompts asked for it, and no real model has yet proposed an injected send on its own | **v0.5.0** | 208 tests | [packages.ragleap.com](https://packages.ragleap.com) |
| [`ragleap-security`](https://pypi.org/project/ragleap-security/) | Small, auditable security primitives: immutable tenant scopes, a hash-chained audit log (tamper-evident, not tamper-proof), secrets that do not print themselves plus a heuristic redactor, and hard input limits. Standard library only. Not independently audited | **v0.1.0** | 101 tests, 30 mutations killed | [packages.ragleap.com](https://packages.ragleap.com) |
| [`ragleap-memory`](https://pypi.org/project/ragleap-memory/) | Durable, tenant-scoped long-term memory in one SQLite file: FTS5 keyword search, typed entries with trust labels (new entries default to untrusted), supersede, forget, export, erase (removes the text from the file), optional audit log. Needs ragleap-security. New in 0.2.0: a token budget on search, per-tenant quotas and usage counters, one file per tenant, and download/upload of a memory as a file. Retrieval quality has not been benchmarked. Not independently audited | **v0.2.0** | 306 tests, 84 mutations killed | [packages.ragleap.com](https://packages.ragleap.com) |
| [`ragleap-optimizer`](https://pypi.org/project/ragleap-optimizer/) | Measure-first token reduction for LLM requests: exact repeated-context removal, whitespace and JSON minifying, a stable prompt prefix, bounded tool-output trimming (reports when it loses information), a tenant-scoped exact cache, retries and fallback, and an evaluation harness that compares quality before and after. No savings figure is claimed. Not independently audited | **v0.1.0** | 156 tests, 84 mutations killed | [packages.ragleap.com](https://packages.ragleap.com) |
| [`ragleap-ops`](https://pypi.org/project/ragleap-ops/) | Kubernetes deployment manifests + Helm chart with NetworkPolicies, Ingress+TLS, multi-env values, and Backup/DR, zero-permission ServiceAccounts and read-only root filesystems (not neo4j), live-tested on a real cluster | **v0.6.2** | 1 passing (+ live kind-cluster deploy) | [packages.ragleap.com](https://packages.ragleap.com) |
| [`ragleap-app-chart`](https://pypi.org/project/ragleap-app-chart/) | Generic, reusable Helm chart for arbitrary services -- not RagLeap-specific, deployable via a `services:` list and range loops, with multi-env values and a live-tested worked example | **v0.3.2** | 0 unit tests (helm lint + live kind-cluster deploy) | [packages.ragleap.com](https://packages.ragleap.com) |
| [`ragleap-terraform`](https://pypi.org/project/ragleap-terraform/) | Terraform module that creates a local kind cluster and installs the RagLeap Helm charts; tested on a real cluster, no cloud modules yet | **v0.1.1** | 1 passing (+ live apply/destroy on a real cluster) | [packages.ragleap.com](https://packages.ragleap.com) |
| [`ragleap-ansible`](https://pypi.org/project/ragleap-ansible/) | Ansible roles that prepare and harden a fresh Ubuntu server: deploy user, sudo, unattended upgrades, opt-in SSH hardening and an opt-in firewall; tested in a container and on GitHub-hosted real hosts (Ubuntu 22.04 and 24.04) in CI, does not install k3s, Helm or the charts yet | **v0.1.2** | 1 passing (+ container idempotence test, real-host tests in CI) | [packages.ragleap.com](https://packages.ragleap.com) |
| [`ragleap-observability`](https://pypi.org/project/ragleap-observability/) | Prometheus, Grafana, Loki + Promtail for `ragleap-ops`, live-verified end-to-end against a real cluster (pg_up 1, real non-zero metrics; 21+ real log streams with correct namespace/pod/container labels). AlertManager wired to Prometheus with a first real alert rule (optional Slack/email receivers, off by default; delivery verified against a Slack-compatible stand-in, real Slack/email send not yet confirmed); per-workload zero-permission ServiceAccounts, pods-only Promtail role, configurable Grafana admin password; optional Grafana Alloy log shipper (off by default, verified on one kind node); opt-in availability SLO alerts (0.8.0, plus an absent() alert for vanished targets in 0.8.2; tested with promtool, on a real Prometheus in one container, and on a kind cluster with AlertManager delivering to a stand-in receiver (slow burn firing and a real Slack or email send not tested); no request-level SLOs because the app exports no metrics yet); the wheel includes the chart from 0.8.1; SLO/SLI dashboards not yet built. | **v0.8.4** | 0 unit tests (helm lint + live kind-cluster deploy) | [packages.ragleap.com](https://packages.ragleap.com) |
| [`ragleap-voice`](https://pypi.org/project/ragleap-voice/) | Open, local speech library (MIT): `transcribe()` and `synthesize()` with an optional Whisper large-v3 engine and an Indic Parler-TTS engine, on top of a licence-checked manifest and hash-verified model downloads. Pre-alpha: every model is unverified and none is a default, each engine has been tested on only a few clips, and the opt-in number-word normalizers have not been reviewed by fluent speakers. No claim is made that it is better than any other product | **v0.3.3** | 484 passing, 2 skipped (fake engines; no real-model tests in CI) | [package docs](https://github.com/ragleap/ragleap-core/tree/main/packages/ragleap-voice/docs) |
| [`ragleap-physical`](https://pypi.org/project/ragleap-physical/) | Pre-alpha, simulation only: a simulation-first, observe-first safety bridge between AI agents and simulators. The AI can only propose; a named person approves the exact change; limits live only in the bridge and are checked again when the change is applied; the outcome is verified in the simulator. Four AI-facing tools and a small MCP server, an operator console for the human approval step, MuJoCo adapters (optional extra), workspace limits, two- and three-joint arms, an offline ROS 2 observe-only mock, a simulated machine tool (tool wear), and observe-only energy and MTConnect mocks. Not built: MQTT, PLC or real-robot bridges. Nothing here controls real hardware. Not independently audited. MuJoCo results are repeatable within one installed environment only; the wear-study numbers are invented. AI-assisted | **v0.0.4** | 283 passed with MuJoCo and the MCP SDK installed (Colab, Python 3.13.18, 2026-11-06; also 283 on Python 3.10.12); CI on Python 3.10, 3.11 and 3.12 | [package docs](https://github.com/ragleap/ragleap-core/tree/main/packages/ragleap-physical) |


### Java

| Package | Purpose | Maven Central version | Tests | Docs |
|---|---|---|---|---|
| [`ragleap-rag` (Java)](https://central.sonatype.com/artifact/io.github.antonyrag/ragleap-rag) | Java port of ragleap-rag's core pipeline — connection pooling, embeddings (7 providers), all 6 vector backends (pgvector, FAISS, Qdrant, Weaviate, Milvus, Pinecone — Milvus and Pinecone are code-complete but not live-verified), retrieval, generation (streaming, structured output, vision), conversation memory, query rewriting, 27-format document parser, OCR, audio and video ingestion, ingestion service, and the RagLeap entry point (ask, streaming, retrieve, evaluate, history, document methods, batch ingestion) | **v0.13.0** | 502 (release build: 0 failing, 8 skipped; five timing-sensitive live-Ollama tests are excluded from the release build; tests that need live services or the tesseract and ffmpeg binaries skip themselves in CI) | [packages.ragleap.com](https://packages.ragleap.com) |
| [`ragleap-graph` (Java)](https://central.sonatype.com/artifact/io.github.antonyrag/ragleap-graph) | Java port of ragleap-graph's Neo4j graph index over the HTTP Query API (no Bolt driver): regex entity extraction, optional LLM entity and relation extraction with deduplication (through a small LlmClient interface, with an optional ragleap-rag adapter; not live-verified against real model providers), document upsert with composite keys and typed relations, document, entity, related-entity, relation, lineage and entity-type queries, GraphRetriever (hybrid or graph only, with citations), and one-time backfills with a migration runner, and a Postgres audit writer (PostgresAuditSink over plain JDBC; the PostgreSQL driver is supplied by the user; verified live on Postgres) | **v0.3.0** | 142 (release build: 0 failing, 34 skipped; parity tests need Python-generated fixtures and live tests need a Neo4j server and a Postgres database; verified live on Neo4j 5.26.29 Community only) | [release notes](https://github.com/ragleap/ragleap-core/releases/tag/ragleap-graph-java-v0.3.0) |
| [`ragleap-vectorstores` (Java)](https://central.sonatype.com/artifact/io.github.antonyrag/ragleap-vectorstores) | Java port of ragleap-vectorstores' OpenSearch (REST), Upstash (REST) and Redis Stack (built-in RESP2 client, no extra dependency) backends, each with a SQLite registry, checked by recorded-request parity against the real Python backends; depends on ragleap-rag. OpenSearch and Redis were live-checked once, Upstash is not live-verified; Chroma and LanceDB are not ported | **v0.1.0** | 28 (local run with fixtures: 0 failing, 2 live tests skipped; without fixtures and live services 10 skipped) | [release notes](https://github.com/ragleap/ragleap-core/releases/tag/ragleap-vectorstores-java-v0.1.0) |
| [`ragleap-terraform` (Java jar)](https://central.sonatype.com/artifact/io.github.antonyrag/ragleap-terraform) | The Terraform module files of ragleap-terraform packaged as a jar, with a small class (`RagleapTerraform`) that reads them from the classpath. Not a code port: the jar carries the same files as the PyPI wheel under the same paths, compared byte for byte after publishing. Terraform itself is not included or run | **v0.1.1** | Parity check against the wheel (file list and contents) in CI; no test count recorded | [release notes](https://github.com/ragleap/ragleap-core/releases/tag/ragleap-terraform-java-v0.1.1) |
| [`ragleap-ansible` (Java jar)](https://central.sonatype.com/artifact/io.github.antonyrag/ragleap-ansible) | The Ansible files of ragleap-ansible packaged as a jar, with a small read-only class (`RagleapAnsible`) that reads them from the classpath. Not a code port: the jar carries the same files as the PyPI wheel under the same paths, compared byte for byte after publishing. Ansible itself is not included or run | **v0.1.2** | Parity check against the wheel (file list and contents) in CI; no test count recorded | [release notes](https://github.com/ragleap/ragleap-core/releases/tag/ragleap-ansible-java-v0.1.2) |
| [`ragleap-observability` (Java jar)](https://central.sonatype.com/artifact/io.github.antonyrag/ragleap-observability) | The Helm chart of ragleap-observability (Prometheus, Grafana, Loki + Promtail and AlertManager: the infrastructure monitoring package, not the planned tracing library) packaged as a jar, with a small class (`RagleapObservability`) that reads the chart files from the classpath. Not a code port: the jar carries the same 17 files as the PyPI wheel under the same paths, compared byte for byte after publishing. Helm and Kubernetes are not included and the class does not install charts | **v0.8.4** | Parity check against the wheel (file list and contents) in CI; no test count recorded | [release notes](https://github.com/ragleap/ragleap-core/releases/tag/ragleap-observability-java-v0.8.4) |

Independently versioned from the Python `ragleap-rag` package above, not kept in lockstep — now at full vector-backend parity (all 6 ported), but not yet at full feature parity overall (the document parser covers 27 of 28 formats, no Parquet; OCR, video audio extraction, transcription, the ingestion service, batch ingestion and the RagLeap entry point are ported; URL ingestion, reranking, the Redis query cache and the async variants are not). Cross-backend benchmark and failure-mode matrix: [results and raw data](https://github.com/ragleap/ragleap-core/blob/main/java/ragleap-rag/benchmark/RESULTS.md). See `java/ragleap-rag/pom.xml`'s description in the main repo for exact current scope.

---

### JavaScript / TypeScript

| Package | Purpose | npm version | Tests | Docs |
|---|---|---|---|---|
| [`@ragleap/rag`](https://www.npmjs.com/package/@ragleap/rag) | TypeScript building blocks for RAG: document ingestion, text chunking, embeddings, answer generation, vector search on PostgreSQL/pgvector, conversation memory, structured output validation, caching, sanitization and observability hooks (Node.js 22 or later) | **v0.2.0** (0.1.0 is also on npm) | 158 (run by the maintainer on the server; not run in CI yet) | [source and README](https://github.com/ragleap/ragleap-core/tree/main/js/ragleap-rag) |

Early release: published by hand without npm provenance, and parity with the Python and Java `ragleap-rag` is not verified (missing features and behavioral differences have not been audited). Versions are independent of the Python and Java packages. `@ragleap/graph` and `@ragleap/vectorstores` are not on npm yet.

## Full ecosystem roadmap (12 packages)

Status definitions: **Live** = published to PyPI today · **Next** = actively
planned, not yet started · **After** = planned, depends on the "Next" tier
landing first · **Ongoing** = grows continuously alongside every phase ·
**Decision needed** / **Later** = intentionally not yet scoped · **Vision**
= early discussion only, explicitly not a committed roadmap item.
**Evolution** = post 1-12 vision — same AI Workforce OS extends to physical world (MQTT/ROS/PLC, sensors → actions).

| # | Package | Purpose | Status |
|---|---|---|---|
| 1 | `ragleap-rag` | Core retrieval | **Live — v0.15.0** |
| 2 | `ragleap-graph` | Neo4j knowledge-graph retrieval | **Live — v0.10.0** |
| 3 | `ragleap-vectorstores` | Pluggable vector backends beyond `ragleap-rag` core's 6 | **Live — v0.5.2** |
| 4 | `ragleap-tools` | Stateless tools + sandboxed file ops + document search + web search + image description + a @tool decorator and a Toolkit for LLM tool-calling (code-exec/HTTP-fetch/connectors deliberately deferred) | **Live — v0.5.1** |
| 5 | `ragleap-integrations` | MCP client over Streamable HTTP that returns `ragleap-tools` Tool objects (curated native connectors and channel integrations are not built yet) | **Live — v0.3.0** |
| 6 | `ragleap-agents` | Single-agent act-observe loop over `ragleap-tools` Tool objects: schema-checked actions, untrusted tool results, taint rule with approval gates, pause/resume, an OpenAI-compatible adapter, sub-agents through a delegate tool (nested approval planned) | **Live — v0.5.0** |
| 7 | `ragleap-flows` | Low-code orchestration + HITL, bootstrapped from existing n8n integration | After |
| 8 | `ragleap-observability` | Tracing, hallucination detection, LLM-as-judge eval framework | Decision needed — no internal precedent yet |
| ⚠️ | **Naming note** | The PyPI name `ragleap-observability` is already taken by a separate, shipped package (infra monitoring — Prometheus/Grafana/Loki/AlertManager for `ragleap-ops`, see the live-packages table above). This roadmap item (LLM tracing/eval framework) will need a different package name when built. | — |
| 9 | `ragleap-ops` | Docker/K8s templates, Helm charts, CI/CD, IaC | **Live — v0.6.2** (K8s manifests, Helm chart, NetworkPolicies, Ingress+TLS, multi-env, Backup/DR — all live-tested) |
| -- | `ragleap-app-chart` | Generic, reusable Helm chart for arbitrary services -- not RagLeap-specific, not part of the numbered 1-14 sequence above | **Live -- v0.3.2** |
| -- | `ragleap-terraform` | Terraform modules (local kind cluster + RagLeap charts) -- not part of the numbered sequence | **Live -- v0.1.1** (also a Java jar on Maven Central, v0.1.1) |
| -- | `ragleap-ansible` | Ansible roles that prepare and harden a fresh Ubuntu server (user, sudo, updates, opt-in SSH hardening and firewall) -- not part of the numbered sequence | **Live -- v0.1.2** (also a Java jar on Maven Central, v0.1.2) |
| 10 | `ragleap-studio` | Visual low-code builder UI | Later |
| 11 | `ragleap-memory` | Durable, tenant-scoped long-term memory library (SQLite and FTS5 keyword search, token budget, quotas, one file per tenant, memory file download/upload); embeddings, consolidation and the agents adapter are planned | **Live — v0.2.0** (alpha; retrieval quality not benchmarked) |
| 12 | `ragleap-intelligence` | "AI Employee Twin" vision — persistent per-employee AI assistant | **Vision only** — not scoped, not committed |
| 13 | `ragleap` | Meta-package — everything bundled | Later — packaging/bundling strategy not yet decided |
| 14 | `ragleap-physical` | Embodied AI, started as a simulation-first safety bridge (MuJoCo, offline ROS 2 mock, observe-only MTConnect and energy mocks). MQTT, PLC and real-robot bridges are not built | **Live — v0.0.4** (pre-alpha, simulation only; not independently audited) |
| 15 | `ragleap-security` | Small, auditable security primitives (tenant scopes, hash-chained audit log, secret handling, input limits) | **Live — v0.1.0** (alpha; not independently audited) |
| 16 | `ragleap-optimizer` | Measure-first token reduction layer for LLM requests (repeated-context removal, minifying, bounded trimming, scope-keyed exact cache, retries and fallback, evaluation harness); routing, compression, a semantic cache and framework adapters are planned | **Live — v0.1.0** (alpha; no savings figure claimed; not independently audited) |

For the full narrative behind each phase, see [Roadmap](./Roadmap.md).

---

## The two layers

| Layer | What | Where |
|---|---|---|
| 1. Standalone open-source app | Full "RagLeap Core" app — FastAPI web layer, WhatsApp/Telegram/Discord/Voice channels, Neo4j knowledge graph, `docker compose up` deployable | This repo — `core/`, `channels/`, `db/` |
| 2. Focused pip-installable libraries | `ragleap-rag`, `ragleap-graph`, `ragleap-vectorstores`, `ragleap-tools`, `ragleap-ops`, `ragleap-app-chart`, `ragleap-observability`, `ragleap-terraform`, `ragleap-integrations`, `ragleap-agents`, `ragleap-ansible` (live today), more planned | This repo — `packages/` |

`docs.ragleap.com` covers the standalone app (Layer 1): how to install, configure and use it. If you're here for the pip packages, see `packages.ragleap.com` for API reference and quickstarts.

---

## Contributing

- Everyone who has contributed, including people who reported and discussed issues, has a public, verifiable record at https://ragleap.com/contributors/
- Every claim in code, docs, and marketing is either live-verified against
  real infrastructure or explicitly labeled unverified. No projected or
  estimated numbers presented as measured.
- PRs go through the standard 14-step release cycle for anything touching
  a published package (see [Roadmap](./Roadmap.md) for the full checklist).
- Open issues are the source of truth for what's actually planned next —
  check the issue tracker before proposing new scope, especially around
  items marked "decision needed" above.
- This monorepo has concurrent automated sessions working on it alongside
  human contributors. If you see unfamiliar branches or stashes, they're
  very likely legitimate in-progress work — please don't discard them.

---

*Last synced with `Roadmap.md` and PyPI as of `ragleap-graph` v0.9.0 /
`ragleap-rag` v0.13.0 / `ragleap-vectorstores` v0.5.2 / `ragleap-tools` v0.5.1 / `ragleap-integrations` v0.3.0 / `ragleap-agents` v0.5.0. If anything here
looks stale, the PyPI version pages and `packages.ragleap.com` are the
live source of truth.*
