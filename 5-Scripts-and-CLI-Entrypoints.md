<!-- DeepWiki source=rmems/combine-for-AI branch=main locale=en commit=597d9c7c generated_at=2026-06-19T03:47:17.686283 -->
<!-- Mirrored into GitHub wiki by Grok Build: Grok 4.5 (high); Devin DeepWiki https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/combine-for-AI?branch=main -->

# Scripts and CLI Entrypoints

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [benchmarks/cli.py](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/cli.py)
- [scripts/benchmark.py](https://github.com/rmems/combine-for-AI/blob/main/scripts/benchmark.py)
- [scripts/run_artifact_smoke.py](https://github.com/rmems/combine-for-AI/blob/main/scripts/run_artifact_smoke.py)
- [scripts/run_smoke_benchmark.py](https://github.com/rmems/combine-for-AI/blob/main/scripts/run_smoke_benchmark.py)
- [scripts/run_smoke_benchmark.sh](https://github.com/rmems/combine-for-AI/blob/main/scripts/run_smoke_benchmark.sh)

</details>



This page provides a technical reference for the user-facing scripts and Command Line Interface (CLI) entrypoints in the `combine-for-AI` repository. These scripts serve as the primary interface for orchestrating full benchmark suites, validating specific model artifacts via manifests, and performing lightweight smoke tests to verify environment integrity.

## Entrypoint Overview

The repository provides several scripts categorized by their use case:

| Script | Purpose | Core Dependency |
|:---|:---|:---|
| `scripts/benchmark.py` | Production entrypoint for full benchmark runs. | `benchmarks/cli.py` |
| `combine-for-ai` (console script) | Installed entrypoint — same as `scripts/benchmark.py`. | `combine_for_ai:main` |
| `scripts/run_artifact_smoke.py` | Validates a specific artifact from a manifest. | `benchmarks/artifact_smoke.py` |
| `scripts/run_smoke_benchmark.py` | End-to-end system test with ephemeral data. | `benchmarks/runner.py` |
| `scripts/run_smoke_benchmark.sh` | Shell wrapper for artifact validation using `uv`. | `scripts/run_artifact_smoke.py` |
| `scripts/import_goz_experiment.py` | Import grok-ozempic experiment JSON into combine report rows. | `src/combine_for_ai/goz_import.py` |
| `scripts/run_matrix.py` | Models × quantization × datasets campaign (experiment matrix or resume journal). | `src/combine_for_ai/matrix_runner.py`, `benchmarks/matrix_runner.py` |
| `scripts/compare_runs.py` | Baseline-vs-treatment comparison of hybrid quant arms. | `src/combine_for_ai/compare.py` |
| `scripts/plot_reports.py` | Headless plots and summaries from archived evidence JSON; never runs a benchmark (#54). See [Headless Archived Reports](2.9-Headless-Archived-Reports). | `src/combine_for_ai/plot_reports.py` |

### Data Flow: CLI to Runner

The following diagram illustrates how CLI arguments are processed and passed into the internal benchmark orchestration logic.

**CLI Execution Flow**
```mermaid
graph TD
    subgraph "CLI Space"
        A["scripts/benchmark.py"] -- "imports" --> B["benchmarks/cli.py:main"]
        B -- "calls" --> C["benchmarks/cli.py:parse_args"]
    end

    subgraph "Logic Space"
        C -- "returns Namespace" --> D["benchmarks/runner.py:run_benchmarks"]
        D -- "loads" --> E["Benchmark Config (.json)"]
        D -- "writes" --> F["reports/ directory"]
    end

    style A stroke-width:2px
    style D stroke-width:2px
```
Sources: `[scripts/benchmark.py:1-11](https://github.com/rmems/combine-for-AI/blob/main/scripts/benchmark.py)`, `[benchmarks/cli.py](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/cli.py)`, `[benchmarks/runner.py](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/runner.py)`

---

## Full Benchmark Entrypoint

The primary script for executing a comprehensive benchmark suite is `scripts/benchmark.py`. It acts as a thin wrapper around the `benchmarks.cli` module to ensure the repository root is included in the Python path `[scripts/benchmark.py:4-10](https://github.com/rmems/combine-for-AI/blob/main/scripts/benchmark.py)`.

### Implementation Details
The `benchmarks/cli.py` module defines the `parse_args` function which handles the following parameters:
*   `--config`: Required path to a JSON configuration file defining models, datasets, and quantization profiles `[benchmarks/cli.py](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/cli.py)`.
*   `--output-dir`: Destination for generated reports, defaulting to `reports` `[benchmarks/cli.py](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/cli.py)`.
*   `--formats`: Comma-separated string (e.g., "json,csv") defining output serialization `[benchmarks/cli.py](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/cli.py)`.
*   `--seed`: Optional integer to override the random number generator seed for reproducibility `[benchmarks/cli.py](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/cli.py)`.
*   `--corinth-canal-dir`: Optional corinth-canal SAAQ run directory (`latent_telemetry.csv`, `summary.json`, `run_manifest.json`); overrides `telemetry.corinth_canal_dir` / `telemetry.corinth_canal_path` in the config. Missing files are skipped.

The `main()` function invokes `run_benchmarks()` from the runner module, passing the parsed configuration, output preferences, and `corinth_canal_dir` `[benchmarks/cli.py](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/cli.py)`.

Sources: `[scripts/benchmark.py:1-11](https://github.com/rmems/combine-for-AI/blob/main/scripts/benchmark.py)`, `[benchmarks/cli.py](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/cli.py)`

---

## Artifact Smoke Validation

The `scripts/run_artifact_smoke.py` script is designed for manifest-driven validation. It targets a specific artifact within a `magere-brug` manifest and runs a minimal evaluation to ensure the artifact is functional.

### Path Normalization and CWD Management
Because this script is often called from external automation, it performs rigorous path normalization:
1.  It captures the caller's current working directory (CWD) `[scripts/run_artifact_smoke.py:30](https://github.com/rmems/combine-for-AI/blob/main/scripts/run_artifact_smoke.py)`.
2.  It resolves relative paths for the `--dataset` and `--output-dir` arguments against the caller's CWD `[scripts/run_artifact_smoke.py:32-36](https://github.com/rmems/combine-for-AI/blob/main/scripts/run_artifact_smoke.py)`.
3.  It changes the process CWD to the `REPO_ROOT` before execution to ensure internal relative imports and resource discovery function correctly `[scripts/run_artifact_smoke.py:37-38](https://github.com/rmems/combine-for-AI/blob/main/scripts/run_artifact_smoke.py)`.

### Implementation
The script calls `run_artifact_smoke()` from the `benchmarks.artifact_smoke` module `[scripts/run_artifact_smoke.py:39-46](https://github.com/rmems/combine-for-AI/blob/main/scripts/run_artifact_smoke.py)`. It inspects the returned payload and triggers a `SystemExit(1)` if the validation status is not "success", allowing CI/CD pipelines to fail immediately on artifact errors `[scripts/run_artifact_smoke.py:48-49](https://github.com/rmems/combine-for-AI/blob/main/scripts/run_artifact_smoke.py)`.

**Artifact Smoke Logic**
```mermaid
graph LR
    subgraph "Entrypoint: scripts/run_artifact_smoke.py"
        START["main()"] --> PARSE["parse_args()"]
        PARSE --> CHDIR["os.chdir(REPO_ROOT)"]
        CHDIR --> CALL["run_artifact_smoke()"]
    end

    subgraph "Logic: benchmarks/artifact_smoke.py"
        CALL --> LOAD["load_manifest()"]
        LOAD --> SELECT["select_artifact_for_smoke()"]
        SELECT --> RUN["run_benchmarks()"]
    end

    RUN --> STATUS{Status == 'success'?}
    STATUS -- "No" --> EXIT["sys.exit(1)"]
    STATUS -- "Yes" --> DONE["Exit 0"]
```
Sources: `[scripts/run_artifact_smoke.py:14-53](https://github.com/rmems/combine-for-AI/blob/main/scripts/run_artifact_smoke.py)`, `[benchmarks/artifact_smoke.py:1-50](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/artifact_smoke.py)`

---

## Self-Contained Smoke Benchmark

`scripts/run_smoke_benchmark.py` is a developer utility for verifying the entire harness without requiring external datasets or pre-existing configuration files.

### Key Features
*   **Ephemeral Data**: It creates a `tempfile.TemporaryDirectory` to house a dummy `.jsonl` dataset and a generated `.json` config `[scripts/run_smoke_benchmark.py:41-44](https://github.com/rmems/combine-for-AI/blob/main/scripts/run_smoke_benchmark.py)`.
*   **Mock Backend**: The generated config explicitly uses the `mock` backend and `smoke-model` name to avoid heavy hardware requirements `[scripts/run_smoke_benchmark.py:54](https://github.com/rmems/combine-for-AI/blob/main/scripts/run_smoke_benchmark.py)`.
*   **Multi-Quantization**: By default, it tests both `fp16` and `awq` profiles to verify the iteration logic in the runner `[scripts/run_smoke_benchmark.py:55](https://github.com/rmems/combine-for-AI/blob/main/scripts/run_smoke_benchmark.py)`.

Sources: `[scripts/run_smoke_benchmark.py:38-80](https://github.com/rmems/combine-for-AI/blob/main/scripts/run_smoke_benchmark.py)`

---

## Shell Wrapper (`run_smoke_benchmark.sh`)

For environments where `uv` is the preferred package manager, `scripts/run_smoke_benchmark.sh` provides a robust wrapper around the artifact smoke script.

### Shell Implementation Details
1.  **Argument Handling**: It requires at least one argument (the manifest path) `[scripts/run_smoke_benchmark.sh:4-7](https://github.com/rmems/combine-for-AI/blob/main/scripts/run_smoke_benchmark.sh)`.
2.  **Path Resolution**: It uses `realpath` (or a Python fallback) to convert the manifest path to an absolute path before changing directories `[scripts/run_smoke_benchmark.sh:12-16](https://github.com/rmems/combine-for-AI/blob/main/scripts/run_smoke_benchmark.sh)`.
3.  **Environment Isolation**: It executes the underlying Python script via `uv run python`, ensuring that dependencies are managed according to the project's `pyproject.toml` `[scripts/run_smoke_benchmark.sh:22](https://github.com/rmems/combine-for-AI/blob/main/scripts/run_smoke_benchmark.sh)`.

Sources: `[scripts/run_smoke_benchmark.sh:1-23](https://github.com/rmems/combine-for-AI/blob/main/scripts/run_smoke_benchmark.sh)`

---

## grok-ozempic Experiment Import (`import_goz_experiment.py`)

Imports grok-ozempic experiment JSON into combine-normalized report rows without
re-running experiments. Format ownership stays in `rmems/grok-ozempic`.

Supported inputs:
*   Multiblock residual-fidelity `metrics.json` (schema `grok_ozempic.multiblock_metrics.v1`) — one row per block per arm
*   Single-block route-preservation reports (schema `grok_ozempic.route_preservation.v1`)

Each `ImportedExperimentRow` carries `schema`, `experiment_kind`, `arm`,
`block_index`, and the nullable science fields (`route_top1_agreement`,
`route_top2_agreement`, `block_output_cosine`, `resid_in_drift`,
`expert_load_js`, `scale_source`, `goz1_version`, `sparsity`).

```bash
python scripts/import_goz_experiment.py \
  --input /path/to/grok-ozempic/reports/.../metrics.json \
  --output-dir reports \
  --arms expert_only,fp16_control
```

| Argument | Default | Description |
|:---|:---|:---|
| `--input` / `-i` | (Required) | Path to grok-ozempic experiment JSON |
| `--output-dir` / `-o` | `reports` | Target directory; writes `<run_id>.goz-import.json` / `.csv` |
| `--arms` | `expert_only,fp16_control` | Comma-separated multiblock arms to import |
| `--formats` | `json,csv` | Output formats |
| `--run-id` | (timestamped) | Optional run id |

Sources: `[scripts/import_goz_experiment.py](https://github.com/rmems/combine-for-AI/blob/main/scripts/import_goz_experiment.py)`, `[src/combine_for_ai/goz_import.py](https://github.com/rmems/combine-for-AI/blob/main/src/combine_for_ai/goz_import.py)`


---

## Experiment Matrix (`run_matrix.py`)

One CLI for both matrix engines; the config shape picks the engine (`.toml`, or JSON with `matrix_version` / `baseline_quantization` → experiment matrix; other JSON → resume journal). Details: [Experiment Matrix](2.6-Experiment-Matrix).

```bash
python scripts/run_matrix.py --config configs/matrix/corinth_canal.sample.json
python scripts/run_matrix.py --config configs/matrix/corinth_canal.sample.json \
  --families olmoe,zaya --quant-methods fp16,saaq --output-dir reports
python scripts/run_matrix.py --config configs/matrix.sample.json --retry-failed
```

| Argument | Default | Applies to | Description |
|:---|:---|:---|:---|
| `--config` / `-c` | (Required) | both | Matrix config (`.json` or `.toml`) |
| `--output-dir` / `-o` | `reports` | both | Report root |
| `--formats` | `json,csv,markdown` | experiment | Output formats |
| `--models`, `--families`, `--quant-methods`, `--datasets` | none | experiment | Comma-separated filters |
| `--seed` | matrix seed | experiment | Seed override |
| `--fresh` | off | experiment | Ignore `matrix-progress.json` and rerun every selected cell |
| `--fail-fast` | off | experiment | Stop after the first failed cell |
| `--run-id` | timestamped | experiment | Matrix run id |
| `--retry-failed` | off | journal | Requeue failed cells with attempts left |
| `--max-attempts` | from config (≥ 2 when retrying) | journal | Attempts per cell |

Exit code is 1 when any cell failed; the experiment-matrix path also returns 1 on an invalid matrix config or I/O error.

---

## Run Comparison (`compare_runs.py`)

Builds a baseline-vs-treatment matrix from goz-import report JSON or raw grok-ozempic experiment files, paired by `block_index` (issue #15, `src/combine_for_ai/compare.py`).

```bash
python scripts/compare_runs.py \
  --input tests/fixtures/goz_multiblock_metrics.sample.json \
  --baseline-arm fp16_control --treatment-arm expert_only --output-dir reports
```

| Argument | Default | Description |
|:---|:---|:---|
| `--input` / `-i` | (Required, repeatable) | goz-import report or experiment JSON |
| `--output-dir` / `-o` | `reports` | Report root |
| `--baseline-arm` | `fp16_control` | Baseline arm |
| `--treatment-arm` | `expert_only` | Treatment arm |
| `--arms` | baseline + treatment | Optional arm filter |
| `--formats` | `json,csv,markdown` | Outputs: `json/<run_id>.compare.json`, `csv/<run_id>.compare-by-block.csv` (or `-rows.csv` when there are no block pairs), `markdown/<run_id>.compare.md` |
| `--run-id` | timestamped | Validated run id |

---

*Last updated: 2026-10-15*
*Updated by: Wiki Keeper (Grok Bot), written from the code*
*Sources: package tip `3a48964` (main @ 0.1.0). Earlier page body mirrored from Devin DeepWiki (`597d9c7c`); statements re-checked against the code at `3a48964` where the code changed.*
*Former names: repo `NFL-combine-for-AI` → `rmems/combine-for-AI`; package `nfl-combine-for-ai` → `combine-for-ai` (module `nfl_combine_for_ai` → `combine_for_ai`)*
