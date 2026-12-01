# Santhosh Sachin

Backend and systems engineer at Optum, based in Bengaluru. I build data infrastructure, storage tooling, and distributed systems in Rust, Go, and Python.

## Selected projects

- [deltalens](https://github.com/sandy-sachin7/deltalens) - Read-only Rust analyzer for Delta Lake `_delta_log/` metadata (NDJSON commits, V2 Parquet checkpoints, sidecars, Deletion Vectors, Column Mapping) across local disk, S3, GCS, and Azure. Parses 50,000-file tables in ~111 ms / 89 MB RAM; verified with `cargo-fuzz` and Criterion benchmarks.
- [pgnative](https://github.com/sandy-sachin7/pgnative) - Native PostgreSQL desktop client in Rust (`egui` + `tokio-postgres`) using server-side `DECLARE`/`FETCH` portals, real `CancelRequest` handling, binary OID decoding, bounded backpressured row streaming, and `testcontainers` integration tests.
- [shard](https://github.com/sandy-sachin7/shard) - Local-first content-addressed version control for ML artifacts using FastCDC/Rabin chunking, Blake3 hashing, AES-GCM encryption, Ed25519 signed commits, a CRC32 write-ahead log with crash-atomic checkout, and libp2p peer sync.
- [contextd](https://github.com/sandy-sachin7/contextd) - Local semantic code search daemon combining Tree-sitter AST chunking, ONNX Runtime embeddings, SQLite WAL + `sqlite-vec` + FTS5 hybrid RRF retrieval, and an MCP (`2025-11-25`) stdio server.

## Background

- Backend Software Engineer at Optum (Python, FastAPI, PostgreSQL, OpenSearch, AWS, Azure, Docker, Kubernetes).
- Previously AI Research Intern at LAM Research (temporal knowledge graphs, GNNs for supply-chain demand forecasting, Cosmos DB).
- Open-source contributions across `zellij-org/zellij`, `BerriAI/litellm`, and `galaxy-io/filament`.

## Links

- Writing and benchmarks: [sandy-sachin7.github.io](https://sandy-sachin7.github.io)
- LinkedIn: [linkedin.com/in/santhosh-sachin](https://www.linkedin.com/in/santhosh-sachin/)
