# TFS Tri-Engine Suite — Microsoft Azure Marketplace (AKS) Quickstart

Deploy **TFS Container Acceleration (Standard `1.1.11`)** and **TFS Tri-Engine Suite - Enterprise (`1.1.10`)** on Azure Kubernetes Service (AKS) as a native Cluster Extension packaged via CNAB Kubernetes bundles.

## Live Azure Marketplace Listings
- **Standard Edition ($2.99/hr — 1–7 NVIDIA GPUs, `1.1.11`):** [View on Microsoft Azure Marketplace](https://marketplace.microsoft.com/en-us/product/2qsoftwareinc1796928282349.tfs-container-acceleration?tab=Overview)
- **Enterprise Edition ($27.00/hr — 8+ NVIDIA GPUs, `1.1.10`):** [View on Microsoft Azure Marketplace](https://marketplace.microsoft.com/en-us/product/2qsoftwareinc1796928282349.tfs-container-acceleration-enterprise?tab=Overview)

## Prerequisites (Required Before Deploying From Azure Marketplace)
1. **AKS cluster with an NVIDIA GPU user node pool** labeled `workload=tfs-gpu` and tainted `sku=gpu:NoSchedule` (alongside a standard system node pool).
2. **`kubectl` configured** for your AKS cluster.
3. **GPU Device Plugin:** Either enable an **AKS-managed GPU node pool** (`--enable-managed-gpu=true`) or pre-arm the **NVIDIA device plugin (`v0.17.1`)** before installing the Marketplace Cluster Extension. Both releases include an **automated pre-flight Helm hook** (`[nvidia.com/gpu](https://nvidia.com/gpu)`) that fails fast with an actionable fix message if no allocatable GPUs are detected:

~~~bash
kubectl apply -f [https://raw.githubusercontent.com/NVIDIA/k8s-device-plugin/v0.17.1/deployments/static/nvidia-device-plugin.yml](https://raw.githubusercontent.com/NVIDIA/k8s-device-plugin/v0.17.1/deployments/static/nvidia-device-plugin.yml)
kubectl -n kube-system patch daemonset nvidia-device-plugin-daemonset --type='strategic' -p '{
  "spec": {
    "template": {
      "spec": {
        "nodeSelector": {"workload": "tfs-gpu"},
        "tolerations": [{"key": "sku", "operator": "Equal", "value": "gpu", "effect": "NoSchedule"}]
      }
    }
  }
}'
kubectl -n kube-system rollout status daemonset/nvidia-device-plugin-daemonset
~~~

## Verification
1. Confirm `tfs-cuda-engine` and `tfs-dpu-engine` init containers exit `0` and `tfs-engine` is `1/1 Running` across your GPU nodes:

~~~bash
kubectl get pods -n tfs-system -o wide
~~~

2. Verify the shared-memory IPC path (`TFS_IPC_DIR=/dev/shm/tfs`) and live Service endpoints (`50051/TCP` gRPC, `8080/TCP` HTTP):

~~~bash
kubectl get svc,ep -n tfs-system -o wide
POD=$(kubectl get pods -n tfs-system -o jsonpath='{.items[0].metadata.name}')
kubectl exec -n tfs-system "$POD" -c tfs-engine -- sh -c 'ls -la /dev/shm/tfs; env | grep -E "TFS_EDITION_TIER|TFS_IPC_DIR"'
~~~

3. Run the client-side IPC comparison benchmark included in this repo:

~~~bash
python3 benchmarks/run_ipc_comparison.py --iterations 10000 --payload-bytes 4096
~~~

## Validation Scope (Preview vs. Hardware Targets)
- **Verified on AKS `Standard_NC4as_T4_v3` (Turing T4, 2-node pool):** Cluster Extension `Succeeded`, 2-node horizontal spread, pod-delete self-healing, `initContainers` (`tfs-cuda-engine`, `tfs-dpu-engine`) `exit 0` with zero `tfs-engine` restarts, pinned ACR image digest, `TFS_IPC_DIR=/dev/shm/tfs`, and internal DNS resolution on ports `50051/TCP` and `8080/TCP`.
- **Architecture targets / self-test metrics (pending dedicated hardware runs):** ~28 µs C-ABI IPC latency, 4.0x HBM expansion & `0x10DE` silicon attestation under external load, 72.73% PCIe traffic reduction via BlueField-3/DOCA, and Hopper/Blackwell/Vera Rubin parity. Customers running air-gapped clusters should apply a Kubernetes `NetworkPolicy` blocking outbound egress in `tfs-system`.

## Support
Technical Support & Enterprise Inquiries (1 business day response target): `customerservice@2qsoftware.com`
