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



This page documents the automated pipelines and GitHub Actions workflows that ensure code quality, manifest integrity, and benchmark reliability for combine-for-AI. The system uses four workflows covering standard unit testing, manifest ingestion, and hardware-specific benchmark dispatching.

> **2026-09 refresh (#31):** all four workflows now declare least-privilege
> `permissions: contents: read`, use concurrency groups that cancel superseded
> PR runs while giving every `main` push its own group (grouped by commit SHA,
> so no merge can displace another's verification), and `manifest-ingestion` /
> `mini-eval-smoke` also run on `main` so the checks that gate a merge re-run
> on the merge result. The `ci.yml` push filter is `main` only — the old
> `issue-*` branch filter matched no branch name this repo actually uses.

## Overview of CI/CD Infrastructure

The project uses `uv` for dependency management and environment synchronization across all runners. All workflows rely on the `.python-version` file (Python 3.14) to maintain environment consistency. `uv` 0.6.x is installed via `astral-sh/setup-uv@v5`, and dependencies are synced with `uv sync --frozen`.

### Workflow Summary

| Workflow | Trigger | Primary Purpose |
| :--- | :--- | :--- |
| `ci.yml` | Push to `main` / PR to `main` | Core testing **and linting** (ruff gates the job), in `core` and `plots` environments. |
| `manifest-ingestion.yml` | Push to `main` / PR to `main` | Pydantic schema validation for model manifests. |
| `mini-eval-smoke.yml` | Push to `main` / PR to `main` | End-to-end pipeline validation (CPU-only). |
| `benchmark-smoke.yml` | Manual dispatch | Hardware benchmarks with artifact persistence. |

---

## Core Testing and Linting (ci.yml)

The `test-and-lint` job is the primary gatekeeper for code quality. Since [#54](https://github.com/rmems/combine-for-AI/pull/54) (`57b8395`) it runs as a matrix, `Tests and lint (core)` and `Tests and lint (plots)`, so the optional Matplotlib rendering path is tested too:

1. **Environment Setup**: Installs `uv` 0.6.x and syncs with `uv sync --frozen` (core) or `uv sync --frozen --extra plots` (plots), Python from `.python-version`.
2. **Ruff lint**: `uv run ruff check .` — the rule set is pinned explicitly in `pyproject.toml` (`E4/E7/E9/F/W/B/C4/PIE`; import sorting `I` deliberately excluded for a later mechanical pass), so a ruff upgrade cannot silently widen or narrow the gate.
3. **Unit Tests**: `uv run pytest -q` across the entire suite.
4. **CLI Verification**: `scripts/run_smoke_benchmark.py --help` to ensure the primary entry point is not broken by dependency changes.

---

## Manifest Ingestion and Validation (manifest-ingestion.yml)

This workflow focuses specifically on the integrity of the `ModelManifest` system. It ensures that any new manifests added to `configs/manifests` adhere to the Pydantic schemas defined in `src/combine_for_ai/manifest.py`.

### Validation Logic
The workflow performs four distinct validation stages:
1. **Regression Testing**: Runs `tests/test_manifest.py`.
2. **Schema Round-trip**: Iterates through all `*.json` files in `configs/manifests` and loads each with `combine_for_ai.manifest.load_manifest()`.
3. **Negative Testing**: Verifies that a manifest missing `model_name` raises `ValidationError` with a clear message.
4. **Dispatch Logic**: Validates `dispatch_artifact()` — `ArtifactFormat.GGUF` → `gguf`, `SAFETENSORS`/`HF` → `safetensors_hf`, generated `AWQ` → `generated_awq`.

### Manifest Logic Mapping
The following diagram illustrates how the workflow validates the transition from raw JSON to validated Python objects.

**Diagram: Manifest Validation Flow**
```mermaid
graph TD
    subgraph "Natural Language Space"
        A["Manifest File (JSON/YAML)"]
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

---

## Mini Eval Smoke (mini-eval-smoke.yml)

The `Mini Eval Smoke` workflow provides a lightweight, non-GPU check of the entire benchmarking pipeline. It ensures that changes to the runner or reporting logic do not break the "happy path."

### Pipeline Verification
1. **End-to-End Tests**: Executes `tests/test_smoke.py`.
2. **Execution Check**: Runs `scripts/run_smoke_benchmark.py` with `--output-dir reports/smoke`.
3. **Artifact Verification**: Uses shell `test` commands to verify that both `.json` and `.csv` files were successfully generated in the expected subdirectories.

---

## Hardware Benchmark Smoke (benchmark-smoke.yml)

The `Benchmark Smoke` workflow is a manually triggered pipeline (`workflow_dispatch`) designed for more intensive checks and artifact generation.

### Input Parameters
The workflow accepts three optional inputs:
* `manifest_path`: Local path to a manifest file.
* `artifact_url`: Remote URL for a manifest artifact.
* `output_formats`: Comma-separated string (default: `json,csv`).

### Implementation and Persistence
* **Execution**: Runs `scripts/run_smoke_benchmark.py`, mapping the `OUTPUT_FORMATS` environment variable to the script's `--formats` argument.
* **Artifact Upload**: Uses `actions/upload-artifact@v4` to persist results (JSON from `reports/smoke/json/*.json`, CSV from `reports/smoke/csv/*.csv`).
* **Manifest Inspection**: If a `manifest_path` is provided, an inline Python snippet verifies the manifest loads via `combine_for_ai.manifest.load_manifest()` and prints the `model_name`.

---

*Last updated: 2026-10-15*
*Updated by: Wiki Keeper (Grok Bot), written from the code*
*Sources: package tip `3a48964` (main @ 0.1.0). Earlier page body mirrored from Devin DeepWiki (`597d9c7c`); statements re-checked against the code at `3a48964` where the code changed.*
*Former names: repo `NFL-combine-for-AI` → `rmems/combine-for-AI`; package `nfl-combine-for-ai` → `combine-for-ai` (module `nfl_combine_for_ai` → `combine_for_ai`)*
