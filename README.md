# Sentinel 🛡️

**A privacy-first, local AI agent that investigates production incidents.**

> **Status:** 🚧 Planning phase. The design is done, implementation is coming.

## The problem

When production breaks, engineers lose precious time reading logs, checking
recent deploys, and searching old runbooks. Sending logs to cloud LLMs is often
not allowed because they contain customer data and secrets.

## The idea

Sentinel runs **fully locally** (target: an 8 GB RAM laptop). Given an incident
description, it searches logs and metrics, correlates them with recent changes,
retrieves similar past incidents, ranks root-cause hypotheses with evidence,
and drafts a postmortem.

## Tech stack (planned)

| Component | Choice |
|---|---|
| LLM | Qwen3 4B via **Ollama** (fallback: Qwen2.5 7B) |
| Embeddings | bge-small-en (Hugging Face, run locally) |
| Benchmark only | Groq (synthetic data only, never real logs) |
| UI | Streamlit or Gradio |

## Tools (all read-only)

| Tool | Purpose |
|---|---|
| `search_logs` | Search logs by keyword, service, time window |
| `summarize_log_patterns` | Cluster repeated errors |
| `get_recent_changes` | Deploys, configs, feature flags |
| `get_metrics` | CPU, memory, latency series with anomalies |
| `search_runbooks` | RAG over runbooks and past postmortems |
| `check_dependencies` | Upstream and downstream services |
| `write_postmortem` | Generate the final report |

Full input/output specs: [docs/tools.md](docs/tools.md)

## Guardrails

- Read-only access to all data sources
- Secret and PII redaction before the LLM sees any tool output
- Logs are treated as data, never as instructions
- Every claim must cite tool evidence

System prompt: [docs/system_prompt.md](docs/system_prompt.md)

## Project structure

```text
sentinel/
├── README.md
├── .gitignore
├── docs/
│   ├── system_prompt.md
│   └── tools.md
├── data/        # synthetic incident scenarios (coming)
└── src/         # agent code (coming)
```


## Roadmap

- [x] Use case, model choice, tools, system prompt
- [ ] Synthetic incident scenarios
- [ ] Core agent loop with Ollama tool-calling
- [ ] RAG over runbooks
- [ ] Evaluation: Qwen3 4B vs Qwen2.5 7B vs Groq
- [ ] Demo UI and video

## License

MIT