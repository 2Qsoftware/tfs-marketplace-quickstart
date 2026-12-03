# Security Policy

## Supported Versions

| Version | Supported | Distribution Channel |
| :--- | :--- | :--- |
| `1.0.x` (`ngc-multiarch-std-v1.2`) | Yes | AWS Marketplace / Private ECR |

## Security Architecture

- **100% Air-Gapped Customer VPC Execution:** All TFS Tri-Engine container images execute strictly inside your private AWS VPC subnet with zero customer payload, weight, or tensor egress.
- **Control-Plane-Only Metering:** Hourly metering communicates solely with the AWS Marketplace Metering Service over TLS 1.2+ (`RegisterUsage`) using least-privilege IAM permissions.
- **Immutable Multi-Arch Artifacts:** Container images (`linux/amd64` and `linux/arm64`) are scanned via Amazon ECR vulnerability scanning prior to publication.

## Reporting a Vulnerability

If you discover a security issue in this benchmark harness or TFS Tri-Engine Suite container images, please report it privately to **engineering@2qsoftware.com** before public disclosure. We acknowledge security reports within 2 business days.
