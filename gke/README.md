# TFS Tri-Engine Suite — Google Kubernetes Engine (GKE) Quickstart

Deploy **TFS Tri-Engine Suite** (Standard & Enterprise) on Google Kubernetes Engine (GKE) using containers hosted in Google Artifact Registry (`us-docker.pkg.dev/tfs-marketplace-producer/tfs-suite`).

## Sizing Tiers & Pricing
- **Standard Edition ($2.99/hr — 1–7 GPUs):** `g2-standard-4` (1x NVIDIA L4 GPU, 100 GiB `pd-balanced`) — `$2,182.70/mo` license at 730 hrs
- **Enterprise Edition ($27.00/hr — 8+ GPUs):** `g2-standard-96` (8x NVIDIA L4 GPUs, 500 GiB `pd-balanced`) — `$19,710.00/mo` license at 730 hrs

## Prerequisites
- GKE cluster (Standard or Autopilot) with NVIDIA GPU nodes enabled
- `kubectl` configured for your cluster

## Deploy
1. Apply the namespace, `ubbagent` metering configuration, and deployment:

       kubectl apply -f gke/tfs-tri-engine-suite.yaml

2. Verify all 3 containers (`tfs-engine`, `tfs-dpu-engine`, `ubbagent`) are running:

       kubectl get pods -n tfs-system -o wide

3. Confirm `tfs-dpu-engine` startup (automatically detects NVIDIA BlueField/DOCA hardware or falls back to non-destructive software passthrough mode):

       kubectl logs -n tfs-system -l app=tfs-tri-engine-suite -c tfs-dpu-engine --tail=20

## Support
Technical Support & Enterprise Inquiries (1 business day response target): `customerservice@2qsoftware.com`
