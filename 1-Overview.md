<!-- DeepWiki source=rmems/combine-for-AI branch=main locale=en commit=597d9c7c generated_at=2026-06-19T03:47:17.686283 -->

# Overview

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/rmems/peira/blob/main/README.md)
- [docs/ARCHITECTURE.md](https://github.com/rmems/peira/blob/main/docs/ARCHITECTURE.md)
- [pyproject.toml](https://github.com/rmems/peira/blob/main/pyproject.toml)

</details>

The `peira` project is a neutral benchmark harness designed for AI model quantization experiments. It provides a standardized environment to evaluate model performance, hardware efficiency, and neuromorphic metrics across various quantization formats and hardware backends.

The project acts as the evaluation layer for the broader ecosystem, consuming model manifests and producing structured telemetry and performance reports.

## Purpose and Scope

The primary goal of `peira` is to provide a "neutral ground" for benchmarking. It decouples the evaluation logic from the specific implementation of quantization kernels or model-specific recipes.

### Key Design Principles

*   **Neutral Harness**: The system owns the evaluation scripts, benchmark configurations, and metric collection, but does not own the quantization kernels themselves [README.md](https://github.com/rmems/peira/blob/main/README.md).
*   **Separation of Concerns**: By distinguishing between the harness and the model-specific logic, the codebase remains backend-agnostic.
*   **Manifest-Driven Execution**: Integration with `magere-brug` allows the harness to ingest `ModelManifest` objects to determine which artifacts to benchmark and how to route them [docs/ARCHITECTURE.md](https://github.com/rmems/peira/blob/main/docs/ARCHITECTURE.md).
*   **Hardware Telemetry**: Deep integration with hardware monitoring (via `pynvml`) ensures that performance data is enriched with system-level metrics like VRAM usage, power consumption, and temperature [docs/ARCHITECTURE.md](https://github.com/rmems/peira/blob/main/docs/ARCHITECTURE.md).

### High-Level System Flow

The following diagram illustrates the transition from a model manifest to a finalized benchmark report, bridging the gap between configuration files and code execution.

**Figure 1: Manifest-to-Report Pipeline**

```mermaid
graph TD
    subgraph "Natural Language Space"
        A["Model Manifest (JSON)"]
        B["Benchmark Config"]
    end

    subgraph "Code Entity Space"
        A --> C["manifest.py:load_manifest()"]
        C --> D["artifact_smoke.py:run_artifact_smoke()"]
        B --> E["runner.py:run_benchmarks()"]
        E --> F["telemetry.py:collect_telemetry_snapshot()"]
        E --> G["metrics.py:MetricsAccumulator"]
        
        F --> H["runner.py:write_reports()"]
        G --> H
    end

    subgraph "Output Space"
        H --> I["reports/json/*.json"]
        H --> J["reports/csv/*.csv"]
    end
```
Sources: [docs/ARCHITECTURE.md](https://github.com/rmems/peira/blob/main/docs/ARCHITECTURE.md), [docs/ARCHITECTURE.md](https://github.com/rmems/peira/blob/main/docs/ARCHITECTURE.md), [README.md](https://github.com/rmems/peira/blob/main/README.md)

## Project Structure and Layout

The codebase is organized into functional packages that separate the core library logic from execution scripts and configuration data.

| Directory | Purpose | Key Entities |
| :--- | :--- | :--- |
| `src/combine_for_ai/` | Core library logic | `manifest.py`, `goz_import.py`, `matrix.py`, `matrix_runner.py`, `compare.py`, `jsonio.py`, `environment.py` |
| `benchmarks/` | Benchmarking engine | `runner.py`, `telemetry.py`, `metrics.py`, `datasets.py` + `dataset_*.py`, per-family loader packages, `cases.py`, `scorers.py`, `journal.py`, `matrix*.py`, `corinth_canal*.py` |
| `scripts/` | CLI entrypoints | `benchmark.py`, `run_matrix.py`, `compare_runs.py`, `run_artifact_smoke.py`, `import_goz_experiment.py` |
| `configs/` | JSON/YAML/TOML manifests and configs | `benchmark.sample.json`, `matrix.sample.json`, `matrix/corinth_canal.sample.{json,toml}`, `datasets/*.sample.jsonl`, `manifests/*` |
| `reports/` | Output directory | `json/`, `csv/`, `telemetry/` |

**Figure 2: Component Relationship Map**

```mermaid
graph LR
    subgraph "External Integration"
        MB["magere-brug Manifests"]
        CC["corinth-canal (SAAQ)"]
        MA["myelin-accelerator"]
    end

    subgraph "peira Harness"
        direction TB
        subgraph "benchmarks/ Package"
            TR["runner.py"]
            TM["telemetry.py"]
            MT["metrics.py"]
        end
        
        subgraph "src/ Package"
            MF["manifest.py"]
        end
    end

    MB --> MF
    MF --> AS["artifact_smoke.py"]
    CC --> TM
    MA --> TM
    TR --> TM
    TR --> MT
```
Sources: [docs/ARCHITECTURE.md](https://github.com/rmems/peira/blob/main/docs/ARCHITECTURE.md), [README.md](https://github.com/rmems/peira/blob/main/README.md)

## Navigation

This wiki is structured to guide you from initial setup to deep technical understanding of the subsystems.

### [Getting Started](1.1-Getting-Started)
Step-by-step guide for new contributors. Covers cloning the repository, installing dependencies using `uv`, and running the initial smoke benchmarks to verify the environment.
For details, see [Getting Started](1.1-Getting-Started).

### [System Architecture](1.2-System-Architecture)
A detailed walkthrough of the overall system design. This covers the configuration-to-report pipeline, ownership boundaries between the harness and external backends, and the relationship between the `benchmarks/` and `src/` packages.
For details, see [System Architecture](1.2-System-Architecture).

### Additional Modules
*   **Benchmark Engine**: Detailed documentation on `runner.py`, `models.py`, and the `MetricsAccumulator`.
*   **Model Manifests**: Reference for the Pydantic schemas in `manifest.py` and the dispatch logic.
*   **Hardware Telemetry**: Deep dive into `telemetry.py` and the integration with `pynvml` and upstream artifacts.
*   **Datasets, cases and scorers**: [Datasets](2.3-Datasets), [Dataset Cases and Scorers](2.7-Dataset-Cases-and-Scorers).
*   **Experiment Matrix**: [Experiment Matrix](2.6-Experiment-Matrix) — `scripts/run_matrix.py` (two engines) and `scripts/compare_runs.py`.
*   **CI/CD**: Documentation on GitHub Actions workflows for manifest ingestion and smoke testing.
*   **grok-ozempic Import**: `scripts/import_goz_experiment.py` + `src/combine_for_ai/goz_import.py` import upstream experiment JSON into combine rows — see [Scripts and CLI Entrypoints](5-Scripts-and-CLI-Entrypoints).
*   **Technical Debt Register**: [`docs/TECH_DEBT.md`](https://github.com/rmems/peira/blob/main/docs/TECH_DEBT.md) is a ranked, evidence-first inventory of confirmed defects and follow-ups (statuses: open / in review / done). Every entry was reproduced, not inferred.

---

*Last updated: 2026-10-15*
*Sources: package tip `3a48964` (main @ 0.1.0). Earlier page body mirrored from Devin DeepWiki (`597d9c7c`); statements re-checked against the code at `3a48964` where the code changed.*
*Former names: repo `NFL-combine-for-AI` → `rmems/combine-for-AI`; package `nfl-combine-for-ai` → `combine-for-ai` (module `nfl_combine_for_ai` → `combine_for_ai`)*

## Repository and package names

The GitHub repository is now `rmems/peira`. The Python distribution and command remain `combine-for-ai`, and Python imports still use `combine_for_ai`. Use the repository name in GitHub links and the Python names in command lines and code.

[Repository README](https://github.com/rmems/peira/blob/03404fc31df26e2d2daffc561ee7a9975cf7d016/README.md) | [Python project metadata](https://github.com/rmems/peira/blob/03404fc31df26e2d2daffc561ee7a9975cf7d016/pyproject.toml)
