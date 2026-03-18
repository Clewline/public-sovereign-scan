# clewline-scan

**Open source CLI that verifies whether your Kubernetes cluster technically satisfies EU AI Act Articles 9–17.**

Not whether you have documentation claiming it does. Whether the infrastructure actually delivers the controls the regulation requires.

---

## The problem

August 2, 2026 is the EU AI Act enforcement date for high-risk AI system obligations. Every compliance platform in this market helps you write documentation. Nobody has built the tool that verifies whether your infrastructure behind the documentation actually holds.

Article 12 requires *automatic* event logging — not documentation asserting that logging exists. Article 15 requires resilience against confidentiality attacks — not a policy document. Article 9 requires a continuous, iterative risk management system — which maps directly to GitOps enforce mode if you know how to read it.

This tool reads your cluster and tells you, specifically, where it fails each Article. It is the tool you run before a conformity assessment body arrives.

---

## Quick start

> **Alpha — CLI not yet published.** Star and watch this repo to be notified when the first release ships. In the meantime, [contribute to building it](#contributing).

When the alpha releases, installation will be:

```bash
curl -sSL https://get.clewline.dev | sh
clewline scan
clewline scan --verbose          # full detail
clewline scan --output json      # machine-readable for CI/CD
```

> The repo currently contains the specification, Article mapping, and check interface. Go source is added as checks are implemented.

---

## What it checks

Each check maps to a specific EU AI Act Article obligation. The tool verifies infrastructure state — not documentation.

| Domain | Article | Status |
|---|---|---|
| GitOps enforce mode | Art. 9 | 🔨 In progress |
| etcd encryption at rest | Art. 10 | 🔨 In progress |
| RBAC least privilege (AI namespaces) | Art. 10 | 🔨 In progress |
| AI workload log coverage (Falco) | Art. 12 | 🔨 In progress |
| Log retention (6-month minimum) | Art. 12/19 | 📋 Specified |
| Admission control (disclosure labels) | Art. 13 | 📋 Specified |
| Human oversight kill-switch | Art. 14 | 📋 Specified |
| Image signing (Cosign) | Art. 15 | 📋 Specified |
| Image digest pinning | Art. 15 | 📋 Specified |
| Admission policy (enforce mode) | Art. 15 | 📋 Specified |
| Confidential nodes (TEE) | Art. 15(5) | 📋 Specified |
| Annex IV evidence generatable | Art. 16 | 📋 Specified |
| GitOps as QMS | Art. 17 | 📋 Specified |

**Key:** 🔨 In progress · 📋 Specified, not yet implemented · ✅ Complete

The full Article-to-infrastructure mapping, with legal citations, is in [`docs/article-mapping.md`](docs/article-mapping.md).

---

## Example output

```
clewline scan v0.1.0-alpha
Scanning cluster: k8s.example.org
Kubernetes: v1.29.4  |  Nodes: 3  |  AI namespaces detected: 2

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 DOMAIN                          STATUS   ARTICLE  FINDING
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 GitOps enforce mode             ✗ FAIL   Art. 9   Manual kubectl apply events
                                                   detected in audit log (47).
 etcd encryption at rest         ✗ FAIL   Art. 10  EncryptionConfig not present.
 AI workload log coverage        ✗ FAIL   Art. 12  Namespace 'ml-prod': no Falco.
 Image signing (Cosign)          ✓ PASS   Art. 15  All images verified.
 Admission control (Kyverno)     ~ WARN   Art. 13  Not in Enforce mode.
 RBAC least privilege            ✗ FAIL   Art. 10  3 service accounts with
                                                   cluster-admin in AI namespaces.
 Confidential nodes (TEE)        ✗ FAIL   Art. 15  Inference workloads not on
                                                   TEE-enabled nodes.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 RESULT: 1 PASS  1 WARN  5 FAIL
 Conformity assessment: NOT READY
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## Architecture

The tool is a CLI written in Go. Each check is a self-contained function that:

1. Reads one or more Kubernetes resources via the API
2. Evaluates them against a specific condition
3. Returns a `CheckResult` with status, Article reference, and finding text

See [`checks/README.md`](checks/README.md) for the interface and how to write a check.

The check outputs are composable — the scan result can be rendered to the terminal, written as structured JSON, or (eventually) submitted to the SaaS layer for continuous monitoring.

---

## Contributing

Three ways to help:

**Write checks** — implement the specified checks in Go or Python. No EU AI Act expertise required, just Kubernetes API knowledge. See issues labelled [`good-first-check`](https://github.com/clewline/sovereign-scan/issues?q=label%3Agood-first-check).

**Review the Article mapping** — the legal-to-technical translation is the intellectual core of the tool. If you have read the Act, worked with conformity assessments, or can find text in Articles 9–17 that challenges a control mapping, open a [Discussion](https://github.com/clewline/sovereign-scan/discussions).

**Run a cluster pilot** — test the alpha on your cluster and report what the tool misses, gets wrong, or fails to surface. Especially valuable across different distributions: k3s, Talos, kubeadm, EKS, GKE, AKS. Use the [pilot request template](https://github.com/clewline/sovereign-scan/issues/new?template=pilot.md).

Full contribution guide: [`CONTRIBUTING.md`](CONTRIBUTING.md)

---

## Community

- **CNCF Slack:** `#clewline-scan`
- **Matrix:** `#clewline:matrix.org`
- **Contributor call:** Tuesdays 16:00 UTC

---

## Background

This tool is maintained by [Clewline](https://clewline.com) — technical advisory across AI governance, digital sovereignty, and open source security.

The Article-to-infrastructure mapping originates from *Code, Chips and Control: Cybersecurity, Semiconductors, and Digital Sovereignty* and from work within the Linux Foundation Confidential Computing Consortium, where the Article 15(5) confidentiality attack expertise comes from.

---

## License

Apache 2.0. See [`LICENSE`](LICENSE).
