<!-- DeepWiki source=rmems/combine-for-AI branch=main locale=en commit=597d9c7c generated_at=2026-06-19T03:47:17.686283 -->
<!-- Mirrored into GitHub wiki by Grok Build: Grok 4.5 (high); Devin DeepWiki https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/combine-for-AI?branch=main -->

# Glossary

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/rmems/combine-for-AI/blob/main/README.md)
- [benchmarks/artifact_smoke.py](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/artifact_smoke.py)
- [benchmarks/metrics.py](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/metrics.py)
- [benchmarks/models.py](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/models.py)
- [benchmarks/runner.py](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/runner.py)
- [benchmarks/telemetry.py](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/telemetry.py)
- [docs/ARCHITECTURE.md](https://github.com/rmems/combine-for-AI/blob/main/docs/ARCHITECTURE.md)
- [src/combine_for_ai/manifest.py](https://github.com/rmems/combine-for-AI/blob/main/src/combine_for_ai/manifest.py)

</details>



This glossary provides definitions for codebase-specific terminology, architectural components, and domain concepts used throughout the `combine-for-AI` harness. It serves as a technical reference for onboarding engineers to map conceptual terms to their specific implementations in the code.

## Core Domain Concepts

### Neutral Harness
The design principle that the benchmark engine should remain "neutral" by not owning quantization kernels or model-specific recipes [README.md](https://github.com/rmems/combine-for-AI/blob/main/README.md). Instead, it provides a standardized interface for execution and metric collection.

### Quantization Profile
A specification of a quantization method (e.g., AWQ, GPTQ, GGUF) including its precision, expected speed, and VRAM footprint. Profiles are managed by a central registry [benchmarks/models.py](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/models.py).

### SAAQ (Spiking Adaptive Activity Quantization)
A quantization research domain focusing on neuromorphic metrics like routing entropy and spike density [docs/ARCHITECTURE.md](https://github.com/rmems/combine-for-AI/blob/main/docs/ARCHITECTURE.md). The codebase includes hooks for SAAQ-specific telemetry and manifest metadata [src/combine_for_ai/manifest.py:62-66](https://github.com/rmems/combine-for-AI/blob/main/src/combine_for_ai/manifest.py). SAAQ is a **separate program** — it is not part of Spikenaut-SNN.

### Artifact Smoke Run
A streamlined validation path that consumes a `magere-brug` model manifest to automatically select and verify the most appropriate model artifact (Source vs. Generated) [docs/ARCHITECTURE.md](https://github.com/rmems/combine-for-AI/blob/main/docs/ARCHITECTURE.md).

### GOZ1
Container format produced by `rmems/grok-ozempic` for quantized Grok-1 packs
(little-endian ASCII `GOZ1` magic; supported container versions 1–3; v3 is
current with per-tensor `scale`, `gif_threshold`, `threshold_abs`). Format
source of truth: `grok-ozempic/docs/goz1-format.md`. combine-for-AI treats
GOZ1 as a first-class evaluation path: `ArtifactFormat.GOZ1`, `Goz1Metadata`
on generated artifacts, fail-closed header sniffing in artifact smoke, and
`goz1_version` / `goz1_tensor_count` / `goz1_scale_source` report fields.

## Code Entity Space: Architecture and Data Flow

The following diagrams bridge the gap between high-level system concepts and the specific Python classes and files that implement them.

### Diagram 1: Benchmark Execution Pipeline
This diagram shows how a benchmark run moves from configuration to final report generation, highlighting key classes in `benchmarks/runner.py` and `benchmarks/models.py`.

```mermaid
graph TD
    subgraph "Configuration Space"
        [ConfigJSON] --> |"load_config()"| [Runner]
    end

    subgraph "Execution Space (benchmarks/runner.py)"
        [Runner] --> |"build_metadata()"| [RunMetadata]
        [Runner] --> |"build_model_adapter()"| [ModelAdapter]
        [Runner] --> |"load_datasets()"| [LoadedDataset]
        
        [ModelAdapter] -.-> [MockModelAdapter]
        [ModelAdapter] -.-> [FutureBackends]
    end

    subgraph "Processing Loop"
        [LoadedDataset] --> |"Iterate Records"| [RecordLoop]
        [RecordLoop] --> |"adapter.predict()"| [Prediction]
        [Prediction] --> |"accumulator.add()"| [MetricsAccumulator]
    end

    subgraph "Persistence (benchmarks/reporting.py)"
        [MetricsAccumulator] --> |"summary()"| [MetricsSummary]
        [MetricsSummary] --> |"write_reports()"| [JSON_CSV_Reports]
        [RunMetadata] --> |"write_telemetry_json()"| [Telemetry_JSON]
    end
```
**Sources:** [benchmarks/runner.py](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/runner.py), [benchmarks/models.py](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/models.py), [benchmarks/metrics.py](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/metrics.py)

### Diagram 2: Manifest Dispatch and Smoke Validation
This diagram illustrates the logic used to select which artifact to test when a `ModelManifest` is provided.

```mermaid
graph LR
    subgraph "Manifest Space (src/combine_for_ai/manifest.py)"
        [ModelManifest] --> [SourceArtifact]
        [ModelManifest] --> [GeneratedArtifacts]
    end

    subgraph "Selection Logic (benchmarks/artifact_smoke.py)"
        [ModelManifest] --> |"select_artifact_for_smoke()"| [ArtifactSelection]
        [ArtifactSelection] --> |"SUCCESS/PARTIAL"| [Generated_AWQ_GPTQ]
        [ArtifactSelection] --> |"Fallback"| [Source_GGUF_HF]
        [ArtifactSelection] --> |"Missing/Invalid"| [FailureReport]
    end

    subgraph "Execution"
        [Generated_AWQ_GPTQ] --> |"run_artifact_smoke()"| [MetricsSummary]
        [Source_GGUF_HF] --> |"run_artifact_smoke()"| [MetricsSummary]
    end
```
**Sources:** [benchmarks/artifact_smoke.py:62-119](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/artifact_smoke.py), [src/combine_for_ai/manifest.py:97-107](https://github.com/rmems/combine-for-AI/blob/main/src/combine_for_ai/manifest.py)

## Technical Terms and Abbreviations

| Term | Definition | Code Pointer |
|:---|:---|:---|
| **`ModelSpec`** | Dataclass defining the model name, backend, and revision. | [benchmarks/models.py](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/models.py) |
| **`DatasetSpec`** | Configuration for a dataset, including source (JSONL/HF) and split. | [benchmarks/datasets.py](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/datasets.py) |
| **`TelemetrySnapshot`** | A container for system, GPU, and SAAQ metrics collected during a run. | [benchmarks/telemetry.py](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/telemetry.py) |
| **`Corinth Canal`** | An upstream project providing SAAQ/routing telemetry artifacts. | [benchmarks/telemetry.py](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/telemetry.py) |
| **`Myelin Accelerator`** | An upstream project providing hardware-specific benchmark artifacts. | [docs/ARCHITECTURE.md](https://github.com/rmems/combine-for-AI/blob/main/docs/ARCHITECTURE.md) |
| **`dispatch_artifact`** | Function that determines the runtime tag (e.g., `generated_awq`) from a manifest. | [src/combine_for_ai/manifest.py:97-107](https://github.com/rmems/combine-for-AI/blob/main/src/combine_for_ai/manifest.py) |
| **`scoped_seed`** | Deterministic seed generator combining a base seed with model/dataset names. | [benchmarks/models.py](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/models.py) |
| **`MetricsAccumulator`** | Class that tracks logprobs, tokens, and correct answers during a benchmark; also corpus token log-likelihoods for language modeling and an optional SAAQ overlay. | [benchmarks/metrics.py](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/metrics.py) |
| **`DatasetCase`** | Canonical scored example (`example_id`, `task`, `expected`, …) used by the golden scorers. | [benchmarks/cases.py](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/cases.py) |
| **`CacheMode`** | Dataset cache policy: `online`, `prefer-cache` (default), `offline`. | [benchmarks/dataset_cache_models.py](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/dataset_cache_models.py) |
| **Experiment matrix** | Models × quantization × datasets campaign run by `MatrixRunner` with `matrix-progress.json` resume. | [src/combine_for_ai/matrix_runner.py](https://github.com/rmems/combine-for-AI/blob/main/src/combine_for_ai/matrix_runner.py) |
| **Resume journal** | Append-only, CRC-checked `journal.jsonl` driving the alternate matrix engine. | [benchmarks/journal.py](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/journal.py) |
| **`SaaqMetricOverlay`** | SAAQ scalars from a corinth-canal run applied to a metrics summary. | [benchmarks/metrics.py](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/metrics.py) |

## Telemetry Hierarchy

The telemetry system is designed to be cross-platform and "soft-fail" (it continues even if hardware access like NVML is unavailable).

### Telemetry Data Structure
1.  **`SystemSnapshot`**: Static hardware info (CPU, Memory, OS, Python version) [benchmarks/telemetry.py](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/telemetry.py).
2.  **`GPUMetrics`**: Dynamic GPU state (Utilization, VRAM, Temp, Power) via `pynvml` [benchmarks/telemetry.py](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/telemetry.py).
3.  **`RoutingMetrics`**: SAAQ-specific neuromorphic counters [benchmarks/telemetry.py](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/telemetry.py).

### Telemetry Collection Flow
The collection follows a fallback chain for GPU and CUDA information:
-   **Primary**: `pynvml` (NVIDIA Management Library) for deep metrics [benchmarks/telemetry.py](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/telemetry.py).
-   **Secondary**: `nvidia-smi` CLI parsing for CUDA versions [benchmarks/telemetry.py](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/telemetry.py).
-   **Tertiary**: `nvcc --version` for compiler-level versioning [benchmarks/telemetry.py](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/telemetry.py).

**Sources:** [benchmarks/telemetry.py](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/telemetry.py), [docs/ARCHITECTURE.md](https://github.com/rmems/combine-for-AI/blob/main/docs/ARCHITECTURE.md)

---

*Last updated: 2026-10-15*
*Updated by: Wiki Keeper (Grok Bot), written from the code*
*Sources: package tip `3a48964` (main @ 0.1.0). Earlier page body mirrored from Devin DeepWiki (`597d9c7c`); statements re-checked against the code at `3a48964` where the code changed.*
*Former names: repo `NFL-combine-for-AI` → `rmems/combine-for-AI`; package `nfl-combine-for-ai` → `combine-for-ai` (module `nfl_combine_for_ai` → `combine_for_ai`)*
