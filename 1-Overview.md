<!-- DeepWiki source=rmems/combine-for-AI branch=main locale=en commit=597d9c7c generated_at=2026-06-19T03:47:17.686283 -->
<!-- Mirrored into GitHub wiki by Grok Build: Grok 4.5 (high); Devin DeepWiki https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/combine-for-AI?branch=main -->

# Overview

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/rmems/combine-for-AI/blob/main/README.md)
- [docs/ARCHITECTURE.md](https://github.com/rmems/combine-for-AI/blob/main/docs/ARCHITECTURE.md)
- [pyproject.toml](https://github.com/rmems/combine-for-AI/blob/main/pyproject.toml)

</details>



The `combine-for-AI` project is a neutral benchmark harness designed for AI model quantization experiments. It provides a standardized environment to evaluate model performance, hardware efficiency, and neuromorphic metrics across various quantization formats and hardware backends.

The project acts as the evaluation layer for the broader ecosystem, consuming model manifests and producing structured telemetry and performance reports.

## Purpose and Scope

The primary goal of `combine-for-AI` is to provide a "neutral ground" for benchmarking. It decouples the evaluation logic from the specific implementation of quantization kernels or model-specific recipes.

### Key Design Principles

*   **Neutral Harness**: The system owns the evaluation scripts, benchmark configurations, and metric collection, but does not own the quantization kernels themselves [README.md:5-13](https://github.com/rmems/combine-for-AI/blob/main/README.md).
*   **Separation of Concerns**: By distinguishing between the harness and the model-specific logic, the codebase remains backend-agnostic.
*   **Manifest-Driven Execution**: Integration with `magere-brug` allows the harness to ingest `ModelManifest` objects to determine which artifacts to benchmark and how to route them [docs/ARCHITECTURE.md:5-31](https://github.com/rmems/combine-for-AI/blob/main/docs/ARCHITECTURE.md).
*   **Hardware Telemetry**: Deep integration with hardware monitoring (via `pynvml`) ensures that performance data is enriched with system-level metrics like VRAM usage, power consumption, and temperature [docs/ARCHITECTURE.md:52-62](https://github.com/rmems/combine-for-AI/blob/main/docs/ARCHITECTURE.md).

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
        C --> D["manifest.py:dispatch_artifact()"]
        B --> E["runner.py:run_benchmarks()"]
        
        D -- "Routing Tag" --> E
        E --> F["telemetry.py:collect_telemetry_snapshot()"]
        E --> G["metrics.py:MetricsAccumulator"]
        
        F --> H["reporting.py:write_reports()"]
        G --> H
    end

    subgraph "Output Space"
        H --> I["reports/json/*.json"]
        H --> J["reports/csv/*.csv"]
    end
```
Sources: [docs/ARCHITECTURE.md:5-31](https://github.com/rmems/combine-for-AI/blob/main/docs/ARCHITECTURE.md), [docs/ARCHITECTURE.md:52-62](https://github.com/rmems/combine-for-AI/blob/main/docs/ARCHITECTURE.md), [README.md:5-13](https://github.com/rmems/combine-for-AI/blob/main/README.md)

## Project Structure and Layout

The codebase is organized into functional packages that separate the core library logic from execution scripts and configuration data.

| Directory | Purpose | Key Entities |
| :--- | :--- | :--- |
| `src/combine_for_ai/` | Core library logic | `manifest.py`, `goz_import.py` |
| `benchmarks/` | Benchmarking engine | `runner.py`, `telemetry.py`, `metrics.py`, `jsonio.py` |
| `scripts/` | CLI entrypoints | `benchmark.py`, `run_artifact_smoke.py`, `import_goz_experiment.py` |
| `configs/` | JSON/YAML manifests and configs | `benchmark.sample.json`, `manifests/*.json`, `manifests/*.yaml` |
| `reports/` | Output directory | `json/`, `csv/`, `telemetry/` |

**Figure 2: Component Relationship Map**

```mermaid
graph LR
    subgraph "External Integration"
        MB["magere-brug Manifests"]
        CC["corinth-canal (SAAQ)"]
        MA["myelin-accelerator"]
    end

    subgraph "combine-for-AI Harness"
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
    MF --> TR
    CC --> TM
    MA --> TM
    TR --> TM
    TR --> MT
```
Sources: [docs/ARCHITECTURE.md:1-88](https://github.com/rmems/combine-for-AI/blob/main/docs/ARCHITECTURE.md), [README.md:5-9](https://github.com/rmems/combine-for-AI/blob/main/README.md)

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
*   **CI/CD**: Documentation on GitHub Actions workflows for manifest ingestion and smoke testing.
*   **grok-ozempic Import**: `scripts/import_goz_experiment.py` + `src/combine_for_ai/goz_import.py` import upstream experiment JSON into combine rows — see [Scripts and CLI Entrypoints](5-Scripts-and-CLI-Entrypoints).
*   **Technical Debt Register**: [`docs/TECH_DEBT.md`](https://github.com/rmems/combine-for-AI/blob/main/docs/TECH_DEBT.md) is a ranked, evidence-first inventory of confirmed defects and follow-ups (statuses: open / in review / done). Every entry was reproduced, not inferred.

---

*Last updated: 2026-09-16*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: package tip `c17c2e0` (main @ 0.1.0); Devin DeepWiki (`597d9c7c`, generated 2026-06-19T03:47:17.686283) — [DeepWiki page](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/combine-for-AI?branch=main)*
*Former names: repo `NFL-combine-for-AI` → `rmems/combine-for-AI`; package `nfl-combine-for-ai` → `combine-for-ai` (module `nfl_combine_for_ai` → `combine_for_ai`)*
