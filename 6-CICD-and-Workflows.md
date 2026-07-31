<!-- DeepWiki source=rmems/combine-for-AI branch=main locale=en commit=597d9c7c generated_at=2026-06-19T03:47:17.686283 -->
<!-- Mirrored into GitHub wiki by Grok Build: Grok 4.5 (high); Devin DeepWiki https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/combine-for-AI?branch=main -->

# CI/CD and Workflows

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/benchmark-smoke.yml](https://github.com/rmems/combine-for-AI/blob/main/github/workflows/benchmark-smoke.yml)
- [.github/workflows/ci.yml](https://github.com/rmems/combine-for-AI/blob/main/github/workflows/ci.yml)
- [.github/workflows/manifest-ingestion.yml](https://github.com/rmems/combine-for-AI/blob/main/github/workflows/manifest-ingestion.yml)
- [.github/workflows/mini-eval-smoke.yml](https://github.com/rmems/combine-for-AI/blob/main/github/workflows/mini-eval-smoke.yml)

</details>



This page documents the automated pipelines and GitHub Actions workflows that ensure code quality, manifest integrity, and benchmark reliability for the NFL-combine-for-AI project. The system utilizes four distinct workflows to handle everything from standard unit testing to hardware-specific benchmark dispatching.

## Overview of CI/CD Infrastructure

The project uses `uv` for dependency management and environment synchronization across all runners. All workflows rely on the `.python-version` file to maintain environment consistency [.github/workflows/ci.yml:25-25](https://github.com/rmems/combine-for-AI/blob/main/.github/workflows/ci.yml).

### Workflow Summary

| Workflow | Trigger | Primary Purpose |
| :--- | :--- | :--- |
| `ci.yml` | Push/PR to `main` | Core testing and linting. |
| `manifest-ingestion.yml` | PR to `main` | Pydantic schema validation for model manifests. |
| `mini-eval-smoke.yml` | PR to `main` | End-to-end pipeline validation (CPU-only). |
| `benchmark-smoke.yml` | Manual Dispatch | Hardware benchmarks with artifact persistence. |

---

## Core Testing (ci.yml)

The `CI` workflow serves as the primary gatekeeper for code quality. It executes on every push to the `main` branch or branches matching `issue-*`, as well as all pull requests targeting `main` [.github/workflows/ci.yml:3-7](https://github.com/rmems/combine-for-AI/blob/main/.github/workflows/ci.yml).

### Execution Flow
1. **Environment Setup**: Installs `uv` version `0.6.x` and syncs dependencies using `uv sync --frozen` [.github/workflows/ci.yml:16-28](https://github.com/rmems/combine-for-AI/blob/main/.github/workflows/ci.yml).
2. **Unit Tests**: Runs `pytest` across the entire suite [.github/workflows/ci.yml:30-31](https://github.com/rmems/combine-for-AI/blob/main/.github/workflows/ci.yml).
3. **CLI Verification**: Executes `scripts/run_smoke_benchmark.py --help` to ensure the primary entry point is not broken by dependency changes [.github/workflows/ci.yml:33-34](https://github.com/rmems/combine-for-AI/blob/main/.github/workflows/ci.yml).

**Sources:** [.github/workflows/ci.yml:1-35](https://github.com/rmems/combine-for-AI/blob/main/.github/workflows/ci.yml)

---

## Manifest Ingestion and Validation (manifest-ingestion.yml)

This workflow focuses specifically on the integrity of the `ModelManifest` system. It ensures that any new manifests added to `configs/manifests` adhere to the Pydantic schemas defined in `src/nfl_combine_for_ai/manifest.py`.

### Validation Logic
The workflow performs four distinct validation stages:
1. **Regression Testing**: Runs `tests/test_manifest.py` [.github/workflows/manifest-ingestion.yml:28-29](https://github.com/rmems/combine-for-AI/blob/main/.github/workflows/manifest-ingestion.yml).
2. **Schema Round-trip**: Iterates through all files in `configs/manifests` and attempts to load them using `load_manifest()` [.github/workflows/manifest-ingestion.yml:31-39](https://github.com/rmems/combine-for-AI/blob/main/.github/workflows/manifest-ingestion.yml).
3. **Negative Testing**: Specifically verifies that missing required fields (like `model_name`) trigger a `ValidationError` [.github/workflows/manifest-ingestion.yml:56-69](https://github.com/rmems/combine-for-AI/blob/main/.github/workflows/manifest-ingestion.yml).
4. **Dispatch Logic**: Validates the `dispatch_artifact()` function to ensure that different `ArtifactFormat` types (GGUF, Safetensors, AWQ) map to the correct internal tags [.github/workflows/manifest-ingestion.yml:70-93](https://github.com/rmems/combine-for-AI/blob/main/.github/workflows/manifest-ingestion.yml).

### Manifest Logic Mapping
The following diagram illustrates how the workflow validates the transition from raw JSON to validated Python objects.

**Diagram: Manifest Validation Flow**
```mermaid
graph TD
    subgraph "Natural Language Space"
        A["JSON Configuration File"]
        B["Validation Rules"]
        C["Dispatch Rules"]
    end

    subgraph "Code Entity Space"
        A --> D["load_manifest()"]
        D --> E["ModelManifest (Pydantic Class)"]
        B --> F["ValidationError (Exception)"]
        E --> G["dispatch_artifact()"]
        G --> H["ArtifactFormat (Enum)"]
    end

    subgraph "Workflow Implementation"
        I[".github/workflows/manifest-ingestion.yml"]
        I --> D
        I --> G
    end
```
**Sources:** [.github/workflows/manifest-ingestion.yml:1-94](https://github.com/rmems/combine-for-AI/blob/main/.github/workflows/manifest-ingestion.yml), [src/nfl_combine_for_ai/manifest.py:1-100](https://github.com/rmems/combine-for-AI/blob/main/src/nfl_combine_for_ai/manifest.py)

---

## Mini Eval Smoke (mini-eval-smoke.yml)

The `Mini Eval Smoke` workflow provides a lightweight, non-GPU check of the entire benchmarking pipeline. It ensures that changes to the runner or reporting logic do not break the "happy path."

### Pipeline Verification
1. **End-to-End Tests**: Executes `tests/test_smoke.py` [.github/workflows/mini-eval-smoke.yml:28-29](https://github.com/rmems/combine-for-AI/blob/main/.github/workflows/mini-eval-smoke.yml).
2. **Execution Check**: Runs `scripts/run_smoke_benchmark.py` with the `--output-dir` set to `reports/smoke` [.github/workflows/mini-eval-smoke.yml:31-32](https://github.com/rmems/combine-for-AI/blob/main/.github/workflows/mini-eval-smoke.yml).
3. **Artifact Verification**: Uses shell `test` commands to verify that both `.json` and `.csv` files were successfully generated in the expected subdirectories [.github/workflows/mini-eval-smoke.yml:34-41](https://github.com/rmems/combine-for-AI/blob/main/.github/workflows/mini-eval-smoke.yml).

**Sources:** [.github/workflows/mini-eval-smoke.yml:1-41](https://github.com/rmems/combine-for-AI/blob/main/.github/workflows/mini-eval-smoke.yml)

---

## Hardware Benchmark Smoke (benchmark-smoke.yml)

The `Benchmark Smoke` workflow is a manually triggered pipeline (`workflow_dispatch`) designed for more intensive checks and artifact generation.

### Input Parameters
The workflow accepts three optional inputs [.github/workflows/benchmark-smoke.yml:5-17](https://github.com/rmems/combine-for-AI/blob/main/.github/workflows/benchmark-smoke.yml):
* `manifest_path`: Local path to a manifest file.
* `artifact_url`: Remote URL for a manifest artifact.
* `output_formats`: Comma-separated string (default: `json,csv`).

### Implementation and Persistence
* **Execution**: It runs `scripts/run_smoke_benchmark.py` and maps the `OUTPUT_FORMATS` environment variable to the script's `--formats` argument [.github/workflows/benchmark-smoke.yml:41-46](https://github.com/rmems/combine-for-AI/blob/main/.github/workflows/benchmark-smoke.yml).
* **Artifact Upload**: It uses `actions/upload-artifact@v4` to persist results. JSON reports are uploaded from `reports/smoke/json/*.json` and CSV reports from `reports/smoke/csv/*.csv` [.github/workflows/benchmark-smoke.yml:48-63](https://github.com/rmems/combine-for-AI/blob/main/.github/workflows/benchmark-smoke.yml).
* **Manifest Inspection**: If a `manifest_path` is provided, the workflow runs an inline Python snippet to verify the manifest can be loaded via `load_manifest()` and prints the `model_name` [.github/workflows/benchmark-smoke.yml:64-83](https://github.com/rmems/combine-for-AI/blob/main/.github/workflows/benchmark-smoke.yml).

### Benchmark Execution Logic
The diagram below shows the relationship between the GitHub Action, the CLI script, and the resulting artifacts.

**Diagram: Benchmark Dispatch and Artifact Flow**
```mermaid
graph LR
    subgraph "Natural Language Space"
        Trigger["Manual Dispatch Trigger"]
        Report["Benchmark Report"]
    end

    subgraph "Code Entity Space"
        Trigger --> Action[".github/workflows/benchmark-smoke.yml"]
        Action --> Script["scripts/run_smoke_benchmark.py"]
        Script --> Loader["load_manifest()"]
        Script --> Reporter["write_reports()"]
        Reporter --> JSON["reports/smoke/json/*.json"]
        Reporter --> CSV["reports/smoke/csv/*.csv"]
    end

    subgraph "GitHub Artifacts"
        JSON --> AJ["smoke-reports-json"]
        CSV --> AC["smoke-reports-csv"]
    end
```
**Sources:** [.github/workflows/benchmark-smoke.yml:1-83](https://github.com/rmems/combine-for-AI/blob/main/.github/workflows/benchmark-smoke.yml), [scripts/run_smoke_benchmark.py:1-50](https://github.com/rmems/combine-for-AI/blob/main/scripts/run_smoke_benchmark.py)

---

*Last updated: 2026-07-30*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: package tip `597d9c7` (main @ 0.1.0); Devin DeepWiki (`597d9c7c`, generated 2026-06-19T03:47:17.686283) — [DeepWiki page](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/combine-for-AI?branch=main)*
*Former repo/package name: `NFL-combine-for-AI` → current: `rmems/combine-for-AI`*
