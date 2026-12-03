# Zariya Labs

Runtime guardrails and MCP security software for Agentic AI. Zariya Labs builds tools to help protect production AI agents and MCP servers from prompt injection, poisoned tool outputs, and unexpected tool-schema changes.

## Products

- **[Zariya Guard Multilingual v1.4-Commercial](https://huggingface.co/spaces/Zariya-Labs/zariya-guard-demo)** — A self-hosted, multilingual runtime guardrail combining input sanitization, MCP schema pinning, and an ONNX classifier.
- **[`zariya-scan`](https://github.com/Zariya-Labs/zariya-scan)** — A developer CLI for testing MCP servers for schema mutations, indirect prompt injection, and unsafe tool-call policies.

## Benchmark results

Reported evaluation results for Zariya Guard Multilingual v1.4-Commercial:

| Benchmark | Result |
| --- | --- |
| MCPTox | 51.14% recall; 0.57% benign FPR |
| PromptWall | 86.36% encoded; 0.00% benign FPR |
| NotInject | 94.69% accuracy |
| Aya | 0.60% overall; 0.00% Hindi benign-proxy FPR |
| OR-Bench-Hard-1K | 0.00% FPR |

[Live demo](https://huggingface.co/spaces/Zariya-Labs/zariya-guard-demo) · [zariyalabs.com.np](https://zariyalabs.com.np)
