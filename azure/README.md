# TFS Tri-Engine Suite — Microsoft Azure Marketplace (AKS) Quickstart

Deploy **TFS Container Acceleration (Standard)** and **TFS Tri-Engine Suite - Enterprise** on Azure Kubernetes Service (AKS) as a native Cluster Extension packaged via CNAB Kubernetes bundles (`v1.1.3+`).

## Live Azure Marketplace Listings
- **Standard Edition ($2.99/hr — 1–7 NVIDIA GPUs):** [View on Microsoft Azure Marketplace](https://marketplace.microsoft.com/en-us/product/2qsoftwareinc1796928282349.tfs-container-acceleration?tab=Overview)
- **Enterprise Edition ($27.00/hr — 8+ NVIDIA GPUs):** [View on Microsoft Azure Marketplace](https://marketplace.microsoft.com/en-us/product/2qsoftwareinc1796928282349.tfs-container-acceleration-enterprise?tab=Overview)

## Prerequisites
- AKS cluster with at least 1 NVIDIA GPU node enabled
- `kubectl` configured for your AKS cluster

## Verification
1. Verify all pods are running inside your extension namespace:

       kubectl get pods -A | grep tfs

2. Run the client-side IPC comparison benchmark included in this repo:

       python3 benchmarks/run_ipc_comparison.py --iterations 10000 --payload-bytes 4096

## Support
Technical Support & Enterprise Inquiries (1 business day response target): `customerservice@2qsoftware.com`
