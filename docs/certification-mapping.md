# Certification mapping

This lab was built while studying for AWS SAA-C03. Each phase also covers topics from other exams. More marks mean the
phase covers more of that exam. The AZ-204 column names the Azure service that does the same job; nothing was built on Azure.

| Phase | CLF | SAA | Cloud+ | CCSP | AZ-204 (concepts only) |
|---|---|---|---|---|---|
| 00 Organization, policies, Identity Center | ✓ | ✓✓ | ✓ | ✓✓ | Management Groups, Policy, Entra ID |
| 01 Audit and security baseline | ✓ | ✓✓ | ✓ | ✓✓✓ | Defender, Activity Log, Sentinel |
| 02 Workload: private networks, secrets, IAM | ✓ | ✓✓✓ | ✓✓ | ✓✓ | Container Apps, Private Endpoint, Key Vault |
| 03 Standby region (pilot light) | | ✓✓✓ | ✓✓ | ✓ | Site Recovery, Traffic Manager, Cosmos DB |
| 04 Edge: CloudFront, WAF, Cognito | ✓ | ✓✓ | ✓ | ✓✓ | Front Door, WAF, Entra External ID |
| 05 Write-up and 6 R's | ✓ | ✓ | ✓✓ | ✓ | General migration concepts |
| 06 Cost controls | ✓✓ | ✓ | ✓ | | Cost Management, Functions |
| 07 CI/CD: OIDC, static pull request check, manual apply | ✓ | ✓✓ | ✓ | ✓✓ | GitHub Actions, Entra federation |

The Azure services are compared in [azure-equivalents.md](azure-equivalents.md). Controls from SOC 2, ISO 27001 and the
AWS Well-Architected Framework are in [06-compliance-mapping.md](06-compliance-mapping.md).
