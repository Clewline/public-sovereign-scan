# Check interface specification

This document defines the interface for `clewline scan` checks and explains
how to write one.

---

## Overview

Each check is a self-contained function that:

1. Reads one or more Kubernetes resources via the API
2. Evaluates them against a condition derived from an EU AI Act Article
3. Returns a `CheckResult`

Checks are independent — they do not share state. The scan runner executes
them concurrently.

---

## CheckResult type

```go
// Status represents the outcome of a check.
type Status int

const (
    PASS Status = iota // Control is in place and verified
    WARN               // Partial implementation or unverified state
    FAIL               // Control is absent or misconfigured
    SKIP               // Check is not applicable to this cluster
    ERROR              // Check could not complete (API error, permissions, etc.)
)

func (s Status) String() string {
    switch s {
    case PASS:  return "✓ PASS"
    case WARN:  return "~ WARN"
    case FAIL:  return "✗ FAIL"
    case SKIP:  return "  SKIP"
    case ERROR: return "! ERROR"
    default:    return "UNKNOWN"
    }
}

// CheckResult is the output of a single check.
type CheckResult struct {
    // Domain is the human-readable check name shown in scan output.
    // Example: "GitOps enforce mode"
    Domain string

    // Status is the outcome: PASS, WARN, FAIL, SKIP, or ERROR.
    Status Status

    // Article is the EU AI Act Article this check maps to.
    // Example: "Art. 9", "Art. 15(5)"
    Article string

    // Finding is the specific, actionable finding text shown in scan output.
    // For FAIL/WARN: what is wrong and what to fix.
    // For PASS: what was verified.
    // For SKIP: why the check does not apply.
    // For ERROR: what prevented the check from completing.
    // Should be under 120 characters for terminal display.
    Finding string

    // Detail is optional extended detail for verbose output or JSON reports.
    // Can be multi-line. Not shown in default terminal output.
    Detail string

    // Remediation is optional guidance on how to fix a FAIL or WARN result.
    // Shown in verbose output and JSON reports.
    Remediation string
}
```

---

## Check function signature

```go
// Check is the function type all checks must implement.
type Check func(ctx context.Context, client kubernetes.Interface) CheckResult
```

A check receives:
- `ctx`: a context with a reasonable timeout (default 30s)
- `client`: a Kubernetes client with read-only access to the cluster

It returns a single `CheckResult`.

---

## Check registration

Checks are registered in `checks/registry.go`:

```go
var Registry = []CheckDef{
    {
        ID:      "gitops-enforce-mode",
        Domain:  "GitOps enforce mode",
        Article: "Art. 9",
        Fn:      gitops.CheckEnforceMode,
    },
    // ... more checks
}
```

To add a new check:
1. Create a new file in the appropriate subdirectory (e.g. `checks/gitops/enforce_mode.go`)
2. Implement the check function
3. Add it to the registry in `checks/registry.go`
4. Add tests in `checks/gitops/enforce_mode_test.go`

---

## Writing a check

### Minimal example

```go
package gitops

import (
    "context"

    "k8s.io/client-go/kubernetes"
    "github.com/clewline/sovereign-scan/pkg/check"
)

// CheckEnforceMode verifies that GitOps enforce mode is active.
// Maps to EU AI Act Article 9 — risk management system.
//
// A cluster managed by a GitOps controller in enforce mode provides a
// technically verifiable, continuous record of all resource changes —
// satisfying Article 9's requirement for a documented, iterative risk
// management process.
func CheckEnforceMode(ctx context.Context, client kubernetes.Interface) check.CheckResult {
    // Check for ArgoCD or Flux controller
    // ...

    // If no GitOps controller found
    return check.CheckResult{
        Domain:  "GitOps enforce mode",
        Status:  check.FAIL,
        Article: "Art. 9",
        Finding: "No GitOps controller detected. All cluster state is managed manually.",
        Detail:  "ArgoCD and Flux were checked. Neither is running in the cluster.",
        Remediation: "Deploy ArgoCD or Flux and migrate cluster configuration to a " +
            "Git repository. Enable enforce/self-heal mode to prevent manual mutations.",
    }
}
```

### Guidelines

**Return SKIP when the check does not apply:**
```go
// If no AI namespaces are detected, inference-specific checks should skip
if len(aiNamespaces) == 0 {
    return check.CheckResult{
        Domain:  "AI workload log coverage",
        Status:  check.SKIP,
        Article: "Art. 12",
        Finding: "No AI namespaces detected. Label namespaces with " +
            "clewline.dev/ai-namespace: 'true' to enable AI-specific checks.",
    }
}
```

**Return ERROR for API failures, not FAIL:**
```go
pods, err := client.CoreV1().Pods(namespace).List(ctx, metav1.ListOptions{})
if err != nil {
    return check.CheckResult{
        Domain:  "Falco deployment",
        Status:  check.ERROR,
        Article: "Art. 12",
        Finding: "Could not list pods: " + err.Error(),
    }
}
```

**Finding text must be specific:**

Good: `"3 service accounts with cluster-admin in AI namespaces: ml-prod/inference-sa, ml-prod/trainer-sa, ml-staging/default"`

Bad: `"RBAC is misconfigured"`

**Never panic.** A panicking check crashes the whole scan. Use error returns.

---

## AI namespace detection

The scanner identifies "AI namespaces" — namespaces that contain AI inference
or training workloads — using a label:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: ml-prod
  labels:
    clewline.dev/ai-namespace: "true"
```

Checks that are AI-workload-specific should skip if no AI namespaces are
labelled. Checks that apply cluster-wide (etcd encryption, GitOps state) run
regardless.

The helper function `ai.GetNamespaces(ctx, client)` returns labelled AI
namespaces.

---

## Testing

Each check should have a test that covers:
- The PASS case (cluster state that satisfies the control)
- The FAIL case (cluster state that does not)
- The SKIP case if applicable
- Error handling for API failures

Use `k8s.io/client-go/kubernetes/fake` for unit tests:

```go
func TestCheckEnforceMode_NoController(t *testing.T) {
    client := fake.NewSimpleClientset()
    result := CheckEnforceMode(context.Background(), client)

    if result.Status != check.FAIL {
        t.Errorf("expected FAIL, got %s", result.Status)
    }
    if result.Article != "Art. 9" {
        t.Errorf("expected Art. 9, got %s", result.Article)
    }
}
```

---

## Specified checks (not yet implemented)

These checks are specified and ready to implement. Each has a corresponding
`good-first-check` issue.

| Check ID | Domain | Article | Complexity |
|---|---|---|---|
| `gitops-enforce-mode` | GitOps enforce mode | Art. 9 | Medium |
| `etcd-encryption` | etcd encryption at rest | Art. 10 | Low |
| `rbac-ai-namespaces` | RBAC least privilege | Art. 10 | Medium |
| `falco-deployment` | Falco in AI namespaces | Art. 12 | Low |
| `log-retention` | 6-month log retention | Art. 12/19 | Medium |
| `disclosure-labels` | AI disclosure labels | Art. 13 | Low |
| `admission-enforce-mode` | Kyverno enforce mode | Art. 13 | Low |
| `scale-to-zero` | Human oversight kill-switch | Art. 14 | Medium |
| `image-signing` | Cosign image signing | Art. 15 | Medium |
| `image-digest-pinning` | Image digest pinning | Art. 15 | Low |
| `confidential-nodes` | TEE-enabled nodes | Art. 15(5) | High |
| `etcd-backup` | etcd backup configured | Art. 16 | Low |
| `gitops-signed-commits` | GitOps as QMS | Art. 17 | Medium |

**Complexity guide:**
- Low: single API call, straightforward condition
- Medium: multiple API calls, namespace-scoped logic
- High: requires node feature detection or external API calls

---

## Questions

Open an issue or ask in `#clewline-scan` on CNCF Slack.
