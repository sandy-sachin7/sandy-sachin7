# Santhosh

**Software Engineer at Optum — Backend, Systems & Forward-Deployed Engineering** (Bengaluru, India).

I work on distributed systems and storage infrastructure, data infrastructure and database internals, agentic AI infrastructure and MCP, and developer tooling.

## Current work

At Optum (since August 2025), my work spans three overlapping areas:

- Enterprise backend systems and microservices built with Python, Go, FastAPI, PostgreSQL, OpenSearch, AWS, Azure, Docker, and Kubernetes.
- Agentic AI systems for real-world claims workflows, covering MCP tool integration, agentic orchestration, and tool-driven execution.
- Forward-deployed engineering across application, infrastructure, and integration boundaries, including internal developer tooling for AI-assisted workflows.

I also volunteered as an Alumni Governor during an Optum onboarding bootcamp, mentoring about 80 new hires over three weeks and helping design technical labs and a capstone.

## Flagship projects

### [DeltaLens](https://github.com/sandy-sachin7/deltalens)
Read-only Delta Lake transaction-log analyzer written in Rust for inspecting, diffing, tracing, and CI-gating tables directly from `_delta_log/` without Spark or a JVM. Handles NDJSON commits, classic and V2 Parquet checkpoints, sidecars, Deletion Vectors, Column Mapping, Liquid Clustering, and schema evolution across local disk, S3, GCS, and Azure.

### [Shard](https://github.com/sandy-sachin7/shard)
Local-first, content-addressed version control for machine learning artifacts written in Rust, with Python bindings (`shard-py`). Uses FastCDC content-defined chunking (with legacy `rabin` alias), BLAKE3 hashing, Merkle integrity checks, Ed25519 signed commits, AES-GCM encryption, a CRC32 write-ahead log with crash-atomic checkout, and libp2p peer-to-peer synchronization.

### [Contextd](https://github.com/sandy-sachin7/contextd)
Local semantic code-search and context daemon in Rust for AI coding agents. Combines Tree-sitter AST-aware chunking, local ONNX Runtime embeddings, SQLite WAL with `sqlite-vec` vector search and FTS5 full-text search, Reciprocal Rank Fusion with recency-aware retrieval, and an MCP stdio server.

## Selected open-source contributions

### Merged

- `zellij-org/zellij` ([PR #5978](https://github.com/zellij-org/zellij/pull/5978), merged Nov 27, 2026): Fixed stale floating-pane pin indicator rendering after toggling or setting pinned state and added `MockScreen` regression tests.
- `BerriAI/litellm` ([PR #53813](https://github.com/BerriAI/litellm/pull/53813), merged Nov 25, 2026): Added `svg_usage` cost accounting for Responses image-generation tool calls, including usage parsing, model resolution, and tests.
- `BerriAI/litellm` ([PR #53815](https://github.com/BerriAI/litellm/pull/53815), merged Nov 25, 2026): Fixed `image_edit` markup handling to send markup as a multipart file part and added validation and regression tests.

### Ongoing upstream work

- `apache/arrow-rs` ([PR #12418](https://github.com/apache/arrow-rs/pull/12418), open PR): Detaches `Bytes` buffers stored in Parquet column and page min/max statistics to avoid retaining larger backing allocations.
- `galaxy-io/filament` ([Issue #852](https://github.com/galaxy-io/filament/issues/852), [design proposal](https://github.com/galaxy-io/filament/issues/852#issuecomment-7310954861), awaiting maintainer feedback): Investigated Arrow batch memory growth during PostgreSQL CDC catch-up on wide rows and shared a local remediation prototype (schema-aware Arrow buffer reservation, null-inclusive physical byte accounting, 32 MiB fallback batch cap, decoupled Iceberg batch sizing, `benchstat` benchmarks, and regression tests) before opening a PR.

## Earlier experience

- LAM Research, AI Research Intern: Worked on supply-chain demand forecasting and capacity planning using Graph Neural Networks, Temporal Knowledge Graphs, and Azure Cosmos DB.

## Technologies and interests

- Languages: Rust, Python, Go, SQL.
- Systems and data: Storage engines, transaction logs, Arrow, Parquet, Delta Lake, PostgreSQL, SQLite, OpenSearch, libp2p.
- Infrastructure and AI tooling: Docker, Kubernetes, AWS, Azure, MCP, ONNX Runtime, Tree-sitter.

## Links

- Website: [santhoshsachin.github.io](https://santhoshsachin.github.io)
- LinkedIn: [linkedin.com/in/santhosh-sachin](https://www.linkedin.com/in/santhosh-sachin/)
