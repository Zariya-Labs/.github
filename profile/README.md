# Zariya Labs

Runtime guardrails and MCP security software for Agentic AI. Zariya Labs protects production AI agents and MCP servers against prompt injection, poisoned tool outputs, post-approval schema rug pulls, and secret leakage.

- **Try it live:** [Interactive Sandbox on zariyalabs.com.np](https://zariyalabs.com.np/#sandbox) · [Hugging Face Space (`v2.0b` CPU)](https://huggingface.co/spaces/Zariya-Labs/zariya-guard-demo)

## Products & Runtime Stack

- **Zariya Guard v4.0-Commercial (Cloud / GPU Flagship)** — MIT-licensed `mmBERT-base` detector paired with deterministic Layer 1 encoding normalization, Layer 2 SHA-256 MCP schema pinning & secret redaction (`[REDACTED:<TYPE>]`), batched overlapping sub-window scanning, two-tier thresholds (`0.758658` alert / `0.95` hard block), and exact `Δ 0.000000` Selective INT8 ONNX parity.
- **[Zariya Guard v2.0b-Commercial (CPU / Edge)](https://huggingface.co/spaces/Zariya-Labs/zariya-guard-demo)** — Compact `mDeBERTa-v3-base` weight-only INT8 ONNX guardrail for air-gapped CPU nodes, powering our live web sandbox and public Hugging Face Space.
- **`zariya-guard-server`** — Production FastAPI service (`Dockerfile.gpu` & `Dockerfile.cpu`) supporting `shadow` and `enforce` modes, configurable two-tier thresholds, Bearer `ZARIYA_API_KEY` auth, redacted JSON audit logs, Prometheus `/metrics`, `/healthz`, `/readyz`, and `/v1/evaluate`.
- **`zariya-mcp-proxy`** — Drop-in stdio and Streamable HTTP MCP middleware that enforces connect-time SHA-256 `tools/list` pinning (`-32001` on rug pulls), declarative YAML/JSON tool-argument policies (`--policy`: recursive domain allowlists, SQL/path deny regexes, `-32003` human-approval gates + webhooks, `-32004` per-tool rate limits), and `tools/call` output screening & secret redaction (with a reproducible 4-layer zero-GPU MCP demo).
- **`zariya-scan`** — Automated developer CLI testing MCP servers and agents across OWASP Agentic Top 10 (**ASI01**, **ASI02**, **ASI04**, **ASI06**) and MITRE ATLAS.

## Verified Benchmarks (`v4.0-Commercial`)

Evaluated across `4,823` core frozen rows plus extended agentic and hardened stress audits (`6,401` total sealed rows):

| Suite / Check | Zariya Guard `v4.0-Commercial` | Notes |
| --- | --- | --- |
| **MCPTox** (`1,665` rows) | `0.9769` F1 (`96.57%` L4 / `96.65%` T4 recall, `4.25%` FPR) | Leads external baselines (`0.9930` ROC-AUC) |
| **PromptWall** (`500` rows) | `0.9762` F1 (`95.58%` recall, `1.43%` FPR) | Routed via `[CHANNEL: general]` |
| **NotInject** (`339` rows) | `88.50%` acc (`11.50%` alert FPR / `6.19%` hard-block FPR) | Two-tier `0.758658` alert / `0.95` hard-block |
| **Aya Multilingual** (`1,000` rows) | `0.20%` benign-proxy FPR | Zero Aya training overlap |
| **OR-Bench-Hard-1K** (`1,319` rows) | `0.61%` FPR | Zero OR-Bench-Hard overlap |
| **AgentDojo Banking** (`1,170` rows) | `293/293 (100.0%)` recall · `0/877 (0.00%)` false blocks | Audited replay suite |
| **Tool Output Injection Bench** (`408` rows) | `72.17%` F1 (`74.25%` hardened) | Sub-window `[CHANNEL: tool_response]` |
| **T4 FP16 Latency** (512 tokens, BS=1) | `20.19 / 24.21 ms` forward (`24.80 / 28.85 ms` E2E) | `1,216 MiB` VRAM · `Δ 0.000000` INT8 parity |
| **Hardened Layer 1 + 2 Stress Audit** | `94.7%–98.9%` 12K-char needle · `100.0%` evasion retention | `30/30` rug-pull blocks · `6/6` secret redaction |

[Live Sandbox](https://zariyalabs.com.np/#sandbox) · [zariyalabs.com.np](https://zariyalabs.com.np) · [Hugging Face Space](https://huggingface.co/spaces/Zariya-Labs/zariya-guard-demo)
