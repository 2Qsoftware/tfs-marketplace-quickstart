# Security Policy

## Supported Versions

| Version | Supported | Distribution Channel |
| :--- | :--- | :--- |
| `1.0.x` (`ngc-multiarch-std-v1.2`) | Yes | AWS Marketplace / Private ECR |
| `1.1.11` (Standard) | Yes | Microsoft Azure Marketplace / ACR (`twoqsoftwareacr`) |
| `1.1.10` (Enterprise) | Yes | Microsoft Azure Marketplace / ACR (`twoqsoftwareacr`) |
| `1.1.x` (GKE) | Yes | Google Cloud Marketplace (In Validation) / Artifact Registry |

## Security Architecture
- **Customer-Controlled Execution Boundary:** All TFS Tri-Engine container images execute strictly inside your private VPC/VNet cluster with zero customer payload, weight, or tensor egress. For strict air-gapped environments, apply a Kubernetes `NetworkPolicy` blocking outbound egress in `tfs-system`.
- **Control-Plane-Only Metering:** Hourly metering communicates solely with the cloud provider's native metering service (AWS Marketplace `RegisterUsage`, Azure Managed Applications/Extensions, or GCP `ubbagent`) over TLS 1.2+ using least-privilege permissions.
- **Immutable Multi-Arch Artifacts:** Container images (`linux/amd64` and `linux/arm64`) are scanned via cloud registry vulnerability scanning prior to publication.

## Reporting a Vulnerability
If you discover a security issue in this benchmark harness or TFS Tri-Engine Suite container images, please report it privately to `engineering@2qsoftware.com` before public disclosure. We acknowledge security reports within 2 business days.
