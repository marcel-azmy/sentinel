# Sentinel 🛡️

**A privacy-first, local-first AI agent that investigates production incidents.**

> **Status:** 🔨 Under construction. The design is done; the redaction layer, five investigation tools and the first synthetic incident are implemented and tested. The agent loop is next.

## The problem

When production breaks, engineers lose precious time reading logs, checking
recent deploys, and searching old runbooks. Sending logs to cloud LLMs is often
not allowed because they contain customer data and secrets.

## The idea

Sentinel is designed to run **fully locally** (target: an 8 GB RAM laptop).
Given an incident description, it searches logs and metrics, correlates them with
recent changes, retrieves similar past incidents, ranks root-cause hypotheses
with evidence, and drafts a postmortem.

## Tech stack

| Component | Choice |
|---|---|
| LLM | Qwen3 4B via **Ollama** (comparison: Qwen2.5 7B) |
| Agent framework | **LlamaIndex** (`FunctionAgent`) |
| Embeddings | bge-small-en (Hugging Face, run locally) |
| Vector store | Chroma (planned, for runbook search) |
| Benchmark only | Groq (synthetic data only, never real logs) |
| Development | Local Git Bash and Google Colab |
| UI | Streamlit or Gradio (planned) |

> **Where things run:** development and benchmarks use Google Colab with
> **synthetic data only**. The target deployment is fully local. The
> "fits in 8 GB RAM" claim will be verified on a real 8 GB laptop before
> it is stated as a result.

## Tools (all read-only)

| Tool | Purpose | Status |
|---|---|---|
| `search_logs` | Search logs by keyword, service, time window | ✅ Implemented |
| `summarize_log_patterns` | Cluster repeated errors | ✅ Implemented |
| `get_recent_changes` | Deploys, configs, feature flags | ✅ Implemented |
| `get_metrics` | Metric series with anomaly flags | ✅ Implemented |
| `check_dependencies` | Upstream and downstream services | ✅ Implemented |
| `search_runbooks` | RAG over runbooks and past postmortems | ⏳ Planned |
| `write_postmortem` | Generate the final report | ⏳ Planned |

Full input/output specs: [docs/tools.md](docs/tools.md)

## Guardrails

- Read-only access to all data sources
- Secret and PII redaction on every tool output before the LLM sees it
  (emails, IPs, tokens, API keys), covered by unit tests
- Logs are treated as data, never as instructions
- Every claim must cite tool evidence
- Hard cap on tool calls per investigation

System prompt: [docs/system_prompt.md](docs/system_prompt.md)

## Synthetic scenarios

Evaluation uses synthetic incidents with a known root cause and deliberate
red herrings. Each scenario has a `ground_truth.json` that is **never shown to
the agent**; it is only used to score answers.

| Scenario | Root cause | Red herring |
|---|---|---|
| `bad_deploy` | DB pool size cut from 50 to 5 by a config change | Unrelated SMTP warning |

More scenarios (memory leak, expired certificate, failing dependency) are planned.

## Quick start

Tools and tests run without an LLM:

```bash
git clone https://github.com/YOUR-USERNAME/sentinel.git
cd sentinel
python -m venv .venv
source .venv/Scripts/activate    # Windows Git Bash (Linux/Mac: .venv/bin/activate)
pip install pytest pandas
pytest -q
```

## Project structure

```text
sentinel/
├── README.md
├── pytest.ini
├── requirements.txt
├── docs/
│   ├── system_prompt.md
│   └── tools.md
├── data/
│   └── scenarios/
│       └── bad_deploy/
├── src/
│   ├── redact.py         # redaction guardrail
│   └── tools.py          # read-only investigation tools
└── tests/
    ├── test_redact.py
    └── test_tools.py
```

## Roadmap

- [x] Use case, model choice, tools, system prompt
- [x] First synthetic scenario (`bad_deploy`)
- [x] Redaction layer and five read-only tools, with tests
- [ ] Agent loop with LlamaIndex and Ollama tool-calling
- [ ] RAG over runbooks
- [ ] More synthetic scenarios
- [ ] Evaluation: Qwen3 4B vs Qwen2.5 7B vs Groq (accuracy, tool calls, latency)
- [ ] Demo UI and video

## Known limitations

- Anomaly detection is a simple threshold against an early-window baseline.
  If the window starts mid-incident, the baseline is already degraded.
- Redaction is pattern-based and errs on the side of over-redacting.
- All data is synthetic; behavior on messy real-world logs is untested.

## License

MIT
EOF