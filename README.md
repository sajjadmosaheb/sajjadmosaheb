# Sajjad Mosaheb

**AI Engineer** working on **LLM systems, local inference optimization, enterprise RAG, and applied machine learning**.

I build production AI systems end-to-end — from statistical modeling and data pipelines to FastAPI backends, MCP integrations, and Dockerized deployments. My academic background combines a **B.Sc. in Statistics** and an **M.Sc. in Computer Science (Artificial Intelligence)**.

---

### Selected Projects

#### [llamacpp-autotune](https://github.com/sajjadmosaheb/llamacpp-autotune) (`v0.2.1`)
Zero-dependency, hardware-aware benchmarking and configuration optimization toolkit for local `llama.cpp` GGUF inference — distributed with prebuilt cross-platform standalone binaries (Windows portable zip with PE metadata, Linux x64, macOS arm64) and SLSA/Sigstore build provenance attestations.
- Native GGUF metadata parser, smart layered model discovery (LM Studio configs + fast drive scan), and automatic standalone `llama.cpp` + CUDA runtime downloader
- Automated VRAM-headroom fit search, MoE expert-cache sweeps (`--moe-cache-mib`), speculative decoding (`draft-mtp`, `ngram-mod`), and PLE CPU offloading
- Measured **+28.3% generation throughput** on RTX 5060 Ti 16 GB (`Qwen4-35B-A3B Q4_K_M`, 32K context: `61.5 → 78.9 tok/s`, up to `89.8 tok/s` with PLE offload)
- 3-run median/stdev final validation, reproducible per-model server launchers, 120+ GPU-free unit tests, and multi-OS GitHub Actions CI

#### [persian-rag-eval](https://github.com/sajjadmosaheb/persian-rag-eval)
Modular Persian RAG pipeline and reproducible IR evaluation benchmark supporting both 100% local inference (`llama.cpp`, `Ollama`, `vLLM`, `BAAI/bge-m3`) and OpenAI-compatible APIs for embeddings and generation.
- Persian normalization (`ي/ك → ی/ک`, digits, diacritics, ZWNJ), conservative stemming, and sentence-aware chunking
- Okapi BM25, portable Dense JSON / ChromaDB vector store, Hybrid RRF, and pluggable reranking
- Grounded inline citations, prompt-injection isolation, abstention, and thread-safe per-session memory
- Reproducible IR benchmark reporting `Recall@1/3/5`, `MRR@5`, `nDCG@5`, and `p50/p95` latency

#### [opencode-boost](https://github.com/sajjadmosaheb/opencode-boost) (`v1.2.0`)
Zero-dependency, cross-platform OpenCode V2 harness upgrader bringing proven multi-agent workflows, curated open-source skills, and safe config management to any OS.
- Curated bundle of **174 open-source `SKILL.md` skills** (MIT / Apache-2.0 / BSD — including 5 first-party MIT skills for Office, PDF, and paper decomposition), **5 specialized subagents** (`advisor`, `coordinator`, `forecaster`, `verifier`, `worker-cheap`), **7 slash commands**, Modus V2 theme, and read-only shell safety defaults
- Safe JSONC parser & deep-merge engine (never touches `providers`, `model`, or `$schema`), path-safe timestamped backups & `--rollback`, and native `.sh` / `.bat` / `.ps1` installers
- Verified with 32 unit, hygiene & end-to-end CLI tests across Ubuntu, macOS, and Windows GitHub Actions CI

#### [MatchLens](https://github.com/sajjadmosaheb/matchlens-app) · [Live App](https://matchlens.sajjadmosaheb.ir)
Production football analytics and real-time post-match verification platform (Web/PWA & signed Android APK).
- xG-blended Dixon-Coles goal modeling (`ρ = -0.10`, 90-day time decay, league strength normalization) and Negative Binomial count models across 53 full- and half-match indicators
- Dual-source telemetry cross-verification (`FotMob × SofaScore/Opta`), real-time post-match reconciliation, and Single-Flight request coalescing
- Built with FastAPI, Async SQLAlchemy, PostgreSQL, React, TypeScript, Docker, and Nginx

#### [Key o Koja](https://sajjadmosaheb.ir/apps/keyokoja)
Multi-modal urban rendezvous optimizer for Tehran combining Metro, BRT networks, and driving-time routing with dynamic candidate hub generation.

---

### Engineering Focus
- **LLM Systems & Tooling:** Enterprise RAG, MCP (Model Context Protocol) tool servers, local open-weights LLM evaluation
- **Inference & Performance:** `llama.cpp`, `vLLM`, GGUF quantization, VRAM-constrained GPU optimization
- **Applied ML & Statistics:** Probabilistic forecasting, ticket triage & routing systems, model evaluation & reproducibility
- **Backend & Production Systems:** Python, FastAPI, PostgreSQL, Redis, Docker, GitHub Actions

### Teaching
Data Science & KNIME Instructor at System Group Training Institute — designed a 52-hour curriculum and delivered 60 instructional hours across two cohorts of [*Introductory Data Science with KNIME Analytics Platform*](https://education.systemgroup.net/courses/data-science-with-knime-analytics-platform/).

### Links
[Website](https://sajjadmosaheb.ir) · [LinkedIn](https://www.linkedin.com/in/sajjadmosaheb/) · [MatchLens](https://matchlens.sajjadmosaheb.ir)
