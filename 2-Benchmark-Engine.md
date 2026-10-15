<!-- DeepWiki source=rmems/combine-for-AI branch=main locale=en commit=597d9c7c generated_at=2026-06-19T03:47:17.686283 -->
<!-- Mirrored into GitHub wiki by Grok Build: Grok 4.5 (high); Devin DeepWiki https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/combine-for-AI?branch=main -->

# Benchmark Engine

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [benchmarks/cli.py](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/cli.py)
- [benchmarks/runner.py](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/runner.py)

</details>



The Benchmark Engine is the core subsystem of the `combine-for-AI` repository. It provides a structured harness for evaluating Large Language Models (LLMs) across various quantization profiles and datasets. The engine is designed to be a "neutral harness," focusing on the orchestration of runs, collection of hardware and software telemetry, and the persistence of standardized metrics.

### System Overview

The engine operates as a pipeline that transforms a benchmark configuration into a set of structured reports. It handles the lifecycle of a benchmark run, including:
1.  **Environment Capture**: Recording Git metadata, host hardware specs, and OS details.
2.  **Model/Dataset Loading**: Resolving model adapters and dataset records via extensible registries.
3.  **Execution Loop**: Iterating through quantization profiles and datasets with deterministic seeding.
4.  **Metric Accumulation**: Collecting accuracy, perplexity, and performance telemetry during inference.
5.  **Reporting**: Exporting results to multiple formats (JSON, CSV) for downstream analysis.

### Core Architecture

The following diagram illustrates the relationship between the primary code entities and the execution flow:

**Benchmark Execution Flow**
```mermaid
graph TD
    subgraph "Orchestration [benchmarks/runner.py]"
        RUN["run_benchmarks()"]
        META["build_metadata()"]
        DATA_LOAD["load_datasets()"]
    end

    subgraph "Registry Logic"
        MOD_REG["benchmarks.models.default_quantization_registry()"]
        DS_REG["benchmarks.datasets.default_dataset_registry()"]
    end

    subgraph "Execution Loop"
        LOOP_Q["Quantization Loop"]
        LOOP_D["Dataset Loop"]
        ACC["benchmarks.metrics.MetricsAccumulator"]
    end

    subgraph "Persistence [benchmarks/reporting.py]"
        W_JSON["write_json()"]
        W_CSV["write_csv()"]
    end

    RUN --> META
    RUN --> DATA_LOAD
    DATA_LOAD -- "Uses" --> DS_REG
    RUN --> MOD_REG
    RUN --> LOOP_Q
    LOOP_Q --> LOOP_D
    LOOP_D --> ACC
    ACC -- "MetricsSummary" --> RUN
    RUN --> W_JSON
    RUN --> W_CSV
```
**Sources:** [benchmarks/runner.py](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/runner.py), [benchmarks/runner.py](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/runner.py), [benchmarks/runner.py](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/runner.py)

### Component Summaries

#### Runner and Orchestration
The `run_benchmarks()` function in `benchmarks/runner.py` is the primary entry point. It manages the `RunMetadata` (git commit, host info) and orchestrates the nested loops that evaluate every combination of requested quantization profiles and datasets. It ensures reproducibility by using `scoped_seed` for RNG determinism.
For details, see [Runner and Orchestration](2.1-Runner-and-Orchestration).

**Sources:** [benchmarks/runner.py](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/runner.py), [benchmarks/runner.py](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/runner.py)

#### Models and Quantization Profiles
Models are accessed through adapters built by the `build_model_adapter()` factory. The system supports various `QuantizationProfile` definitions (e.g., AWQ, GPTQ, GGUF) stored in a `QuantizationRegistry`. This allows the harness to simulate or interact with different precision levels consistently.
For details, see [Models and Quantization Profiles](2.2-Models-and-Quantization-Profiles).

**Sources:** [benchmarks/runner.py](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/runner.py), [benchmarks/runner.py](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/runner.py)

#### Datasets
The engine supports multiple data sources through `DatasetSpec` and `DatasetRegistry`. It can load local files via `JsonlDatasetLoader`, remote data via `HuggingFaceDatasetLoader`, or one of six named families (LAMBADA, HellaSwag, WikiText-2, GSM8K, PIQA, ARC-Easy) via `MappedDatasetLoader`, with an offline-capable cache. Datasets are loaded into `LoadedDataset` containers before being passed to the execution loop.
For details, see [Datasets](2.3-Datasets).

**Sources:** [benchmarks/runner.py](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/runner.py), [benchmarks/runner.py](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/runner.py)

#### Metrics Collection
As the model makes predictions, the `MetricsAccumulator` captures raw data points. Once a dataset is exhausted, it generates a `MetricsSummary` containing calculated values such as accuracy, perplexity, throughput (tokens per second), and VRAM usage.
For details, see [Metrics Collection](2.4-Metrics-Collection).

**Sources:** [benchmarks/runner.py](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/runner.py), [benchmarks/runner.py](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/runner.py)

#### Experiment Matrix
`scripts/run_matrix.py` runs a models × quantization × datasets campaign with one of two engines (experiment matrix with comparison reports, or the resume journal).
For details, see [Experiment Matrix](2.6-Experiment-Matrix).

#### Dataset Cases and Scorers
`DatasetCase` and the golden scorers in `benchmarks/cases.py` / `benchmarks/scorers.py` define the canonical scored-example contract.
For details, see [Dataset Cases and Scorers](2.7-Dataset-Cases-and-Scorers).

#### Reporting and Output Formats
The final stage of the engine is the `write_reports()` pipeline. It flattens the `RunMetadata` and `DatasetResult` objects into a tabular format. The `benchmarks/reporting.py` module handles the actual file I/O, creating organized directory structures under `reports/`.
For details, see [Reporting and Output Formats](2.5-Reporting-and-Output-Formats).

**Sources:** [benchmarks/runner.py](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/runner.py), [benchmarks/cli.py](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/cli.py)

### Data Entity Mapping

The following table maps high-level system concepts to their specific implementation classes:

| Concept | Code Entity | File Path |
| :--- | :--- | :--- |
| **Run Context** | `RunMetadata` | [benchmarks/runner.py](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/runner.py) |
| **Result Container** | `DatasetResult` | [benchmarks/runner.py](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/runner.py) |
| **CLI Entrypoint** | `main()` | [benchmarks/cli.py](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/cli.py) |
| **Hardware State** | `TelemetrySnapshot` | [benchmarks/runner.py](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/runner.py) |
| **Metric Aggregator** | `MetricsAccumulator` | [benchmarks/runner.py](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/runner.py) |

**Sources:** [benchmarks/runner.py](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/runner.py), [benchmarks/cli.py](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/cli.py)

---

*Last updated: 2026-10-15*
*Updated by: Wiki Keeper (Grok Bot), written from the code*
*Sources: package tip `3a48964` (main @ 0.1.0). Earlier page body mirrored from Devin DeepWiki (`597d9c7c`); statements re-checked against the code at `3a48964` where the code changed.*
*Former names: repo `NFL-combine-for-AI` → `rmems/combine-for-AI`; package `nfl-combine-for-ai` → `combine-for-ai` (module `nfl_combine_for_ai` → `combine_for_ai`)*
