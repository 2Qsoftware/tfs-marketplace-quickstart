- Copyright © 2026 2Q Software Inc. All rights reserved.
- U.S. Patent Pending — 2Q Software Inc.
 
- NOTICE: All information contained herein is, and remains the property of 2Q Software Inc.
- The intellectual and technical concepts contained herein are proprietary to 2Q Software Inc.
- Dissemination of this information or reproduction of this material is strictly forbidden unless prior written permission is obtained from 2Q Software Inc.



# TFS Tri-Engine Suite — Multi-Cloud Marketplace Quickstart (AWS, Azure & GCP)

**TFS Tri-Engine Suite** by **2Q Software Inc.** is a multi-architecture (`linux/amd64` and `linux/arm64`), VPC/VNet-isolated container acceleration utility for NVIDIA GPU and DPU clusters across **AWS**, **Microsoft Azure (AKS)**, and **Google Cloud (GKE)**.

Designed as a drop-in runtime accelerator requiring **zero application code changes**, TFS eliminates container IPC serialization overhead, expands effective GPU memory capacity, and offloads PCIe interconnect congestion across **Amazon EKS**, **Amazon ECS**, **Azure Kubernetes Service (AKS)**, **Google Kubernetes Engine (GKE)**, and self-managed Kubernetes clusters.

---

## Speed, Time, Cloud Cost & Data Center Energy Impact

Modern 8-GPU servers draw **8 kW to 14+ kW** continuously, and rack-scale Blackwell/Rubin deployments exceed **120 kW per rack**. When high-density GPUs stall waiting on millisecond TCP/gRPC serialization, host CPU packet parsing, or HBM capacity limits, organizations pay full cloud rates and burn full electrical power for idle silicon.

| Dimension                     | Standard Container Stack (TCP/gRPC + Unoptimized PCIe/HBM)        | With TFS Tri-Engine Suite (Drop-In Runtime)                                          |
| :---                          | :---                                                              | :---                                                                                 |
| **Control-Plane IPC Speed**   | Millisecond-scale (`ms`) serialization & network stack overhead   | **`~28 µs` deterministic IPC** (`35,000+ ops/sec`, **>95% latency reduction**)       |
| **Effective GPU Memory**      | Native physical HBM ceiling (forces multi-node over-provisioning) | **Up to `4.0x` HBM payload expansion** (fits larger workloads on fewer GPUs)         |
| **PCIe Interconnect Load**    | Host CPU bound on packet parsing & uncompressed transfers         | **Up to `72.73%` PCIe bus traffic reduction** via BlueField-3 DPU offload.           |
| **Job Completion Time**       | Extended wall-clock runtimes due to GPU stall cycles              | **Faster training & inference completion** in significantly fewer GPU-hours          |
| **User Cloud Spend (FinOps)** | Paying full hourly rates across over-provisioned GPU nodes        | **Proportional cloud compute & CapEx reduction** by extracting more work per GPU-hour |
| **Electricity & Environment** | High kWh draw and cooling load during stalled compute cycles      | **Lower kWh electricity consumption & Scope 2/3 carbon footprint** per job completed |

- **Customer-Controlled VPC/VNet Execution:** Executes inside your private cloud cluster with zero customer payload egress, supporting enterprise data sovereignty and sustainability reporting mandates (such as EU CSRD and Energy Efficiency Directive goals). For strict air-gapped clusters, apply a Kubernetes `NetworkPolicy` blocking outbound egress in `tfs-system`.

---

## Benchmark Reproducibility & Measurement Tiers

To ensure transparent verification without exposing proprietary engine internals, 2Q Software Inc. reports performance across two clearly separated measurement tiers:

1. **Tier 1 — Native Compiled Runtime Telemetry (`~28 µs` C-ABI IPC | `35,000+ ops/sec` | `4.0x` HBM Expansion | `72.73%` PCIe Offload):**  
   Measured directly at the compiled C-ABI runtime boundary inside the Marketplace container on NVIDIA GPU/DPU hardware, eliminating language-runtime serialization overhead.
2. **Tier 2 — Open-Source Python Client Harness (`benchmarks/run_ipc_comparison.py`):**  
   Provided in pure, auditable Python 3 so engineers and reviewers can independently verify relative transport speedup (TCP/JSON loopback vs. local binary IPC) on any supported cloud instance. Because CPython adds ~15–25 µs of interpreter overhead per call, absolute Python-client round-trip times reflect user-space Python execution rather than native compiled C-ABI speed.

---
## Available Cloud Marketplace Listings

Deploy **TFS Tri-Engine Suite** directly through your existing cloud billing account with zero application code changes:

| Cloud Provider | Edition | Starting Price | Link |
| :--- | :--- | :--- | :--- |
| **AWS Marketplace** (7-Day Free Trial) | Enterprise (Hopper, Blackwell & Rubin Edition) | Starting at $27.00/hr | [View on AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-e6wu4saw6ejzu) |
| **AWS Marketplace** (7-Day Free Trial) | Standard (Container Acceleration for GPU & DPU) | Starting at $2.99/hr | [View on AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-lpfjogdd2khby) |
| **Microsoft Azure Marketplace** | Enterprise `1.1.10` (Hopper, Blackwell & Rubin Edition) | Starting at $27.00/hr | [View on Azure Marketplace](https://marketplace.microsoft.com/en-us/product/2qsoftwareinc1796928282349.tfs-container-acceleration-enterprise?tab=Overview) |
| **Microsoft Azure Marketplace** | Standard `1.1.11` (Container Acceleration) | Starting at $2.99/hr | [View on Azure Marketplace](https://marketplace.microsoft.com/en-us/product/2qsoftwareinc1796928282349.tfs-container-acceleration?tab=Overview) |
| **Google Cloud Marketplace** (In Validation) | Standard & Enterprise (`1.1.x`, GKE) | $2.99/hr & $27.00/hr | [View GKE Quickstart](gke/README.md) |

- **Executive Brief & Multi-Cloud Hub:** [marketplaces.2qsoftware.com](https://marketplaces.2qsoftware.com)
- **Azure AKS Quickstart (`1.1.11` / `1.1.10` + Pre-Flight Check):** See [`azure/README.md`](azure/README.md)
- **Google Cloud GKE Quickstart (`1.1.x`):** See [`gke/README.md`](gke/README.md)
- **Security Policy:** See [`SECURITY.md`](SECURITY.md)

---

## Quickstart Verification Workflow

1. **Subscribe & Launch via Cloud Marketplace:**
   - **AWS Marketplace:** Subscribe to either edition (7-day free trial) and follow the private **Launch / Usage Instructions** in your AWS Marketplace Console to start the runtime container.
   - **Microsoft Azure Marketplace (AKS `1.1.11` / `1.1.10`):** Follow [`azure/README.md`](azure/README.md) (includes the automated `nvidia.com/gpu` pre-flight check, `TFS_IPC_DIR=/dev/shm/tfs`, and ports `50051/TCP` & `8080/TCP`).
   - **Google Cloud Marketplace (GKE `1.1.x`):** Follow [`gke/README.md`](gke/README.md).
2. **Run the Client-Side IPC Comparison Benchmark:** Once the TFS runtime container is active on the host, run:
   `python3 benchmarks/run_ipc_comparison.py --iterations 10000 --payload-bytes 4096`

## Support & Enterprise Inquiries

- **Technical Support:** `customerservice@2qsoftware.com`
- **Enterprise Multi-Node Private Offers:** `rupen@2qsoftware.com`
