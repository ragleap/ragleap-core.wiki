# RagLeap Roadmap

This page summarizes the current status of the RagLeap ecosystem across
its two layers: the standalone open-source app and the focused pip-installable packages. All version numbers here
are live-verified against real PyPI releases and real code - not
projected or aspirational. If anything here looks out of date, check
[Home.md](Home.md) and the package's own CHANGELOG.md, which are the
real sources of truth.

## Layer 2 — pip-installable packages (current focus)

| # | Package | Purpose | Status |
|---|---|---|---|
| 1 | `ragleap-rag` | Core retrieval: ingestion, hybrid vector search, provider-agnostic generation, guardrails | Complete v0.13.0 - 350 passed, 18 skipped in CI (skipped tests are not counted as passing). Live-verified against real infrastructure: PgVector, FAISS, Qdrant, Weaviate. NOT live-verified: Milvus and Pinecone (tracked in issue #510). CORRECTION: this row previously said v0.12.3 / 245 tests and was stale. v0.12.9 fixed real bugs found by live testing: Qdrant and Weaviate returned raw cosine scores in [-1,1] instead of the [0,1] range the other backends use, and Weaviate hardcoded localhost and mismatched its named vector. v0.13.0 (behavior change) made ingest_url() download through a guarded fetcher (non-public addresses are refused unless allow_private_urls=True) and added size limits on zip-based extraction; v0.12.10 fixed the [web] extra (lxml_html_clean was missing, so a fresh install could not import trafilatura), parquet extraction (no extra installed pandas) and ragleap.__version__ (the 0.12.9 wheel reported 0.12.6), made 12 environment-dependent tests hermetic, and CI now installs the formats, web and backend extras. Known limits of the v0.13.0 guards: name resolution is not covered by the timeouts, and 6to4/NAT64 addresses are not specially handled (issue #534). Known honest limitation: token_count is word-count not real tokenization. (Milvus similarity_score normalization was fixed in v0.12.3 - previously inconsistent with the other 5 backends' [0,1] range; verified against Milvus's own docs before fixing.) |
| 2 | `ragleap-graph` | Neo4j knowledge-graph-augmented retrieval | Complete v0.9.0 - 108 tests (92 passed without live credentials, 16 skipped). LLM entity/relation extraction, hybrid vector+graph retrieval, per-document idempotency, lineage lookup (find_lineage), per-user data isolation (user_id=), Postgres-backed audit logging (audit=), concurrent-write safety via composite_key uniqueness constraints + automatic retry-with-backoff on Neo4j transient deadlocks (closes #183), cross-chunk relation extraction (cross_chunk_relations=, #154, best with a capable provider - small local models can produce incorrect relations rather than none), and ontology cross-validation between relation types and entity types (relation_ontology=, #152). Eval framework (graph-RAG vs vector-RAG accuracy, #153) remains open - needs domain-expert-authored labeled test cases. |
| 3 | `ragleap-vectorstores` | Pluggable vector backends beyond what ships in ragleap-rag core | Complete v0.5.1 - 78 tests (48 always-run + 14 live-only Upstash + 16 live-only OpenSearch), live-verified. CORRECTION: v0.5.0 shipped OpenSearchBackend using datetime.UTC, which only exists on Python 3.11+, so insert_document() raised AttributeError on Python 3.10 despite this package declaring support for 3.10 - reproduced with the published v0.5.0 wheel and fixed in v0.5.1 (datetime.timezone.utc, works on every supported version); the deprecated datetime.utcnow() was also removed from the four older backends in the same release, with the identical timestamp format preserved; the 16 OpenSearch tests were run locally against OpenSearch 3.8.0 only and skip in CI. Five backends: ChromaBackend (chromadb's embedded PersistentClient), LanceDBBackend (embedded via a directory path, real upsert semantics via merge_insert()), RedisBackend (RediSearch/Redis Stack HNSW index - requires a real running server), UpstashBackend (managed serverless REST API - no local mode at all, index must pre-exist via the Upstash console), and OpenSearchBackend (OpenSearch k-NN with the lucene engine - requires a real running instance; the document registry is a second OpenSearch index). Live-verified OpenSearch gotchas: the nmslib engine is rejected on OpenSearch 3.0+, and the cosinesimil score is (1 + cosine) / 2. Known honest limitations: supports_sparse() reports False for all five; RedisBackend's metadata filtering only supports document_id (RediSearch requires predeclared schema fields) while UpstashBackend and OpenSearchBackend support arbitrary multi-key filters; OpenSearchBackend has no bulk-insert path yet (CORRECTION, 2026-10-02: an earlier version of this row said the four older backends still call the deprecated datetime.utcnow(); the current 0.5.1 source contains no such call, only a comment mentioning it). More backends remain planned (MongoDB Atlas, Vespa, Turbopuffer, and others under consideration). Update 2026-10-19: 0.5.2 is a metadata-only release (project links point at the ragleap organization); no code change. |
| 4 | `ragleap-tools` | Built-in tools: search, image description, calculators, file ops | Complete v0.5.1 - 362 tests passing in CI (Python 3.10, 3.11, 3.12). Includes search_documents, search_web (BYOK providers; Tavily and Serper NOT live-verified), describe_image (BYOK vision; Gemini live-checked on 2026-10-03 and again on the v0.4.1 transport on 2026-10-09, Anthropic provider NOT live-verified) and search_github_repositories (token optional; live-checked unauthenticated on 2026-10-01 and again on the v0.4.1 transport on 2026-10-09, authenticated path NOT live-verified, mocked tests only). Code-exec and HTTP-fetch deliberately deferred. Every HTTP provider has a response-size cap and a hard total deadline (v0.4.1). v0.5.0 adds a @tool decorator (a type-annotated function becomes a Tool), a Toolkit that dispatches a model's call safely, ToolError and Tool.metadata; the generated schemas are NOT live-checked against OpenAI, Gemini or Anthropic. |
| 5 | `ragleap-integrations` | MCP client over Streamable HTTP, and (since 0.4.0) a UTCP client for `http` manuals, returning `ragleap-tools` Tool objects (curated native connectors and channel integrations are not built yet) | Live - v0.4.0 (MCP client plus, new in 0.4.0, a UTCP client for http manuals: connect_utcp() reads one manual once and offers only allowlisted http tools; published to PyPI on 2026-11-05 (its CHANGELOG heading says 2026-11-04); tested with 545 tests against fakes and a local TLS server; discovery live-checked on 2026-11-07 against Unified.to's public manual (none of the 20 tools tried could be offered: they declare auth, not supported yet), no tool call verified against a real UTCP server; 0.3.0 adds multi-tenant use (McpHub), live-checked on a mock auth server on 2026-10-26 and 2026-10-27 (separation shown from the requests sent); 0.2.0 added connect() and approval and audit governance, live-checked on 2026-10-25 against Google Cloud's Pub/Sub MCP endpoint for discovery, annotation parsing and the approval flags (tools/list only; the approve hook and the call events are tested against fake servers only); live-checked on the legacy protocol path (DeepWiki, 2026-10-05) and on the modern 2026-07-28 path for discovery only (Google Cloud MCP endpoints, 2026-10-12; re-checked with 0.1.1 on 2026-10-16: the default 1 MiB response cap now accepts a 15-tool list, and 4 of its tool schemas exceed max_schema_chars); also live-checked on the mock MCP servers of mcpplaygroundonline.com, 2026-10-17 with 0.1.1 and 2026-10-24 with the published 0.2.0 wheel: modern tools/call, bearer auth and the legacy fallback; x-mcp-header mirroring, pagination and the client's handling of a live -32022 reply are NOT live-verified) |
| 6 | `ragleap-agents` | Single-agent act-observe loop over `ragleap-tools` Tool objects, with approval gates (multi-agent crews planned) | Live - v0.5.0 - 208 tests, run in CI on 3.10/3.11/3.12; the published 0.4.0 wheel was installed fresh and checked on 3.10 and 3.12 (scripted models and a local fake server; run against Groq with three models, but the taint rule has NOT been triggered by a real model; Gemini not tried). Correction 2026-10-09: this row previously described role-based crews, which v0.1.0 does not include. Update 2026-10-12: 0.2.0 adds an OpenAI-compatible adapter; behaviour change from 0.1.0: an unparseable model reply now stops the run instead of reporting done. Update 2026-10-16: 0.3.0 changes the prompt wording by adapter mode (behaviour change); JSON mode on gpt-oss-20b stays intermittent (Groq HTTP 400 tool_use_failed) and is not fixed; the taint rule still has NOT been triggered by a real model. Update 2026-10-17: 0.4.0 (behaviour change: a run with no tools or an empty task now stops with status=stopped instead of done) adds SQLiteStateStore (one local file, standard library only, not encrypted) and an atomic resume claim (tested with four processes racing for one run; SQLite on network filesystems NOT verified); the prompt wording is unchanged and the 0.3.0 real-model results were not re-run: JSON mode stays intermittent and the taint rule still has NOT been triggered by a real model. Update 2026-10-21: 0.5.0 adds sub-agents (make_delegate_tool; children cannot pause for approval yet) and Agent.run(task, tainted=...); no behaviour change for existing code. 0.4.1 (2026-10-20) was a metadata-only release (project links, User-Agent). The published 0.5.0 wheel was installed fresh and checked on 3.10 only; CI ran 3.10/3.11/3.12. Live delegation check (Groq gpt-oss-20b, native mode, 8 runs): delegation and taint propagation worked in 8 of 8 and a send was held for approval in 3 runs, but those prompts asked for the send; in the 2 runs that only read the injected note the model proposed no send, so no real model has yet been shown proposing an injected send on its own. The child-side stop is tested with scripted models only. |
| 7 | `ragleap-flows` | Low-code orchestration + HITL checkpoints, bootstrapped from the existing n8n integration | AFTER |
| 8 | `ragleap-trace` | Tracing for RagLeap pipelines (the tracing part of the original item 8): spans, exporters and an adapter for ragleap-rag's hooks | Live - v0.1.0 |
| 8b | (name to be decided) | Hallucination detection and a full LLM-as-judge evaluation framework (Ragas/DeepEval-caliber), the other part of the original item 8 | DECISION NEEDED - this is new engineering, not extraction; nothing like the eval-framework half exists internally today. |
| ⚠️ | **Naming note** | The PyPI name `ragleap-observability` is already taken by a separate, shipped package -- infra monitoring (Prometheus/Grafana/Loki/AlertManager) for `ragleap-ops`, live at https://pypi.org/project/ragleap-observability/. The tracing part of that item shipped as `ragleap-trace`; the evaluation part (hallucination detection and LLM-as-judge) will still need a different package name when built. | -- |
| 9 | `ragleap-ops` | Docker/K8s templates, Helm charts, CI/CD, IaC | ONGOING - grows alongside every phase above, not a single release. |
| 10 | `ragleap-studio` | Visual low-code builder UI | LATER |
| 11 | `ragleap-memory` | Durable, tenant-scoped long-term memory library | Live - v0.3.0 (2026-11-09; first release v0.1.0, 2026-10-24) - 472 tests, CI on 3.10/3.11/3.12; 177 of 177 mutations killed; new in 0.3.0: vector and hybrid search over vectors from the caller's own embedder (opt-in; no provider code in the library), a per-tenant daily embedding cap, schema 3 (a 0.1.0 or 0.2.0 file is migrated in place and cannot be opened by older versions), vectors deleted with their entry and by erase(); new in 0.2.0: token budget on search, usage counters and per-tenant quotas, one file per tenant (ShardedStore), download/upload of a memory file; erase() removes the text from the database file (byte-level test). Not verified: Windows and macOS, big-endian machines, any real embedding provider (the tests use a deterministic fake one), several processes writing one file, retrieval quality (no benchmark), multilingual precision; speed measured in one run only (see the GitHub Release notes). Depends on ragleap-security. CORRECTION 2026-10-24: this row previously said an untracked scaffold directory existed; that prototype was never committed and was replaced by the released package. |
| 12 | `ragleap-intelligence` | Early-stage vision, not yet scoped - see note below | VISION / EARLY DISCUSSION ONLY |
| 14 | `ragleap-physical` | Simulation-first, observe-first safety bridge between AI agents and simulators | Live - v0.0.5 (2026-11-08) - pre-alpha, simulation only. 604 passed, 16 skipped (designed skips) with MuJoCo 4.0.0 and the MCP SDK installed (Colab, Python 3.13.18, 2026-11-07); CI on Python 3.10, 3.11 and 3.12. Not verified: Python 3.13 in CI, cross-machine repeatability, any real robot or machine, a real MTConnect agent or meter; the Hindi and Tamil README drafts are not reviewed by native speakers. Not built: MQTT, PLC or real-robot bridges. Not independently audited. AI-assisted. |
| 15 | `ragleap-security` | Small, auditable security primitives for the other libraries | Live - v0.2.0 (2026-11-07; first release v0.1.0, 2026-10-23) - 328 tests, CI on 3.10/3.11/3.12; 135 of 135 mutations killed; new in 0.2.0: Key and KeyRing, AES-256-GCM encryption with a versioned envelope (optional cryptography extra), token-bucket rate limits (in memory or SQLite), file digests and signed directory manifests. Hash-chained audit log is tamper-evident, not tamper-proof (tail truncation and a full rewrite are not detected without an external anchor). Not verified: Windows and macOS, network file systems, cryptography versions other than 42.0.0 and 50.0.2. No independent security review. |
| 16 | `ragleap-optimizer` | Measure-first layer that reduces the token use of LLM requests | Live - v0.1.0 (2026-11-05) - 156 tests, CI on 3.10/3.11/3.12; 84 of 84 mutations killed; reports per step what it changed and whether information was lost (trim_tool_output is lossy and says so); no token-saving figure has been measured. Planned (issue #1164): evaluation hardening and a rule router (0.2.0), compression and a semantic cache, off by default (0.3.0), framework adapters. Not verified: speed, real tokenizers, several processes sharing a cache. No independent security review. |

**A note on `ragleap-intelligence`:** this entry exists to hold a place
for the "AI Employee Twin" concept discussed in project chat - one
persistent AI assistant per employee, capable of autonomous action
(with optional human-in-the-loop), cross-device presence, and role
continuity across employee turnover. This is a genuinely large, mostly
unscoped vision at this stage, not a committed roadmap item with a
version target. Open questions before this becomes real scoped work:
device/data-access boundaries (office-only vs personal devices),
telephony impersonation of an employee, consent and labor-law
implications of persistent per-employee monitoring/assistance, and
local-vs-cloud model requirements for data sensitivity.

## Immediate next steps for `ragleap-graph`

Audit logging, ontology cross-validation, and cross-chunk relation
extraction have all shipped (v0.6.6, v0.9.0, v0.8.0 respectively) - see
the summary row above. Only real item remaining:

1. **Eval framework** (graph-RAG vs vector-RAG) - new engineering, needs
   domain-expert-authored labeled test cases, not something to invent
   generically.

Plus non-code items: Gemini key rotation (still open), the Layer 1/2
voice-package relationship decision, and /simple/ endpoint data
verification. See the repo's open issues for the full tracked list.

## Contributing

RagLeap's open-source layers (the ragleap-core monorepo: the standalone
app in core/ and channels/, and the pip-installable packages in
packages/) are open to external contributors. If you'd like to help:

- Check open issues on GitHub for scoped, ready-to-pick-up work - each
  one states what's needed and why, following the same
  live-verification standard the rest of the project holds itself to.
- New packages (ragleap-tools, ragleap-vectorstores,
  ragleap-integrations, and beyond) are genuinely open for design
  proposals, not just implementation - open an issue with a proposed
  API surface before a large PR, so design discussion happens before
  code review.
- The project's non-negotiable standard: every claim in code, docs, and
  release notes is either live-verified against real infrastructure, or
  explicitly labeled unverified. PRs that claim "tested" without a
  real, reproducible test are held to the same bar as everyone else's
  work here.
- See Home.md for the full package/version table and links to each
  package's own CHANGELOG.

## Layer 1 — standalone open-source app

The full RagLeap Core app (`core/`, `channels/`, `db/`, deployable with `docker compose up`). Install and usage docs live at docs.ragleap.com.

## Cloud version

A managed cloud version of RagLeap is planned. For now, RagLeap is open source only.
