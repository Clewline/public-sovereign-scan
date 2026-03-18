# Contributing to clewline-scan

Thank you for considering contributing. This document explains how the project
is structured, what help is needed, and how to get started.

---

## Three contribution tracks

### Track 1 — Check authors

The primary engineering work is implementing the scan checks. Each check is a
self-contained function that reads Kubernetes cluster state, evaluates it
against a condition derived from an EU AI Act Article, and returns a structured
result.

**What you need:**
- Go 1.22+
- Familiarity with the Kubernetes API (`client-go`)
- Basic understanding of what the check is testing (documented in the check spec)

**You do not need:**
- Legal expertise
- Prior knowledge of the EU AI Act
- Experience with compliance tooling

Each check has a specification in [`checks/`](checks/) describing exactly what
to test and what finding text to return. The hardest part of writing a check is
already done — you are implementing a clearly defined test.

Start here: issues labelled [`good-first-check`](https://github.com/clewline/sovereign-scan/issues?q=label%3Agood-first-check)

---

### Track 2 — Article reviewers

The tool's credibility depends entirely on the legal-to-technical mapping being
correct. If the mapping is wrong, the tool gives false assurance — which is
worse than no tool.

We need people who can:
- Read Article text and identify whether our control mapping holds
- Point to specific legal language that supports or challenges a mapping
- Flag cases where a mapping is technically correct but legally incomplete
- Identify controls we have missed

**What you need:**
- The ability to read legal text carefully
- Some familiarity with either Kubernetes or EU regulatory frameworks (ideally both)

**You do not need to write any code.**

The mapping is in [`docs/article-mapping.md`](docs/article-mapping.md). Open
a [Discussion](https://github.com/clewline/sovereign-scan/discussions) with the
Article reference in the title if you find an issue.

If you have worked with EU AI Act conformity assessments, notified bodies, or
market surveillance, your input is particularly valuable. Please reach out
directly: sal@clewline.com

---

### Track 3 — Cluster pilots

The alpha CLI needs to be tested against real clusters. Every cluster is
different — distribution, node configuration, existing tooling, AI workload
types. We need to know what the tool misses, what it gets wrong, and what
findings are misleading or unhelpful.

**Particularly useful clusters:**
- k3s (especially on Raspberry Pi or other constrained hardware)
- Talos Linux
- kubeadm on bare metal
- Managed distributions: EKS, GKE, AKS (with the caveat that control plane
  checks are unavailable on managed clusters)
- Clusters already running AI inference workloads (vLLM, Ollama, Triton, etc.)

Use the [pilot issue template](https://github.com/clewline/sovereign-scan/issues/new?template=pilot.md)
to request alpha access and to report findings.

---

## How to write a check

The check interface is documented in [`checks/README.md`](checks/README.md).
The short version:

```go
type CheckResult struct {
    Domain  string  // Human-readable domain name
    Status  Status  // PASS, WARN, FAIL, or SKIP
    Article string  // e.g. "Art. 9", "Art. 15(5)"
    Finding string  // Specific, actionable finding text
    Detail  string  // Optional extended detail
}

type Status int
const (
    PASS Status = iota
    WARN
    FAIL
    SKIP
)
```

A check function has the signature:

```go
func CheckName(ctx context.Context, client kubernetes.Interface) CheckResult
```

It should:
- Read the minimum cluster state needed to evaluate the condition
- Return a `SKIP` result if the check is not applicable (e.g. no AI namespaces detected)
- Return a `FAIL` result with a specific, actionable finding — not a generic message
- Never panic — return an `ERROR` result if the check cannot complete due to an API error or permissions issue. Do not return `FAIL` for a check you could not run.

**Finding text guidelines:**
- Specific, not generic: "47 manual kubectl apply events detected in audit log" not "GitOps not configured"
- Actionable: the reader should know exactly what to fix
- Article-referenced: always include the specific Article and, where relevant, the specific paragraph

---

## Development setup

```bash
git clone https://github.com/clewline/sovereign-scan.git
cd sovereign-scan
go mod tidy
go build ./...
go test ./...
```

Requirements: Go 1.22+, access to a Kubernetes cluster (or a local kind/minikube for testing).

---

## Pull request process

1. Open an issue or comment on an existing one before starting work
2. Fork the repo and create a branch: `git checkout -b check/article-12-falco-coverage`
3. Implement the check with tests
4. Ensure `go test ./...` passes
5. Open a PR referencing the issue

PR titles follow the format: `check: [domain] [Article ref] [brief description]`
Example: `check: log coverage Art. 12 Falco ruleset detection`

---

## What we are not looking for right now

- New Article mappings without discussion first — open a Discussion before
  proposing a new check domain
- UI or dashboard work — the CLI output is intentional
- Cloud-provider-specific integrations — the tool should work against the
  Kubernetes API, not cloud-specific APIs
- Documentation improvements that change the substance of the Article mapping
  without discussion

---

## Code of conduct

Standard Linux Foundation contributor covenant. Be specific, be honest, be
direct. If a mapping is wrong, say so with the Article text that shows it.
If a check is inadequate, show the gap.

---

## Questions

Open a [Discussion](https://github.com/clewline/sovereign-scan/discussions)
or join `#clewline-scan` on CNCF Slack.
