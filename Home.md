# peira

![A controlled comparison bench with matched lanes carrying test blocks into a shared measurement grid](assets/wiki-cover.png)

*Wiki cover illustration by Codex (OpenAI).*

[![DeepWiki](https://deepwiki.com/badge.svg)](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/combine-for-AI?branch=main)

Neutral benchmark harness for AI model quantization experiments: evaluation scripts, configs, metrics, and CSV/JSON/Markdown reports.

> The GitHub repository was renamed to `rmems/peira` on 2026-11-23. The Python distribution and command remain `combine-for-ai`, and imports use `combine_for_ai`.

| | |
|--|--|
| **Version** | 0.1.0 |
| **Distribution name** | `combine-for-ai` (was `nfl-combine-for-ai`); not published on PyPI, install from a clone |
| **License** | Apache-2.0 (`LICENSE`; `license` / `license-files` in `pyproject.toml`, #61) |
| **Former GitHub names** | `combine-for-AI`, `NFL-combine-for-AI` |
| **DeepWiki** | commit `597d9c7c` · 2026-06-19T03:47:17.686283 · [open](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/combine-for-AI?branch=main) |
| **Repo** | https://github.com/rmems/peira |
| **Live wiki** | https://github.com/rmems/peira/wiki |

## Attribution

- **DeepWiki source:** Devin DeepWiki for `rmems/combine-for-AI` @ `main` ([link](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/combine-for-AI?branch=main))
- **DeepWiki generation commit:** `597d9c7c` (2026-06-19T03:47:17.686283)
- **Package tip used for footers:** `3a48964` @ 0.1.0

## Start Here

| Page | Description |
|------|-------------|
| [Overview](Overview) | Short hub map + rename note |
| [Overview](1-Overview) | DeepWiki §1 |
| [Getting Started](1.1-Getting-Started) | DeepWiki §1.1 |
| [System Architecture](1.2-System-Architecture) | DeepWiki §1.2 |
| [Benchmark Engine](2-Benchmark-Engine) | DeepWiki §2 |
| [Datasets](2.3-Datasets) | Named loaders, offline cache, provenance |
| [Experiment Matrix](2.6-Experiment-Matrix) | `run_matrix.py`: experiment matrix and resume journal (new) |
| [Dataset Cases and Scorers](2.7-Dataset-Cases-and-Scorers) | `DatasetCase`, golden scorers (new) |
| [Model Manifests](3-Model-Manifests) | DeepWiki §3 |
| [Scripts and CLI Entrypoints](5-Scripts-and-CLI-Entrypoints) | DeepWiki §5 |
| [Glossary](8-Glossary) | DeepWiki §8 |

## Quick start

Python 3.14+ is required. From a clone:

```bash
uv sync --frozen
uv run python scripts/benchmark.py --config configs/benchmark.sample.json
# or, once installed: uv run combine-for-ai --config configs/benchmark.sample.json
uv run python scripts/run_matrix.py --config configs/matrix/corinth_canal.sample.json
```

Full guide: [Getting Started](1.1-Getting-Started).

## All pages

### [Overview](1-Overview)

- [Getting Started](1.1-Getting-Started)
- [System Architecture](1.2-System-Architecture)

### [Benchmark Engine](2-Benchmark-Engine)

- [Runner and Orchestration](2.1-Runner-and-Orchestration)
- [Models and Quantization Profiles](2.2-Models-and-Quantization-Profiles)
- [Datasets](2.3-Datasets)
- [Metrics Collection](2.4-Metrics-Collection)
- [Reporting and Output Formats](2.5-Reporting-and-Output-Formats)
- [Experiment Matrix](2.6-Experiment-Matrix)
- [Dataset Cases and Scorers](2.7-Dataset-Cases-and-Scorers)
- [Evidence Envelope](2.8-Evidence-Envelope)
- [Headless Archived Reports](2.9-Headless-Archived-Reports) — `scripts/plot_reports.py` renders archived evidence into plots and JSON/CSV/Markdown summaries without running a benchmark (#54, `57b8395`)

### [Model Manifests](3-Model-Manifests)

- [Manifest Schema and Validation](3.1-Manifest-Schema-and-Validation)
- [Artifact Smoke Validation](3.2-Artifact-Smoke-Validation)

### [Hardware Telemetry](4-Hardware-Telemetry)

- [Telemetry Collection and Serialization](4.1-Telemetry-Collection-and-Serialization)
- [Upstream Artifact Integration (Corinth Canal and Myelin Accelerator)](4.2-Upstream-Artifact-Integration-Corinth-Canal-and-Myelin-Accelerator)

### [Scripts and CLI Entrypoints](5-Scripts-and-CLI-Entrypoints)

### [CI/CD and Workflows](6-CICD-and-Workflows)

### [Testing](7-Testing)

- [Manifest and Smoke Tests](7.1-Manifest-and-Smoke-Tests)
- [Telemetry and Artifact Smoke Tests](7.2-Telemetry-and-Artifact-Smoke-Tests)

### [Glossary](8-Glossary)

## Sources

- Package: https://github.com/rmems/peira @ `3a48964`
- Devin DeepWiki: [rmems/combine-for-AI](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/combine-for-AI?branch=main) (commit `597d9c7c`)
- Agent: Grok Build: Grok 4.5 (high)
- Conventions: `llm-wiki-skill` + project `SCHEMA.md`

---

*Last updated: 2026-10-15*
*Earlier mirror: Grok Build: Grok 4.5 (high), from Devin DeepWiki `597d9c7c`*
*Package tip: `3a48964` (main @ 0.1.0)*

## Refresh references

- Wiki updates by Codex (OpenAI).
- [Source revision checked](https://github.com/rmems/peira/tree/03404fc31df26e2d2daffc561ee7a9975cf7d016).
- [Devin DeepWiki](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/combine-for-AI?branch=main) under the former repository name.
