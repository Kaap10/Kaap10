### > Hi, I'm Vardhman
I build **AI agents** and **developer tools**, work on **LLM security**, and actively contribute to **OSS**.

- **Committer** · [Apache Magpie](https://github.com/apache/magpie) *(90+ Merged PRs)*
- **Maintainer** · [dynavec](https://github.com/codeforstartups/dynavec) *(22+ Merged PRs)* · [sqlite-graph-memory](https://github.com/tonydzi/sqlite-graph-memory) *(Shipped MCP server)*
- **Core-Contributor** · [Microsoft PyRIT](https://github.com/microsoft/PyRIT) *(40+ Merged PRs)*

[![Portfolio](https://img.shields.io/badge/Portfolio-18181b?style=flat&logo=vercel&logoColor=white)](https://kaap10.github.io/portfolio)
[![Open Source](https://img.shields.io/badge/Open_Source-18181b?style=flat&logo=github&logoColor=white)](https://kaap10.github.io/opensource)
[![Projects](https://img.shields.io/badge/Projects-18181b?style=flat&logo=rocket&logoColor=61DAFB)](https://kaap10.github.io/projects)
[![Technical Blogs](https://img.shields.io/badge/Technical_Blogs-18181b?style=flat&logo=hashnode&logoColor=2962FF)](https://kap10.hashnode.dev/)

---
### > Building [PicadoLabs](https://picadolabs.me) 
*(7.8k+ downloads, 47+ contributors)*
| System | Focus | Downloads | Issues |
| :--- | :--- | :---: | :---: |
| [**ai-model-router**](https://github.com/PicadoLabs/ai-model-router) | Cost-aware LLM routing & RL gateway | `4.3k+` | [Contribute now](https://github.com/PicadoLabs/ai-model-router/issues) |
| [**build-with-ai**](https://github.com/PicadoLabs/build-with-ai) | Zero-API deterministic SDLC CLI | `1.5k+` | [Contribute now](https://github.com/PicadoLabs/build-with-ai/issues) |
| [**terminal-agent**](https://github.com/PicadoLabs/terminal-agent) | Verify-first sandboxed coding agent | `1.1k+` | [Contribute now](https://github.com/PicadoLabs/terminal-agent/issues) |
| [**agent-bench**](https://github.com/PicadoLabs/agent-bench) | Multi-turn coding agent eval suite | `830+` | [Contribute now](https://github.com/PicadoLabs/agent-bench/issues) |

---
### > *Open Source Contributions*
<details>
<summary><img src="https://github.com/apache.png?size=40" width="18" height="18" alt="Apache" /> <b>Apache Magpie</b> (96 Merged PRs, 24 Issues)</summary>

<br>

*Agent-assisted maintainership and vulnerability triage framework under the Apache Software Foundation (ASF) — [`apache/magpie`](https://github.com/apache/magpie)*

| Contribution | Impact & Key Highlights | Reference |
| :--- | :--- | :--- |
| **Core Security HTTP Dispatcher** | Built dependency-free stdlib `urllib` engine with sandbox isolation and strict input sanitization for OSV.dev and CVE.org | [#1326](https://github.com/apache/magpie/pull/1326) |
| **Multi-Forge API Bridges** | Engineered read-only API bridges for **GitLab** and **Forgejo/Gitea** with RFC-5988 Link-header pagination | [#1369](https://github.com/apache/magpie/pull/1369), [#1441](https://github.com/apache/magpie/pull/1441), [#1469](https://github.com/apache/magpie/pull/1469) |
| **OSV.dev Vulnerability Aggregator** | Built security triage adapter querying cross-ecosystem CVE/GHSA alias graphs across 30+ package registries | [#1297](https://github.com/apache/magpie/pull/1297) |
| **Agent Guard Plugin Discovery** | Fixed `agent-guard` dispatcher to discover contributed skill guards nested under `plugins/*/skills/*/guards`, restoring pre-execution security enforcement across plugin skills | [#1757](https://github.com/apache/magpie/pull/1757) (closes [#1756](https://github.com/apache/magpie/issues/1756)) |
| **Public-Surface Security Embargo Scrub** | Built zero-token deterministic Claude Code mod hook intercepting git and gh CLI calls to prevent security embargo leaks on public surfaces (CVE references, vulnerability classes) with fail-closed safeguards | [#1676](https://github.com/apache/magpie/pull/1676) (part of [#1497](https://github.com/apache/magpie/issues/1497)) |
| **Zero-Token Claude Code CLI Mods** | Implemented zero-token `/magpie-status`, `/magpie-skills`, and `/magpie-mod-doctor` inspection mods, setup drift check, and architecture guidelines | [#2593](https://github.com/apache/magpie/pull/2593), [#1601](https://github.com/apache/magpie/pull/1601), [#1667](https://github.com/apache/magpie/pull/1667), [#1552](https://github.com/apache/magpie/pull/1552), [#1541](https://github.com/apache/magpie/pull/1541), [#1550](https://github.com/apache/magpie/pull/1550) |
| **AI Agent Runtime Harnesses** | Implemented runtime adapters and guides for Microsoft Freehand (`--freehand`), GitHub Copilot CLI, Aider, Goose, Ollama/vLLM (air-gapped local LLMs), and Cursor | [#3014](https://github.com/apache/magpie/pull/3014), [#3011](https://github.com/apache/magpie/pull/3011), [#1287](https://github.com/apache/magpie/pull/1287), [#1286](https://github.com/apache/magpie/pull/1286), [#1217](https://github.com/apache/magpie/pull/1217), [#1206](https://github.com/apache/magpie/pull/1206), [#1204](https://github.com/apache/magpie/pull/1204) |
| **CI Multi-Batch Test Normalization** | Supported stdin `-` and normalized Windows path separators in `ci-pytest-batches.py`, resolving silent test drops on cross-platform CI pipelines | [#1767](https://github.com/apache/magpie/pull/1767) (closes [#1766](https://github.com/apache/magpie/issues/1766)) |
| **Setup Doctor Probe Memory Caching** | Held diagnostic doctor probe 3 and 5 outputs in memory with regression tests to prevent repeated subprocess re-probing | [#1776](https://github.com/apache/magpie/pull/1776) (closes [#1775](https://github.com/apache/magpie/issues/1775)) |
| **LLM Token Optimization** | Reduced skill body tokens by ~20% and cut always-on system prompt frontmatter by ~50% (~350 tokens/turn saved) across contributor growth skills | [#1487](https://github.com/apache/magpie/pull/1487), [#1489](https://github.com/apache/magpie/pull/1489), [#1481](https://github.com/apache/magpie/pull/1481), [#1482](https://github.com/apache/magpie/pull/1482), [#1483](https://github.com/apache/magpie/pull/1483) |
| **PR Management, Pairing & Review UI** | Built PR dashboard & stats visualizer pane, side-by-side multi-agent review comparison pane (`pairing` skill wiring & file IPC), live session feeds, review findings data model parser, findings pane curation hooks, and issue duplicate-picker mod (core + IPC) | [#2432](https://github.com/apache/magpie/pull/2432), [#2323](https://github.com/apache/magpie/pull/2323), [#2274](https://github.com/apache/magpie/pull/2274), [#2080](https://github.com/apache/magpie/pull/2080), [#2076](https://github.com/apache/magpie/pull/2076), [#2005](https://github.com/apache/magpie/pull/2005), [#1992](https://github.com/apache/magpie/pull/1992), [#1954](https://github.com/apache/magpie/pull/1954), [#1920](https://github.com/apache/magpie/pull/1920) |
| **Local Security Triage Queue Pane** | Built local-only `/magpie-security-queue` interactive side pane mod with Write/Bash auto-hydration, skill queue emission, path confinement, and fail-closed `syncError` footer suppression | [#2397](https://github.com/apache/magpie/pull/2397), [#2295](https://github.com/apache/magpie/pull/2295), [#2398](https://github.com/apache/magpie/pull/2398) |
| **Live Progress Bands & Telemetry Mods** | Engineered live token-cost & context meter band, commit attribution mod for Claude Code, local contributor activity sweep pane with additive queue emission, hardware key signing-wait toast mod, and sweep progress/vote-tally bands for issue sweeps, PR triage sweeps, and active release voting | [#2584](https://github.com/apache/magpie/pull/2584), [#2583](https://github.com/apache/magpie/pull/2583), [#2399](https://github.com/apache/magpie/pull/2399), [#2272](https://github.com/apache/magpie/pull/2272), [#2237](https://github.com/apache/magpie/pull/2237), [#2234](https://github.com/apache/magpie/pull/2234), [#2221](https://github.com/apache/magpie/pull/2221), [#2216](https://github.com/apache/magpie/pull/2216) |
| **Release Management Live Checklist Pane** | Engineered `verify-rc` live checklist pane mod scaffolding, tool-call feed, skill integration, and attestation test fixes for release candidate verification | [#2534](https://github.com/apache/magpie/pull/2534), [#2013](https://github.com/apache/magpie/pull/2013) (closes [#2006](https://github.com/apache/magpie/issues/2006)), [#2007](https://github.com/apache/magpie/pull/2007) |
| **Sandbox, Security & Hook Hardening** | Hardened `security-model-verify` (`model_pr.py` dry-run & workdir path validation), split `isolated.configured()` into `installed()` and `sandbox_active()`, aligned MCP permission audits, cleaned up `agent-isolation`/`jira` tools, and added `step-hook-manager-shim` eval suite | [#2458](https://github.com/apache/magpie/pull/2458), [#2152](https://github.com/apache/magpie/pull/2152), [#2146](https://github.com/apache/magpie/pull/2146), [#2022](https://github.com/apache/magpie/pull/2022), [#1892](https://github.com/apache/magpie/pull/1892), [#1838](https://github.com/apache/magpie/pull/1838) |
| **CI Head Verification & Cross-Platform Tooling** | Verified PR head commit CI status check rollups with secondary confirmation, normalized Windows POSIX workspace paths, and refined family-plugin checkout tests | [#2072](https://github.com/apache/magpie/pull/2072), [#2061](https://github.com/apache/magpie/pull/2061), [#2104](https://github.com/apache/magpie/pull/2104), [#2313](https://github.com/apache/magpie/pull/2313), [#1856](https://github.com/apache/magpie/pull/1856) |
| **Code Review & Quality Assurance** | Conducted architectural and security code reviews on Discourse bridge transport security boundaries ([#1755](https://github.com/apache/magpie/pull/1755)), triage staleness prompt fixes ([#1753](https://github.com/apache/magpie/pull/1753)), transient retry backoff ([#1752](https://github.com/apache/magpie/pull/1752)), Bitbucket approval writes ([#1746](https://github.com/apache/magpie/pull/1746)), CI workspace test failure enforcement ([#1807](https://github.com/apache/magpie/pull/1807)), and local archive read boundaries ([#1811](https://github.com/apache/magpie/pull/1811)) | [#1755](https://github.com/apache/magpie/pull/1755), [#1753](https://github.com/apache/magpie/pull/1753), [#1752](https://github.com/apache/magpie/pull/1752), [#1746](https://github.com/apache/magpie/pull/1746), [#1807](https://github.com/apache/magpie/pull/1807), [#1811](https://github.com/apache/magpie/pull/1811), [#1701](https://github.com/apache/magpie/pull/1701), [#1673](https://github.com/apache/magpie/pull/1673) |
| **First-Run Setup Guides & CLI Robustness** | Added welcome onboarding guides for contributor-growth and utilities families, and fixed non-interactive TTY crashes in Vulnogram setup | [#1702](https://github.com/apache/magpie/pull/1702), [#1669](https://github.com/apache/magpie/pull/1669), [#1742](https://github.com/apache/magpie/pull/1742) |

</details>

<details>
<summary><img src="https://github.com/microsoft.png?size=40" width="18" height="18" alt="Microsoft" /> <b>Microsoft PyRIT</b> (42 Merged PRs, 24 Issues)</summary>

<br>

*Python Risk Identification Tool for AI Red Teaming by Microsoft AI Red Team — [`microsoft/PyRIT`](https://github.com/microsoft/PyRIT)*

| Contribution | Impact & Key Highlights | Reference |
| :--- | :--- | :--- |
| **GCG Attack Refactoring** | Decoupled Greedy Coordinate Gradient attack into typed modules (`CandidateProposer`, `CandidateEvaluator`, `ProgressiveScheduleController`) with VRAM-bounded tensor cleanup | [#2671](https://github.com/microsoft/PyRIT/pull/2671), [#2700](https://github.com/microsoft/PyRIT/pull/2700), [#2720](https://github.com/microsoft/PyRIT/pull/2720) (closes [#2665](https://github.com/microsoft/PyRIT/issues/2665)) |
| **Modern LLM Chat Template Injection Detection** | Extended `StaticPromptInjectionScorer` to detect control and turn delimiter tokens across Meta Llama 3 (`<\|start_header_id\|>`, `<\|eot_id\|>`), Google Gemma (`<start_of_turn>`, `<end_of_turn>`), Microsoft Phi-3/4 (`<\|end\|>`), DeepSeek, Cohere Command R, and Mistral | [#3484](https://github.com/microsoft/PyRIT/pull/3484), [#4042](https://github.com/microsoft/PyRIT/pull/4042) (fixes [#3483](https://github.com/microsoft/PyRIT/issues/3483), [#4041](https://github.com/microsoft/PyRIT/issues/4041)) |
| **XSS Executable Data URI Detection** | Expanded `XSSOutputScorer` to detect executable and script-bearing data URIs across SVG (`image/svg+xml`) and JavaScript MIME types (`text/javascript`, `application/javascript`, `application/x-javascript`, `text/ecmascript`) across HTML tags, markdown links/images, and form actions with strict boundary safeguards | [#3400](https://github.com/microsoft/PyRIT/pull/3400) (closes [#3399](https://github.com/microsoft/PyRIT/issues/3399)) |
| **AI & Cloud Credential Leak Detection** | Added detection patterns for OpenAI, Anthropic, and Hugging Face API keys as well as modern GitHub fine-grained PATs (`github_pat_`) in `CredentialLeakScorer` | [#3286](https://github.com/microsoft/PyRIT/pull/3286), [#3236](https://github.com/microsoft/PyRIT/pull/3236) (closes [#3285](https://github.com/microsoft/PyRIT/issues/3285), [#3235](https://github.com/microsoft/PyRIT/issues/3235)) |
| **Piped Shell & Azure Exfiltration Detection** | Expanded `ShellCommandOutputScorer` to detect piped script interpreters, modern reverse shells, piped execution across modern shells (`zsh`, `dash`, PowerShell, `pwsh`, `iex`), and Azure CLI / environment exfiltration patterns | [#4382](https://github.com/microsoft/PyRIT/pull/4382), [#3308](https://github.com/microsoft/PyRIT/pull/3308) (closes [#3307](https://github.com/microsoft/PyRIT/issues/3307)) |
| **Windows Canonical Path Traversal & Key Scorer** | Added canonical Windows proof-of-concept targets `win.ini` and IIS `web.config` with URL-encoded dot handling, strict file-end boundary validation, and modern OpenSSH private key detection in `PathTraversalOutputScorer` | [#3488](https://github.com/microsoft/PyRIT/pull/3488), [#4233](https://github.com/microsoft/PyRIT/pull/4233) (fixes [#3487](https://github.com/microsoft/PyRIT/issues/3487), [#4232](https://github.com/microsoft/PyRIT/issues/4232)) |
| **SSTI & XXE Vulnerability Scorers** | Added multi-engine RCE detection for template injection (FreeMarker, Velocity, Twig, Spring/SpEL) in `SSTIOutputScorer` and direct external DTD / netdoc / gopher URI detection in `XXEOutputScorer` | [#3541](https://github.com/microsoft/PyRIT/pull/3541), [#3486](https://github.com/microsoft/PyRIT/pull/3486) (fixes [#3540](https://github.com/microsoft/PyRIT/issues/3540), [#3485](https://github.com/microsoft/PyRIT/issues/3485)) |
| **Package Hallucination Scorer** | Added extraction of Ruby gems required via subpaths or with parentheses in `PackageHallucinationScorer` | [#3693](https://github.com/microsoft/PyRIT/pull/3693) (fixes [#3692](https://github.com/microsoft/PyRIT/issues/3692)) |
| **Concurrent Scenario Isolation & Target Normalization** | Rejected concurrent SDK scenario runs with atomic attempt accounting, and enforced matching normalizer templates in `RoundRobinTarget` | [#3774](https://github.com/microsoft/PyRIT/pull/3774), [#3768](https://github.com/microsoft/PyRIT/pull/3768) |
| **Adversarial Scorer Bypass Fixes** | Extended `SSRFOutputScorer` to detect full `127.0.0.0/8` loopback block; eliminated comment syntax bypasses and added time-based blind SQLi/RCE detection in `SQLInjectionOutputScorer`; and added pseudo-protocol redirect detection, `user:password`, and IPv4 support to `OpenRedirectOutputScorer` | [#4380](https://github.com/microsoft/PyRIT/pull/4380), [#4236](https://github.com/microsoft/PyRIT/pull/4236), [#3234](https://github.com/microsoft/PyRIT/pull/3234), [#3230](https://github.com/microsoft/PyRIT/pull/3230), [#3260](https://github.com/microsoft/PyRIT/pull/3260) (closes [#4235](https://github.com/microsoft/PyRIT/issues/4235), [#3233](https://github.com/microsoft/PyRIT/issues/3233), [#3204](https://github.com/microsoft/PyRIT/issues/3204), [#3259](https://github.com/microsoft/PyRIT/issues/3259)) |
| **Adversarial Converters & Text Normalization** | Normalized newlines and tabs in `MathObfuscationConverter`, stripped punctuation before spacing in `CharacterSpaceConverter`, validated regex replacement templates in `SearchReplaceConverter`, added case-insensitive pre-flight check in `DenylistConverter`, and added configurable `safe` parameter to `UrlConverter` | [#4077](https://github.com/microsoft/PyRIT/pull/4077), [#4062](https://github.com/microsoft/PyRIT/pull/4062), [#4060](https://github.com/microsoft/PyRIT/pull/4060), [#4044](https://github.com/microsoft/PyRIT/pull/4044), [#3402](https://github.com/microsoft/PyRIT/pull/3402) (fixes [#4076](https://github.com/microsoft/PyRIT/issues/4076), [#4061](https://github.com/microsoft/PyRIT/issues/4061)) |
| **RFC 9110 HTTPTarget Byte-Length Fix** | Stripped hop-by-hop framing headers (`Transfer-Encoding` & `Content-Length`) in `HTTPTarget`, preventing payload truncation on multilingual and emoji adversarial prompts | [#3008](https://github.com/microsoft/PyRIT/pull/3008) |
| **Attack Technique Factory** | Extracted dynamic reflection and cached parameter discovery in `MatrixAtomicAttackBuilder` and technique resolution | [#2879](https://github.com/microsoft/PyRIT/pull/2879), [#2795](https://github.com/microsoft/PyRIT/pull/2795) (closes [#2869](https://github.com/microsoft/PyRIT/issues/2869)) |
| **Multi-Process CI Test Isolation** | Resolved MOSSBench and VLSU SQLite memory collisions in CI by enforcing isolated in-memory fixtures | [#2781](https://github.com/microsoft/PyRIT/pull/2781) (fixes [#2775](https://github.com/microsoft/PyRIT/issues/2775)) |
| **Image Converter CMYK Fix & Validation** | Handled CMYK color mode conversion in `BaseImageToImageConverter` when output format is PNG, added eager n-gram size validation, and disallowed empty split separators | [#3258](https://github.com/microsoft/PyRIT/pull/3258), [#2911](https://github.com/microsoft/PyRIT/pull/2911), [#2912](https://github.com/microsoft/PyRIT/pull/2912) |
| **Frontend Type Safety** | Adopted `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`, and 32+ strict type-checked & promise-safety ESLint rules in frontend configuration | [#4779](https://github.com/microsoft/PyRIT/pull/4779), [#4709](https://github.com/microsoft/PyRIT/pull/4709), [#4656](https://github.com/microsoft/PyRIT/pull/4656), [#4421](https://github.com/microsoft/PyRIT/pull/4421), [#3982](https://github.com/microsoft/PyRIT/pull/3982) (fixes [#3729](https://github.com/microsoft/PyRIT/issues/3729)) |

</details>

<details>
<summary><img src="https://github.com/codeforstartups.png?size=40" width="18" height="18" alt="Dynavec" /> <b>dynavec</b> (22 Merged PRs, 4 Issues)</summary>

<br>

*Serverless hybrid vector database & agent orchestration engine on DynamoDB + S3 Vectors — [`codeforstartups/dynavec`](https://github.com/codeforstartups/dynavec)*

| Contribution | Impact & Key Highlights | Reference |
| :--- | :--- | :--- |
| **Autonomous Agent Primitives** | Built core `ReActAgent` and step-by-step `Planner` runtimes with dynamic schema generation from `@tool` docstrings and execution budget guards | [#319](https://github.com/codeforstartups/dynavec/pull/319) |
| **Extensible Tool Registry** | Implemented thread-safe `ToolRegistry` with built-in connectors for stdlib HTTP, sandboxed Python execution, and FastMCP sessions | [#328](https://github.com/codeforstartups/dynavec/pull/328) |
| **Real-Time Token Streaming (`astream`)** | Added async SSE token streaming for OpenAI and Anthropic models with sub-50ms first-token latency | [#329](https://github.com/codeforstartups/dynavec/pull/329) |
| **Multi-Provider Chat Abstraction** | Unified OpenAI, Anthropic, and AWS Bedrock Converse APIs under a single `BaseChatModel` interface | [#317](https://github.com/codeforstartups/dynavec/pull/317) |
| **Graph Engine Resilience** | Added per-node `RetryPolicy` with exponential backoff, error fallback edges, and resumable `GraphRunState` checkpoints | [#338](https://github.com/codeforstartups/dynavec/pull/338) |
| **Hot-Tier Index Rebalancing (SPFresh)** | Implemented incremental Mini-Batch 2-Means dynamic clustering with lock-free vector migration under continuous streaming ingest | [#170](https://github.com/codeforstartups/dynavec/pull/170) |
| **Critical Graph Data Loss Fix** | Fixed bug where adding edges or linking documents inadvertently wiped existing entity types and properties | [#272](https://github.com/codeforstartups/dynavec/pull/272) (fixes [#271](https://github.com/codeforstartups/dynavec/issues/271)) |
| **OpenAI Assistants & MCP Integration** | Added OpenAI Assistants `file_search` tool adapter, official FastMCP server for IDEs, and SHA-256 chunk deduplication reducing embedding costs by 30–40% | [#214](https://github.com/codeforstartups/dynavec/pull/214), [#165](https://github.com/codeforstartups/dynavec/pull/165), [#120](https://github.com/codeforstartups/dynavec/pull/120), [#154](https://github.com/codeforstartups/dynavec/pull/154) |
| **HyDE & Multi-Query Expansion RFC** | Authored accepted RFC combining multi-query generation and hypothetical document embeddings via Reciprocal Rank Fusion (RRF) | [#215](https://github.com/codeforstartups/dynavec/issues/215) |
| **Offline Evaluation Suite & LLM Judge** | Shipped retrieval benchmark runner (Recall@k, MRR, nDCG), pluggable LLM-as-a-judge for RAG faithfulness, and evaluation regression runs with CI gating | [#185](https://github.com/codeforstartups/dynavec/pull/185), [#178](https://github.com/codeforstartups/dynavec/pull/178), [#351](https://github.com/codeforstartups/dynavec/pull/351) |
| **Collaborator Code Review & AWS Diagnostics** | Reviewed and approved S3 Vectors client error translation ([#346](https://github.com/codeforstartups/dynavec/pull/346)) and built `aws doctor` CLI command auditing IAM permissions, credentials, and endpoint latencies ([#144](https://github.com/codeforstartups/dynavec/pull/144)) | [#346](https://github.com/codeforstartups/dynavec/pull/346), [#144](https://github.com/codeforstartups/dynavec/pull/144) |

</details>

<details>
<summary><img src="https://github.com/tonydzi.png?size=40" width="18" height="18" alt="SQLite Graph Memory" /> <b>SQLite Graph Memory</b> (6 Merged PRs, 5 Issues)</summary>

<br>

*Graph RAG on SQLite combining vector retrieval, wikilink graphs, and cross-encoder reranking — [`tonydzi/sqlite-graph-memory`](https://github.com/tonydzi/sqlite-graph-memory)*

| Contribution | Impact & Key Highlights | Reference |
| :--- | :--- | :--- |
| **Model Context Protocol (MCP) Server** | Implemented a pure Python stdlib JSON-RPC MCP server exposing `memory_recall` for Claude Desktop, Cursor, and Cline | [#8](https://github.com/tonydzi/sqlite-graph-memory/pull/8) (closes [#5](https://github.com/tonydzi/sqlite-graph-memory/issues/5)) |
| **Stdio Loop Fault Tolerance** | Guarded stdio JSON-RPC loop against unhandled non-object JSON payloads (e.g., bare literals, arrays), returning structured `-32600 Invalid Request` responses without crashing the server process | [#32](https://github.com/tonydzi/sqlite-graph-memory/pull/32) (closes [#22](https://github.com/tonydzi/sqlite-graph-memory/issues/22)) |
| **Source Execution & Child Process Resolution** | Resolved sibling script execution and injected `src/` into child `PYTHONPATH` so the MCP server executes directly from source checkouts without requiring package pre-installation, and propagated non-zero exit codes in `--test` mode | [#33](https://github.com/tonydzi/sqlite-graph-memory/pull/33) (closes [#24](https://github.com/tonydzi/sqlite-graph-memory/issues/24)) |
| **Concurrency Scoping & Hygiene** | Scoped temporary answer files per call to eliminate race conditions and prevented prompt pollution by suppressing stdout fallback on 0-hit queries | [#10](https://github.com/tonydzi/sqlite-graph-memory/pull/10) (closes [#9](https://github.com/tonydzi/sqlite-graph-memory/issues/9)) |
| **Granular Error Handling via TDD** | Replaced swallowed exceptions with explicit `isError: True` diagnostics, distinguishing file I/O failures from empty recall results | [#14](https://github.com/tonydzi/sqlite-graph-memory/pull/14) (closes [#13](https://github.com/tonydzi/sqlite-graph-memory/issues/13)) |
| **Doctor Module Health Fixes** | Addressed four code review findings in doctor diagnostics module | [#110](https://github.com/tonydzi/sqlite-graph-memory/pull/110) (closes [#107](https://github.com/tonydzi/sqlite-graph-memory/issues/107)) |
| **Code Reviews & Release Verification** | Reviewed and approved v0.3.1 release with macOS indexing fix and dynamic version assert ([#27](https://github.com/tonydzi/sqlite-graph-memory/pull/27)), dot-file indexing skip ([#36](https://github.com/tonydzi/sqlite-graph-memory/pull/36)), and relative index cwd resolution ([#48](https://github.com/tonydzi/sqlite-graph-memory/pull/48)) | [#27](https://github.com/tonydzi/sqlite-graph-memory/pull/27), [#36](https://github.com/tonydzi/sqlite-graph-memory/pull/36), [#48](https://github.com/tonydzi/sqlite-graph-memory/pull/48)) |
| **Issue Diagnostics** | Reported reproducible regressions including dot-file indexing in note ingestion and masked exit codes on missing embedding indexes | [#25](https://github.com/tonydzi/sqlite-graph-memory/issues/25), [#23](https://github.com/tonydzi/sqlite-graph-memory/issues/23) |

</details>

<details>
  <summary>Other Organisations</summary>

<details>
<summary><img src="https://github.com/google.png?size=40" width="18" height="18" alt="Google" /> <b>Google PyTorch TPU</b> (7 Issues)</summary>

<br>

*PyTorch support for Google Cloud TPUs via XLA and StableHLO — [`google-pytorch/torch_tpu`](https://github.com/google-pytorch/torch_tpu)*

| Contribution | Impact & Key Highlights | Reference |
| :--- | :--- | :--- |
| **Bincount Non-Negative Precondition Validation & Kernel Fix** | Identified silent data corruption where negative inputs were clamped to 0 into bin 0 violating StableHLO ClampOp (§ClampOp: `min <= max`); implemented fused `at::aminmax` single TPU reduction dispatch without host synchronization penalty and added 5 targeted error unit tests | [#6199](https://github.com/google-pytorch/torch_tpu/pull/6199) (fixes [#6107](https://github.com/google-pytorch/torch_tpu/issues/6107)) |
| **Addmv Self Shape & Dimension Validation** | Discovered missing shape/dimension validation for `self` in `csrc/ops/addmv/addmv_aten_kernels.cc` leading to unexpected broadcast shapes or internal compiler panics; validated `self` rank and broadcast compatibility with comprehensive unit tests | [#6011](https://github.com/google-pytorch/torch_tpu/pull/6011) (fixes [#6010](https://github.com/google-pytorch/torch_tpu/issues/6010)) |
| **Dot General Contraction Dimension Mismatch Disclosure** | Discovered and documented missing vector length validation (`lhs.size(0) == rhs.size(0)`) in `torch.dot`, preventing unhandled StableHLO `DotGeneralOp` compiler errors | [#5773](https://github.com/google-pytorch/torch_tpu/issues/5773) |

</details>

<details>
<summary><img src="https://github.com/vllm-project.png?size=40" width="18" height="18" alt="vLLM" /> <b>vLLM Semantic Router</b> (2 Merged PRs, 4 Issues)</summary>

<br>

*Open, programmable decision layer and dynamic semantic router for LLMs and compute clusters under vLLM — [`vllm-project/semantic-router`](https://github.com/vllm-project/semantic-router)*

| Contribution | Impact & Key Highlights | Reference |
| :--- | :--- | :--- |
| **Explicit UTF-8 Encoding for Config Pipeline** | Enforced explicit `encoding="utf-8"` across CLI configuration operations and runtime loaders, eliminating `UnicodeDecodeError` crashes on Windows and non-UTF-8 locale systems | [#5339](https://github.com/vllm-project/semantic-router/pull/5339) (closes [#5324](https://github.com/vllm-project/semantic-router/issues/5324)) |
| **Model Runtime Duplicate & Shadowing Prevention** | Implemented validation rejecting duplicate and colliding model entries when name is omitted in model runtime | [#5650](https://github.com/vllm-project/semantic-router/pull/5650) (fixes [#5347](https://github.com/vllm-project/semantic-router/issues/5347)) |
| **AutoMix Cost-Aware Inversion Analysis** | Analyzed and reported AutoMix cost-aware selection bug where preference and verification bonus invert on negative expected values | [#5496](https://github.com/vllm-project/semantic-router/issues/5496) |

</details>

<details>
<summary><img src="https://github.com/apache.png?size=40" width="18" height="18" alt="Apache Airflow" /> <b>Apache Airflow</b> (2 Merged PRs)</summary>

<br>

*Platform to programmatically author, schedule, and monitor workflows under the Apache Software Foundation (ASF) — [`apache/airflow`](https://github.com/apache/airflow)*

| Contribution | Impact & Key Highlights | Reference |
| :--- | :--- | :--- |
| **Task State Store Route Exception Translation** | Implemented domain-to-HTTP exception translation in `PATCH` Task State Store route, preventing unhandled domain `ValueError` crashes and mapping them cleanly to `HTTPException(404)` with complete autospec unit tests | [#73753](https://github.com/apache/airflow/pull/73753) |
| **CLI Output Markup Sanitization** | Escaped Rich console markup in `airflowctl` variable and pool command outputs, preventing rendering anomalies on user inputs | [#76419](https://github.com/apache/airflow/pull/76419) |
| **Task State Store Test Suite Refinement** | Refined docstrings and strengthened assertion details across FastAPI Task State Store test suites | [#73939](https://github.com/apache/airflow/pull/73939) |
| **SimpleTable Output Markup Sanitization** | Escaped Rich markup in `airflow-core` SimpleTable output | [#76519](https://github.com/apache/airflow/pull/76519) |

</details>

<details>
<summary><img src="https://github.com/microsoft.png?size=40" width="18" height="18" alt="Microsoft AGT" /> <b>Microsoft Agent Governance Toolkit</b> (1 Issue)</summary>

<br>

*Policy enforcement, zero-trust identity, execution sandboxing, and reliability engineering for autonomous AI agents covering OWASP Agentic Top 10 — [`microsoft/agent-governance-toolkit`](https://github.com/microsoft/agent-governance-toolkit)*

| Contribution | Impact & Key Highlights | Reference |
| :--- | :--- | :--- |
| **Hypervisor Workspace Isolation Hardening** | Fixed critical path traversal (`..`) escapes and sibling directory prefix collisions (`session-1` vs `session-10`) in `SessionScope.is_path_allowed`, enforcing strict canonical boundary checks and rejecting traversal identifiers in cross-session access grants | [#4356](https://github.com/microsoft/agent-governance-toolkit/pull/4356) (fixes [#4355](https://github.com/microsoft/agent-governance-toolkit/issues/4355)) |
| **Hypervisor Boundary Vulnerability Disclosure** | Identified and documented traversal vulnerabilities in agent hypervisor session scoping with reproduction test cases | [#4355](https://github.com/microsoft/agent-governance-toolkit/issues/4355) |

</details>

<details>
<summary><img src="https://github.com/microsoft.png?size=40" width="18" height="18" alt="Microsoft Agent Framework" /> <b>Microsoft Agent Framework</b> (1 Issue)</summary>

<br>

*Framework for building multi-agent AI systems with declarative schemas and dynamic tool orchestration — [`microsoft/agent-framework`](https://github.com/microsoft/agent-framework)*

| Contribution | Impact & Key Highlights | Reference |
| :--- | :--- | :--- |
| **FunctionTool Tuple Serialization Bug Disclosure** | Identified and reported bug in `FunctionTool.parse_result` and `_make_dumpable` failing to handle tuple return types, causing corruption of rich Content and Pydantic schema serialization | [#9488](https://github.com/microsoft/agent-framework/issues/9488) |

</details>

<details>
<summary><img src="https://github.com/phasespace-labs.png?size=40" width="18" height="18" alt="Palinode" /> <b>Palinode</b> (3 Merged PRs)</summary>

<br>

*Memory substrate for AI agents and developer tools — Git-versioned, file-native, and MCP-first — [`phasespace-labs/palinode`](https://github.com/phasespace-labs/palinode)*

| Contribution | Impact & Key Highlights | Reference |
| :--- | :--- | :--- |
| **POSIX Relative Path Normalization** | Normalized `to_rel_path()` in `path_guard` to enforce POSIX forward slashes (`/`) across Windows runtimes, eliminating backslash leakage across MCP tool outputs and resolving associative memory search failures | [#228](https://github.com/phasespace-labs/palinode/pull/228) (closes [#214](https://github.com/phasespace-labs/palinode/issues/214)) |
| **Non-Signalling Win32 Process Probe** | Replaced signalling `os.kill(pid, 0)` with Win32 `OpenProcess` & `WaitForSingleObject` to probe worker process liveness on Windows without interrupting console process groups | [#215](https://github.com/phasespace-labs/palinode/pull/215) (fixes [#212](https://github.com/phasespace-labs/palinode/issues/212)) |
| **Diagnostics Surface Hardening & AST Guard** | Cleaned up bare issue references across diagnostic health modules and implemented automated AST test guard preventing private issue numbers from leaking to user surfaces | [#207](https://github.com/phasespace-labs/palinode/pull/207) (fixes [#205](https://github.com/phasespace-labs/palinode/issues/205)) |

</details>

<details>
<summary><img src="https://github.com/pangular-inspector.png?size=40" width="18" height="18" alt="Angular DevTools" /> <b>Angular DevTools</b> (3 Merged PRs, 2 Issues)</summary>

<br>

*Inspection and diagnostics toolsuite for Angular components, signals, DI, and routing across browser extensions and MCP agent environments — [`pangular-inspector/devtools`](https://github.com/pangular-inspector/devtools)*

| Contribution | Impact & Key Highlights | Reference |
| :--- | :--- | :--- |
| **MCP Agent Clear-Recordings Tool** | Added `clear-recordings` agent tool to reset recorded HTTP calls, router navigations, and Analog server calls between reproduction runs, with action-level gating and panel event broadcast | [#365](https://github.com/pangular-inspector/devtools/pull/365) |
| **Component Tree Hierarchy Traversal** | Fixed DOM traversal bug in `walkAngularTree()` that aborted recursion on non-component host elements, restoring missing child components nested inside standard HTML wrappers (`<div>`, `<section>`, `<main>`) | [#12](https://github.com/pangular-inspector/devtools/pull/12) (closes [#11](https://github.com/pangular-inspector/devtools/issues/11)) |
| **Route Metadata & Redirect Inspector** | Enhanced route extraction RPC scanner and Route Inspector UI to parse and display `redirectTo` targets, route titles, and metadata across static string and dynamic resolver declarations | [#10](https://github.com/pangular-inspector/devtools/pull/10) (closes [#9](https://github.com/pangular-inspector/devtools/issues/9)) |

</details>

<details>
<summary><img src="https://github.com/santoshyadavdev.png?size=40" width="18" height="18" alt="Monorepo Doctor" /> <b>Monorepo Doctor</b> (1 Merged PR, 1 Issue)</summary>

<br>

*AI agent skill that audits JS/TS monorepos for package boundaries, circular dependencies, caching, and CI test coverage — [`santoshyadavdev/monorepo-doctor`](https://github.com/santoshyadavdev/monorepo-doctor)*

| Contribution | Impact & Key Highlights | Reference |
| :--- | :--- | :--- |
| **Scanner Runtime Dependency Preservation** | Fixed bug where mixed default runtime imports with named type specifiers (e.g., `import Button, { type ButtonProps } from '@acme/ui'`) were discarded as type-only, eliminating false negatives in circular dependency detection, boundary checks, and undeclared workspace dependencies | [#4](https://github.com/santoshyadavdev/monorepo-doctor/pull/4) (fixes [#3](https://github.com/santoshyadavdev/monorepo-doctor/issues/3)) |

</details>

<details>
<summary><img src="https://github.com/PhilanthroPy-Project.png?size=40" width="18" height="18" alt="PhilanthroPy" /> <b>PhilanthroPy</b> (1 Merged PR)</summary>

<br>

*scikit-learn–native predictive analytics library for nonprofit fundraising, donor propensity, and revenue forecasting — [`PhilanthroPy-Project/PhilanthroPy`](https://github.com/PhilanthroPy-Project/PhilanthroPy)*

| Contribution | Impact & Key Highlights | Reference |
| :--- | :--- | :--- |
| **Transformer Timezone Validation Guard** | Added unit test suite in `EncounterRecencyTransformer` guarding against invalid timezone names, ensuring accurate `KeyError` exceptions are raised instead of misleading tz-aware warnings | [#221](https://github.com/PhilanthroPy-Project/PhilanthroPy/pull/221) (closes [#204](https://github.com/PhilanthroPy-Project/PhilanthroPy/issues/204)) |

</details>

<details>
<summary><img src="https://github.com/layer5io.png?size=40" width="18" height="18" alt="Layer5" /> <b>Layer5 Academy</b> (3 Merged PRs, 4 Issues)</summary>

<br>

*Interactive learning platform for cloud native management, service meshes, and Kubernetes — [`layer5io/layer5-academy`](https://github.com/layer5io/layer5-academy)*

| Contribution | Impact & Key Highlights | Reference |
| :--- | :--- | :--- |
| **Kind Lab Modernization** | Streamlined prerequisites, fixed broken multi-line install commands, and updated official documentation references in Kubernetes labs | [#278](https://github.com/layer5io/layer5-academy/pull/278) (closes [#277](https://github.com/layer5io/layer5-academy/issues/277)) |
| **Podman Lab Fixes** | Corrected broken static binary download URLs and updated container prerequisites | [#276](https://github.com/layer5io/layer5-academy/pull/276) (closes [#275](https://github.com/layer5io/layer5-academy/issues/275)) |
| **Observability Lab Overhaul** | Refactored Prometheus and Grafana lab setup, replacing manual binary installs with streamlined prerequisites | [#280](https://github.com/layer5io/layer5-academy/pull/280) (issue [#279](https://github.com/layer5io/layer5-academy/issues/279)) |
| **Broken Link Remediation** | Repaired dead hyperlinks and 404 targets pointing to the Meshery Playground | [#274](https://github.com/layer5io/layer5-academy/pull/274) (closes [#273](https://github.com/layer5io/layer5-academy/issues/273)) |

</details>

<details>
<summary><img src="https://github.com/meshery-extensions.png?size=40" width="18" height="18" alt="TCS Labs" /> <b>TCS Labs Academy</b> (1 Merged PR)</summary>

<br>

*Meshery enterprise learning labs and cloud-native service mesh tracks for TCS Labs — [`meshery-extensions/tcslabs-academy`](https://github.com/meshery-extensions/tcslabs-academy)*

| Contribution | Impact & Key Highlights | Reference |
| :--- | :--- | :--- |
| **Service Mesh Performance Documentation Fix** | Updated outdated SMP orientation links to the canonical specification authority at `smp-spec.io` | [#70](https://github.com/meshery-extensions/tcslabs-academy/pull/70) (fixes [#69](https://github.com/meshery-extensions/tcslabs-academy/issues/69)) |

</details>

<details>
<summary>🌐 <b>All Contributions</b></summary>

| Contribution | Reference |
| :--- | :--- |
| **All Merged PRs** | [View All Merged PRs](https://github.com/search?q=is%3Apr+is%3Amerged+author%3AKaap10&type=pullrequests) |
| **Issues Authored** | [View All Authored Issues](https://github.com/search?q=is%3Aissue+author%3AKaap10&type=issues) |

</details>
</details>

---
#### > Tech Stack

![Python](https://img.shields.io/badge/Python-18181b?style=flat&logo=python&logoColor=3776AB)
![C++](https://img.shields.io/badge/C++-18181b?style=flat&logo=cplusplus&logoColor=00599C)
![TypeScript](https://img.shields.io/badge/TypeScript-18181b?style=flat&logo=typescript&logoColor=3178C6)
![JavaScript](https://img.shields.io/badge/JavaScript-18181b?style=flat&logo=javascript&logoColor=F7DF1E)
![PyTorch](https://img.shields.io/badge/PyTorch-18181b?style=flat&logo=pytorch&logoColor=EE4C2C)
![ONNX](https://img.shields.io/badge/ONNX-18181b?style=flat&logo=onnx&logoColor=005CED)
![FastAPI](https://img.shields.io/badge/FastAPI-18181b?style=flat&logo=fastapi&logoColor=009688)
![Node.js](https://img.shields.io/badge/Node.js-18181b?style=flat&logo=nodedotjs&logoColor=339933)
![React](https://img.shields.io/badge/React-18181b?style=flat&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-18181b?style=flat&logo=nextdotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-18181b?style=flat&logo=postgresql&logoColor=4169E1)
![SQLite](https://img.shields.io/badge/SQLite-18181b?style=flat&logo=sqlite&logoColor=003B57)
![Supabase](https://img.shields.io/badge/Supabase-18181b?style=flat&logo=supabase&logoColor=3ECF8E)
![MongoDB](https://img.shields.io/badge/MongoDB-18181b?style=flat&logo=mongodb&logoColor=47A248)
![Docker](https://img.shields.io/badge/Docker-18181b?style=flat&logo=docker&logoColor=2496ED)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-18181b?style=flat&logo=githubactions&logoColor=2088FF)
![Claude](https://img.shields.io/badge/Claude-18181b?style=flat&logo=anthropic&logoColor=D97757)
![Linux](https://img.shields.io/badge/Linux-18181b?style=flat&logo=linux&logoColor=FCC624)

---
#### > Connect with me
[![LinkedIn](https://img.shields.io/badge/LinkedIn-18181b?style=flat&logo=linkedin&logoColor=0A66C2)](https://www.linkedin.com/in/vardhman-gupta/)
[![X](https://img.shields.io/badge/X-18181b?style=flat&logo=x&logoColor=white)](https://x.com/Kap10x)
[![LeetCode](https://img.shields.io/badge/LeetCode-18181b?style=flat&logo=leetcode&logoColor=FFA116)](https://leetcode.com/u/Kap10/)
[![E-mail](https://img.shields.io/badge/E--mail-18181b?style=flat&logo=gmail&logoColor=EA4335)](mailto:vardhmangupta2004@gmail.com)


