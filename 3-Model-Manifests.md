<!-- DeepWiki source=rmems/combine-for-AI branch=main locale=en commit=597d9c7c generated_at=2026-06-19T03:47:17.686283 -->
<!-- Mirrored into GitHub wiki by Grok Build: Grok 4.5 (high); Devin DeepWiki https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/combine-for-AI?branch=main -->

# Model Manifests

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [docs/ARCHITECTURE.md](https://github.com/rmems/combine-for-AI/blob/main/docs/ARCHITECTURE.md)
- [src/combine_for_ai/manifest.py](https://github.com/rmems/combine-for-AI/blob/main/src/combine_for_ai/manifest.py)

</details>



The Model Manifest system serves as the primary interface for describing, validating, and dispatching model artifacts within the `combine-for-AI` harness. Manifests provide a structured way to track a model's lifecycle from its original source format to various generated quantizations or conversions, ensuring that the benchmark engine can resolve the correct file paths and runtime requirements.

### Purpose and Scope

Manifests are JSON-based documents consumed by the harness to automate the selection of model artifacts for benchmarking [docs/ARCHITECTURE.md:5-7](https://github.com/rmems/combine-for-AI/blob/main/docs/ARCHITECTURE.md). By utilizing Pydantic models for validation, the system ensures that every model under test adheres to a strict schema, covering metadata such as HuggingFace repository IDs, local filesystem paths, checksums, and MoE (Mixture of Experts) layouts [src/combine_for_ai/manifest.py:30-81](https://github.com/rmems/combine-for-AI/blob/main/src/combine_for_ai/manifest.py).

### The Manifest Lifecycle

The following diagram illustrates how the `ModelManifest` entity bridges the gap between raw JSON data and the benchmark execution logic.

**Model Manifest Data Flow**

```mermaid
graph TD
    subgraph "Natural Language & Config Space"
        JSON["manifest.json"]
        MD["Model Metadata"]
    end

    subgraph "Code Entity Space"
        LM["load_manifest()"]
        MM["ModelManifest (Pydantic)"]
        SA["SourceArtifact"]
        GA["GeneratedArtifact"]
        DA["dispatch_artifact()"]
    end

    JSON --> LM
    LM --> MM
    MM --> SA
    MM --> GA
    MM --> DA
    DA --> |"Routing Tag"| B["Benchmark Runner"]

    style JSON stroke-dasharray: 5 5
    style MD stroke-dasharray: 5 5
```

**Sources:** [src/combine_for_ai/manifest.py:73-108](https://github.com/rmems/combine-for-AI/blob/main/src/combine_for_ai/manifest.py), [docs/ARCHITECTURE.md:31-38](https://github.com/rmems/combine-for-AI/blob/main/docs/ARCHITECTURE.md)

---

### Key Components

The manifest system is built around several core Pydantic classes and logic functions:

| Component | Description |
| :--- | :--- |
| `ModelManifest` | The root container for model metadata, versioning, and artifact lists [src/combine_for_ai/manifest.py:73-81](https://github.com/rmems/combine-for-AI/blob/main/src/combine_for_ai/manifest.py). |
| `SourceArtifact` | Describes the base model (e.g., GGUF, Safetensors, or HF repo) [src/combine_for_ai/manifest.py:30-40](https://github.com/rmems/combine-for-AI/blob/main/src/combine_for_ai/manifest.py). |
| `GeneratedArtifact` | Tracks downstream conversions (e.g., AWQ, GPTQ) and their success status [src/combine_for_ai/manifest.py:42-53](https://github.com/rmems/combine-for-AI/blob/main/src/combine_for_ai/manifest.py). |
| `dispatch_artifact()` | Function that evaluates a manifest to determine the appropriate benchmark routing tag [src/combine_for_ai/manifest.py:97-107](https://github.com/rmems/combine-for-AI/blob/main/src/combine_for_ai/manifest.py). |

For details on the specific fields and validation logic, see [Manifest Schema and Validation](3.1-Manifest-Schema-and-Validation).

---

### Artifact Resolution and Dispatch

The system uses a prioritized dispatch logic to select which version of a model to run. It prefers successfully generated artifacts (like optimized quantizations) over raw source artifacts [docs/ARCHITECTURE.md:31-38](https://github.com/rmems/combine-for-AI/blob/main/docs/ARCHITECTURE.md).

**Dispatch Logic Hierarchy**

```mermaid
graph TD
    START["dispatch_artifact()"] --> GEN_CHECK{"Has GeneratedArtifact?"}
    GEN_CHECK -- "Status: SUCCESS/PARTIAL" --> TAG_GEN["'generated_' + format"]
    GEN_CHECK -- "None / Failed" --> SRC_CHECK{"Source Format?"}
    SRC_CHECK -- "GGUF" --> TAG_GGUF["'gguf'"]
    SRC_CHECK -- "HF/Safetensors" --> TAG_HF["'safetensors_hf'"]
    SRC_CHECK -- "Other" --> TAG_UNK["'unknown'"]
```

**Sources:** [src/combine_for_ai/manifest.py:97-107](https://github.com/rmems/combine-for-AI/blob/main/src/combine_for_ai/manifest.py), [docs/ARCHITECTURE.md:106-111](https://github.com/rmems/combine-for-AI/blob/main/docs/ARCHITECTURE.md)

---

### Validation Workflow

Beyond simple schema checks, the system includes a dedicated "Artifact Smoke" workflow. This process verifies that the paths defined in the manifest actually exist on the local filesystem and can be loaded by the benchmark harness. This is particularly critical for Vultr sprint validation and hardware-specific testing [docs/ARCHITECTURE.md:89-91](https://github.com/rmems/combine-for-AI/blob/main/docs/ARCHITECTURE.md).

For details on the CLI tools and automated validation scripts, see [Artifact Smoke Validation](3.2-Artifact-Smoke-Validation).

### Child Pages

*   **[Manifest Schema and Validation](3.1-Manifest-Schema-and-Validation)**: Full technical reference for the `ModelManifest` Pydantic models, enums (`ArtifactFormat`, `ArtifactStatus`), and loading utilities.
*   **[Artifact Smoke Validation](3.2-Artifact-Smoke-Validation)**: Documentation for `benchmarks/artifact_smoke.py` and `scripts/run_artifact_smoke.py`, covering how manifests are used to trigger validation runs.

**Sources:** [docs/ARCHITECTURE.md:1-140](https://github.com/rmems/combine-for-AI/blob/main/docs/ARCHITECTURE.md), [src/combine_for_ai/manifest.py:1-123](https://github.com/rmems/combine-for-AI/blob/main/src/combine_for_ai/manifest.py)

---

*Last updated: 2026-09-16*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: package tip `c17c2e0` (main @ 0.1.0); Devin DeepWiki (`597d9c7c`, generated 2026-06-19T03:47:17.686283) — [DeepWiki page](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/combine-for-AI?branch=main)*
*Former names: repo `NFL-combine-for-AI` → `rmems/combine-for-AI`; package `nfl-combine-for-ai` → `combine-for-ai` (module `nfl_combine_for_ai` → `combine_for_ai`)*
