<!-- DeepWiki source=rmems/combine-for-AI branch=main locale=en commit=597d9c7c generated_at=2026-06-19T03:47:17.686283 -->
<!-- Mirrored into GitHub wiki by Grok Build: Grok 4.5 (high); Devin DeepWiki https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/combine-for-AI?branch=main -->

# Hardware Telemetry

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [benchmarks/telemetry.py](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/telemetry.py)
- [docs/ARCHITECTURE.md](https://github.com/rmems/combine-for-AI/blob/main/docs/ARCHITECTURE.md)

</details>



The hardware telemetry subsystem provides a comprehensive view of the execution environment during model benchmarking. It captures static system properties (CPU, RAM, OS), dynamic GPU performance metrics, and specialized neuromorphic/routing metrics. This data is enriched with upstream artifacts from the **Corinth Canal** and **Myelin Accelerator** projects to provide a unified snapshot of hardware state and model efficiency.

[docs/ARCHITECTURE.md:50-52](https://github.com/rmems/combine-for-AI/blob/main/docs/ARCHITECTURE.md)

## Subsystem Overview

The telemetry system is designed to be cross-platform and non-intrusive. It relies on a "soft-fail" strategy where missing dependencies (like `pynvml` or `psutil`) or unavailable hardware (non-NVIDIA GPUs) result in `None` values rather than system crashes.

### Core Components

*   **System Snapshot**: Captures the base hardware and software environment.
*   **GPU Metrics**: Real-time utilization, power, and thermal data.
*   **Routing Metrics**: Domain-specific metrics for SAAQ (Sparsity-Aware Adaptive Quantization) and neuromorphic architectures.
*   **Upstream Integration**: Logic to merge external telemetry data from specialized hardware accelerators.

### Telemetry Data Flow

The following diagram illustrates how raw hardware data and upstream JSON artifacts are transformed into the final telemetry reports.

**Telemetry Collection and Enrichment Pipeline**
```mermaid
graph TD
    subgraph "Hardware Space"
        OS["Operating System"]
        NV["NVIDIA Driver / NVML"]
        CPU["CPU / RAM (psutil)"]
    end

    subgraph "Code Entity Space: benchmarks/telemetry.py"
        CS["collect_system_snapshot()"]
        CG["collect_gpu_metrics()"]
        TS["TelemetrySnapshot (Class)"]
    end

    subgraph "Upstream Space"
        CC["CorinthCanalArtifact"]
        MA["MyelinAcceleratorArtifact"]
    end

    OS --> CS
    NV --> CS
    NV --> CG
    CPU --> CS

    CS --> TS
    CG --> TS
    
    CC -- "merge_upstream_artifacts()" --> TS
    MA -- "merge_upstream_artifacts()" --> TS

    TS -- "telemetry_to_dict()" --> JSON["<run_id>.telemetry.json"]
    TS -- "telemetry_to_row()" --> CSV["benchmark_report.csv"]
```
Sources: [benchmarks/telemetry.py:12-64](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/telemetry.py), [benchmarks/telemetry.py:70-100](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/telemetry.py), [benchmarks/telemetry.py:270-305](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/telemetry.py)

---

## Telemetry Collection and Serialization

The primary interface for capturing state is `collect_telemetry_snapshot()`. This function aggregates data into the `TelemetrySnapshot` dataclass. For persistence, the system uses a flattening logic that prefixes all hardware fields with `telemetry_` to avoid namespace collisions with benchmark accuracy metrics.

### Key Data Structures
| Class | Responsibility | File Reference |
| :--- | :--- | :--- |
| `SystemSnapshot` | CPU, RAM, OS, Python, and CUDA versions. | [benchmarks/telemetry.py:13-26](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/telemetry.py) |
| `GPUMetrics` | Per-GPU utilization, memory, temp, and clocks. | [benchmarks/telemetry.py:29-41](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/telemetry.py) |
| `RoutingMetrics` | Entropy, spike density, and latent stability. | [benchmarks/telemetry.py:44-52](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/telemetry.py) |
| `TelemetrySnapshot` | The root container for all telemetry data. | [benchmarks/telemetry.py:55-64](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/telemetry.py) |

For a deep dive into the collection logic, fallback chains (e.g., `nvidia-smi` vs `nvcc`), and serialization formats, see **[Telemetry Collection and Serialization](4.1-Telemetry-Collection-and-Serialization)**.

---

## Upstream Artifact Integration

The telemetry subsystem is capable of ingesting performance data from external sources. This is specifically used to integrate metrics from the **Corinth Canal** (SAAQ research) and **Myelin Accelerator** (custom hardware) projects.

### Integration Mechanism
The system defines Pydantic-style classes to parse upstream JSON files and merge them into the local snapshot. This allows the final report to include hardware-specific counters (like `kernel_occupancy` or `vram_bandwidth_gbps`) that are not available through standard system APIs.

**Artifact to Telemetry Mapping**
```mermaid
classDiagram
    class TelemetrySnapshot {
        +SystemSnapshot system
        +RoutingMetrics routing
        +float kernel_occupancy
        +float vram_bandwidth_gbps
    }
    class CorinthCanalArtifact {
        +float routing_entropy
        +float spike_density
        +from_file(path)
    }
    class MyelinAcceleratorArtifact {
        +float kernel_occupancy
        +float vram_bandwidth_gbps
        +from_dict(data)
    }

    CorinthCanalArtifact ..> TelemetrySnapshot : "updates routing fields"
    MyelinAcceleratorArtifact ..> TelemetrySnapshot : "updates hardware counters"
```
Sources: [benchmarks/telemetry.py:236-268](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/telemetry.py), [docs/ARCHITECTURE.md:65-67](https://github.com/rmems/combine-for-AI/blob/main/docs/ARCHITECTURE.md)

For details on the expected schemas for these artifacts and the merge logic, see **[Upstream Artifact Integration (Corinth Canal and Myelin Accelerator)](4.2-Upstream-Artifact-Integration-Corinth-Canal-and-Myelin-Accelerator)**.

---

## Persistence and Reporting

Telemetry is persisted in two ways:
1.  **Dedicated JSON**: A full, hierarchical dump is saved to `reports/telemetry/<run_id>.telemetry.json`. [docs/ARCHITECTURE.md:87](https://github.com/rmems/combine-for-AI/blob/main/docs/ARCHITECTURE.md)
2.  **Flattened CSV/JSON**: Telemetry fields are flattened into the main benchmark results with a `telemetry_` prefix (e.g., `telemetry_sys_memory_total_gb`). [docs/ARCHITECTURE.md:82-85](https://github.com/rmems/combine-for-AI/blob/main/docs/ARCHITECTURE.md)

Sources: [benchmarks/telemetry.py:313-330](https://github.com/rmems/combine-for-AI/blob/main/benchmarks/telemetry.py), [docs/ARCHITECTURE.md:80-88](https://github.com/rmems/combine-for-AI/blob/main/docs/ARCHITECTURE.md)

---

*Last updated: 2026-09-16*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: package tip `c17c2e0` (main @ 0.1.0); Devin DeepWiki (`597d9c7c`, generated 2026-06-19T03:47:17.686283) — [DeepWiki page](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/combine-for-AI?branch=main)*
*Former names: repo `NFL-combine-for-AI` → `rmems/combine-for-AI`; package `nfl-combine-for-ai` → `combine-for-ai` (module `nfl_combine_for_ai` → `combine_for_ai`)*
