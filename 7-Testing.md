<!-- DeepWiki source=rmems/combine-for-AI branch=main locale=en commit=597d9c7c generated_at=2026-06-19T03:47:17.686283 -->
<!-- Mirrored into GitHub wiki by Grok Build: Grok 4.5 (high); Devin DeepWiki https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/combine-for-AI?branch=main -->

# Testing

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [tests/test_artifact_smoke.py](https://github.com/rmems/combine-for-AI/blob/main/tests/test_artifact_smoke.py)
- [tests/test_manifest.py](https://github.com/rmems/combine-for-AI/blob/main/tests/test_manifest.py)
- [tests/test_smoke.py](https://github.com/rmems/combine-for-AI/blob/main/tests/test_smoke.py)
- [tests/test_telemetry.py](https://github.com/rmems/combine-for-AI/blob/main/tests/test_telemetry.py)

</details>



At `3a48964` the suite is 25 `tests/test_*.py` modules with about 410 test functions, run by `uv run pytest -q` in CI. The testing suite for `combine-for-AI` is designed to ensure the integrity of model manifests, the accuracy of hardware telemetry collection, and the reliability of the benchmarking pipeline. The suite utilizes `pytest` and covers everything from unit-level Pydantic validation to end-to-end "smoke" benchmarks that exercise the full runner logic.

### Testing Architecture

The test suite is partitioned into two primary functional areas:
1.  **Core Manifest and Pipeline Validation**: Ensures that model definitions (`ModelManifest`) are valid and that the benchmarking runner can execute a full pass using mock models.
2.  **Telemetry and Artifact Smoke Testing**: Validates the collection of system metrics (CPU, GPU, and upstream artifacts) and the specific logic used to verify that model artifacts exist and are ready for evaluation.

The following diagram illustrates how the test modules interface with the system components:

**Test Suite to Code Entity Mapping**
```mermaid
graph TD
    subgraph "Testing Space"
        TM["tests/test_manifest.py"]
        TS["tests/test_smoke.py"]
        TT["tests/test_telemetry.py"]
        TA["tests/test_artifact_smoke.py"]
    end

    subgraph "Code Entity Space"
        MM["combine_for_ai/manifest.py: ModelManifest"]
        BR["benchmarks/runner.py: run_benchmarks()"]
        BT["benchmarks/telemetry.py: TelemetrySnapshot"]
        AS["benchmarks/artifact_smoke.py: run_artifact_smoke()"]
        MA["benchmarks/models.py: MockModelAdapter"]
    end

    TM -->|Validates| MM
    TS -->|Exercises| BR
    TS -->|Uses| MA
    TT -->|Validates| BT
    TA -->|Exercises| AS
```
Sources: [tests/test_manifest.py:10-20](https://github.com/rmems/combine-for-AI/blob/main/tests/test_manifest.py), [tests/test_smoke.py:10-15](https://github.com/rmems/combine-for-AI/blob/main/tests/test_smoke.py), [tests/test_telemetry.py](https://github.com/rmems/combine-for-AI/blob/main/tests/test_telemetry.py), [tests/test_artifact_smoke.py:7-8](https://github.com/rmems/combine-for-AI/blob/main/tests/test_artifact_smoke.py)

---

### Manifest and Smoke Tests

This module focuses on the structural integrity of the configuration system and the basic execution flow of the benchmark runner.

*   **Manifest Validation**: Tests in `tests/test_manifest.py` verify that the `ModelManifest` [src/combine_for_ai/manifest.py:15](https://github.com/rmems/combine-for-AI/blob/main/src/combine_for_ai/manifest.py) correctly handles various formats like GGUF and Safetensors. It ensures that the `dispatch_artifact()` [src/combine_for_ai/manifest.py:17](https://github.com/rmems/combine-for-AI/blob/main/src/combine_for_ai/manifest.py) logic correctly routes models to their respective runtime formats (e.g., `generated_awq` vs `safetensors_hf`).
*   **Pipeline Smoke Tests**: `tests/test_smoke.py` uses the `MockModelAdapter` [benchmarks/models.py](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/models.py) to run a complete benchmark pass without requiring a GPU. This validates the `run_benchmarks()` [benchmarks/runner.py](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/runner.py) entrypoint, including dataset loading via `JsonlDatasetLoader` [benchmarks/datasets.py](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/datasets.py) and report generation.

For details, see [Manifest and Smoke Tests](7.1-Manifest-and-Smoke-Tests).

Sources: [tests/test_manifest.py:62-170](https://github.com/rmems/combine-for-AI/blob/main/tests/test_manifest.py), [tests/test_smoke.py:141-190](https://github.com/rmems/combine-for-AI/blob/main/tests/test_smoke.py)

---

### Telemetry and Artifact Smoke Tests

This module focuses on hardware-level data collection and the validation of physical model artifacts.

*   **Telemetry Collection**: `tests/test_telemetry.py` validates the `TelemetrySnapshot` [benchmarks/telemetry.py](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/telemetry.py) structure. It ensures that `collect_system_snapshot()` [benchmarks/telemetry.py](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/telemetry.py) captures OS and Python metadata and that `merge_upstream_artifacts()` [benchmarks/telemetry.py](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/telemetry.py) correctly integrates data from external sources like `CorinthCanalArtifact` [benchmarks/telemetry.py](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/telemetry.py).
*   **Artifact Smoke Testing**: `tests/test_artifact_smoke.py` tests the logic for verifying that files described in a manifest actually exist on disk. It exercises `select_artifact_for_smoke()` [benchmarks/artifact_smoke.py:7](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/artifact_smoke.py) to ensure the system correctly prioritizes generated artifacts (like AWQ) over source artifacts when available.

The following diagram maps the telemetry data flow from hardware to serialized output:

**Telemetry Data Flow Validation**
```mermaid
graph LR
    subgraph "Natural Language Space"
        H["Hardware Metrics"]
        U["Upstream Data"]
        R["Final Report"]
    end

    subgraph "Code Entity Space"
        CS["collect_system_snapshot()"]
        MA["merge_upstream_artifacts()"]
        TD["telemetry_to_dict()"]
        WJ["write_telemetry_json()"]
    end

    H --> CS
    U --> MA
    CS --> TD
    MA --> TD
    TD --> WJ
    WJ --> R
```
Sources: [tests/test_telemetry.py](https://github.com/rmems/combine-for-AI/blob/main/tests/test_telemetry.py), [tests/test_telemetry.py](https://github.com/rmems/combine-for-AI/blob/main/tests/test_telemetry.py), [tests/test_telemetry.py](https://github.com/rmems/combine-for-AI/blob/main/tests/test_telemetry.py), [tests/test_telemetry.py](https://github.com/rmems/combine-for-AI/blob/main/tests/test_telemetry.py)

For details, see [Telemetry and Artifact Smoke Tests](7.2-Telemetry-and-Artifact-Smoke-Tests).

---

### Summary Table of Test Modules

| Test File | Target Component | Key Classes/Functions Tested |
| :--- | :--- | :--- |
| `test_manifest.py` | `combine_for_ai/manifest.py` | `ModelManifest`, `dispatch_artifact`, `load_manifest` |
| `test_yaml_manifest.py` | `combine_for_ai/manifest.py` | YAML manifest parsing, `.yaml`/`.yml` handling |
| `test_goz1.py` | `combine_for_ai/manifest.py`, `benchmarks/artifact_smoke.py` | GOZ1 header sniffing, fail-closed selection, `goz1` report fields |
| `test_goz_import.py` | `combine_for_ai/goz_import.py` | Multiblock / route-preservation import, `ImportedExperimentRow` |
| `test_lambada.py` | `benchmarks/lambada/loader.py` | Sample-JSONL cloze loader, offline fallback, `max_samples` validation, trailing-punctuation mapping |
| `test_reporting_json_safety.py` | `benchmarks/jsonio.py` | `json_safe`, `write_json` standard-JSON guarantee |
| `test_smoke.py` | `benchmarks/runner.py` | `run_benchmarks`, `MetricsAccumulator`, `MockModelAdapter` |
| `test_telemetry.py` | `benchmarks/telemetry.py` | `TelemetrySnapshot`, `merge_upstream_artifacts`, `telemetry_to_dict` |
| `test_artifact_smoke.py` | `benchmarks/artifact_smoke.py` | `run_artifact_smoke`, `select_artifact_for_smoke` |
| `test_dataset_loaders.py` | `benchmarks/datasets.py`, `dataset_support.py`, family loaders | Named loaders, HF/JSONL selection, fallback metadata |
| `test_hellaswag.py`, `test_wikitext.py`, `test_gsm8k.py`, `test_piqa.py`, `test_arc_easy.py` | per-family loader packages | Row mapping and split handling |
| `test_dataset_cache.py` | `benchmarks/dataset_cache*.py` | Cache modes, hit/miss, checksum mismatch, stale schema, unknown license, quarantine (fixtures in `tests/fixtures/dataset_cache/`) |
| `test_dataset_cases.py`, `test_golden_scorers.py` | `benchmarks/cases.py`, `case_loading.py`, `scorers.py` | `DatasetCase` invariants, golden scorer fixtures |
| `test_matrix.py` | `src/combine_for_ai/matrix.py`, `matrix_runner.py` | Experiment-matrix config, selection, comparison, progress resume |
| `test_matrix_resume.py` | `benchmarks/matrix*.py`, `benchmarks/journal.py` | Resume journal, crash injection at commit points, retries |
| `test_environment_fingerprint.py`, `test_matrix_fingerprint.py` | `src/combine_for_ai/environment.py`, `matrix_fingerprint.py` | Deterministic sanitized fingerprints, pooling warnings |
| `test_compare.py` | `src/combine_for_ai/compare.py` | Arm pairing by block, run-id validation, report writers |
| `test_corinth_canal.py` | `benchmarks/corinth_canal*.py`, `benchmarks/telemetry.py` | SAAQ run-directory parsing, overlay onto metrics/reports |
| `test_plot_reports.py` | `src/combine_for_ai/plot_reports.py`, `report_evidence.py`, `report_models.py`, `legacy_*.py` | Headless reports: malformed/partial/incompatible archives, cohort isolation, duplicate rejection, GOZ1 legacy import, deterministic PNGs (#54); plotting cases skip unless `matplotlib` is installed (the `plots` extra) |
| `test_runner_metadata.py` | `benchmarks/runner.py` | Git provenance fallback to `unknown`, unique run ids |

Sources: [tests/test_manifest.py:10-20](https://github.com/rmems/combine-for-AI/blob/main/tests/test_manifest.py), [tests/test_smoke.py:10-15](https://github.com/rmems/combine-for-AI/blob/main/tests/test_smoke.py), [tests/test_telemetry.py](https://github.com/rmems/combine-for-AI/blob/main/tests/test_telemetry.py), [tests/test_artifact_smoke.py:7-8](https://github.com/rmems/combine-for-AI/blob/main/tests/test_artifact_smoke.py)

---

*Last updated: 2026-10-15*
*Updated by: Wiki Keeper (Grok Bot), written from the code*
*Sources: package tip `3a48964` (main @ 0.1.0). Earlier page body mirrored from Devin DeepWiki (`597d9c7c`); statements re-checked against the code at `3a48964` where the code changed.*
*Former names: repo `NFL-combine-for-AI` → `rmems/combine-for-AI`; package `nfl-combine-for-ai` → `combine-for-ai` (module `nfl_combine_for_ai` → `combine_for_ai`)*
