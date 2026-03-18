# EU AI Act — Article 9–17 to Kubernetes Infrastructure Mapping

This document maps the technical obligations of EU AI Act Articles 9–17 for
high-risk AI system providers to specific, verifiable controls in a Kubernetes
cluster.

The mapping is the intellectual core of `clewline scan`. Each row represents
a check the tool implements or is specified to implement. If you believe a
mapping is incorrect, incomplete, or missing an important control, please open
a [Discussion](https://github.com/clewline/sovereign-scan/discussions) with
the Article text and your proposed amendment.

**Legal note.** This document is a technical interpretation of EU AI Act
obligations for the purpose of infrastructure verification tooling. It does
not constitute legal advice. The authoritative text is Regulation (EU)
2024/1689 of the European Parliament and of the Council of 13 June 2024,
published in the Official Journal of the EU on 12 July 2024.

**Enforcement date.** High-risk AI system obligations under Articles 9–17
(Article 6(2), Annex III systems) are binding from **2 August 2026**, per
Article 113(b) and the phased application schedule. The Digital Omnibus
proposal (November 2025) to extend this to December 2027 has not been enacted
at time of writing.

---

## Article 9 — Risk management system

**Legal text (summary):** Providers of high-risk AI systems shall implement
a risk management system consisting of a continuous iterative process run
throughout the entire lifecycle. It shall include identification and analysis
of known and foreseeable risks, estimation and evaluation of risks, adoption
of risk management measures, and testing and validation.

**Key obligation:** The risk management system must be *documented, continuous,
and iterative* — not a one-time assessment.

### Infrastructure mapping

| Control | What to verify | Check implementation |
|---|---|---|
| GitOps enforce mode | Is all cluster state declared in version control and reconciled by a controller? Manual `kubectl apply` events indicate the risk management trail is not reproducible. | Query API server audit log for non-GitOps-sourced resource mutations in AI namespaces |
| Change review policy | Are workload changes reviewed before deployment to production? | Verify GitOps repo has branch protection and required reviews on the production branch |
| Risk event trail | Can you reconstruct the state of any AI workload at any point in the past 12 months from Git history? | Check that the GitOps repo includes resource versions, not just current state |

**Scope note.** "Change review policy" and "Risk event trail" require access to the GitOps repository (branch protection, commit history), not the Kubernetes API. These checks are outside `clewline scan`'s current scope and are noted here for completeness. A future `--gitops` flag with repository API integration may address them.

**Mapping rationale.** Article 9(1) requires "a continuous iterative process
run throughout the entire lifecycle." A GitOps-managed cluster where all
resource changes are committed, reviewed, and reconciled provides a technically
verifiable record of system state over time. A cluster with manual mutations
has no such record — the risk management trail is unauditable.

**Open questions:**
- Does the risk management system requirement extend to the CI/CD pipeline
  that produces container images, or only to the cluster configuration?
- How does this interact with the post-market monitoring obligation in
  Article 72?

---

## Article 10 — Data and data governance

**Legal text (summary):** Training, validation, and testing data sets shall
be subject to data governance and management practices. Data sets shall be
relevant, sufficiently representative, free of errors and complete to the
best extent possible. They shall have appropriate statistical properties for
the intended purpose.

**Key obligations:** Data governance must be documented and enforced
technically, not just in policy. Access to training data must be controlled.
Data quality must be verifiable.

### Infrastructure mapping

| Control | What to verify | Check implementation |
|---|---|---|
| etcd encryption at rest | Are Kubernetes Secrets (which may include data access credentials, API keys, and configuration) encrypted at rest in etcd? | Verify `EncryptionConfiguration` is applied to the API server with a provider other than `identity` for Secrets |
| RBAC for data pipelines | Are service accounts that access training data or AI model inputs scoped to least privilege? | Audit service accounts in AI namespaces for `cluster-admin` or overly broad roles |
| Secret access audit log | Is access to Secrets in AI namespaces logged and retained? | Verify API server audit policy includes read events on Secrets in AI namespaces |
| Data access network policy | Are data pipeline pods restricted from arbitrary network access? | Check for NetworkPolicies in AI namespaces restricting egress to known data sources |

**Mapping rationale.** Article 10 is primarily concerned with training data
quality and governance, which largely occurs outside the production Kubernetes
cluster. However, the operational controls that govern access to the data
infrastructure — credentials, network access, audit logging — are Kubernetes
controls. An unencrypted etcd with broad RBAC is a data governance failure
under Article 10 even if the training pipeline is sound.

**Known gap.** The tool cannot verify the quality or representativeness of
training data — that is a data science problem, not an infrastructure check.
The infrastructure checks here verify that access to data systems is governed
and auditable, which is a necessary but not sufficient condition for Article 10
compliance.

---

## Article 11 — Technical documentation

**Legal text (summary):** Providers of high-risk AI systems shall draw up
technical documentation before the system is placed on the market. The
documentation shall contain the information specified in Annex IV. The
documentation shall be kept up to date.

**Key obligation:** Annex IV technical documentation must exist, be current,
and be producible to authorities on request.

### Infrastructure mapping

| Control | What to verify | Check implementation |
|---|---|---|
| Annex IV generatable from cluster state | Can the Annex IV technical documentation package be generated programmatically from Git history, SBOM chain, and audit logs? | Verify presence of structured workload metadata (labels, annotations) that map to Annex IV fields |
| SBOM attached to AI workload images | Does each AI system container image have a software bill of materials attached as a Cosign attestation? | Query OCI registry for SBOM attestations on images running in AI namespaces |
| Workload version history | Can the exact version of an AI workload running at any given date be reconstructed? | Verify GitOps history is complete and immutable for AI namespace resources |

**Mapping rationale.** Annex IV requires, among other things: a general
description of the AI system, a description of the elements of the AI system
and the process for its development, detailed information about monitoring,
functioning and control, and a description of any change made to the system
through its lifecycle. A well-structured GitOps repository with attached SBOMs
and audit logs contains all of this information — but only if the metadata is
structured to Annex IV fields. An unstructured cluster cannot generate this
documentation automatically.

---

## Article 12 — Record-keeping

**Legal text:** High-risk AI systems shall technically allow for the automatic
recording of events (logs) over the lifetime of the system. The logging
capabilities shall allow for the monitoring of the operation of the high-risk
AI system with a view to detecting events that might result in a risk.
(Article 12(1))

Providers shall keep logs for a period appropriate to the intended purpose,
of at least six months. (Article 19(1))

**Key obligation:** The word "automatically" in Article 12(1) is decisive.
Logs must be captured by the infrastructure, not reconstructed or documented
after the fact.

### Infrastructure mapping

| Control | What to verify | Check implementation |
|---|---|---|
| Falco deployed in AI namespaces | Is runtime event monitoring active for workloads in AI namespaces? | Check for Falco DaemonSet or equivalent in cluster; verify ruleset covers AI workload pods |
| Log aggregation pipeline | Are Falco events and application logs shipped to a centralised log store? | Verify Loki, Elasticsearch, or equivalent is configured and receiving log streams from AI namespaces |
| 6-month retention | Is the log retention policy set to at least 6 months for AI namespace logs? | Query log store retention configuration for AI namespace log streams |
| Inference endpoint logging | Are inputs and outputs to inference services logged? | Check for logging middleware or sidecar on inference service pods |
| Log integrity | Are logs tamper-evident? | Verify log store is write-once or append-only; check for log signing configuration |

**Mapping rationale.** Documentation-level compliance — writing a policy that
says "we log everything" — fails Article 12 because the obligation is
infrastructure-level. The regulation specifies "technically allow for the
automatic recording." Conformity assessment bodies will ask for evidence of
specific events, not assertions that a logging system exists.

**Practical implication.** If your AI system makes a decision at 02:47 on a
Sunday, Article 12 requires that event to be logged automatically at the time
it occurred. A documentation platform cannot produce this evidence. A Falco
deployment with Loki retention can.

---

## Article 13 — Transparency and provision of information

**Legal text (summary):** High-risk AI systems shall be designed and developed
in such a way as to ensure that their operation is sufficiently transparent to
enable deployers to interpret the system's output and use it appropriately.
The AI system shall be accompanied by instructions for use.

For systems that interact with natural persons: users must be informed that
they are interacting with an AI system.

**Key obligation (from Article 50, cross-referenced):** AI systems that
interact with humans must be clearly labelled as AI systems. In a Kubernetes
environment, this must be enforced at the platform level — not left to
individual developers.

### Infrastructure mapping

| Control | What to verify | Check implementation |
|---|---|---|
| AI disclosure labels on services | Are services that expose AI interactions labelled with required disclosure metadata? | Check for `clewline.dev/ai-enabled: "true"` and `clewline.dev/disclosure-required: "true"` labels on Services in AI namespaces |
| Admission controller enforcing labels | Does an admission controller prevent unlabelled AI services from being deployed? | Verify Kyverno ClusterPolicy or OPA constraint requiring disclosure labels on AI namespace Services |
| Enforce mode active | Is the admission policy in Enforce mode (not Audit)? | Check Kyverno ClusterPolicy `validationFailureAction` is `Enforce`, not `Audit` |

**Mapping rationale.** In a high-velocity Kubernetes environment, relying on
individual developers to add disclosure labels is insufficient. A Mutating
Admission Controller can inject required labels automatically; a Validating
Admission Controller can reject deployments that lack them. This is what
"platform-level governance" means for Article 13 compliance.

**Note.** The label schema (`clewline.dev/ai-enabled`, etc.) is a proposal.
It is not yet standardised. We are seeking input on whether the Kubernetes
community or the CNCF AI Working Group should standardise this schema.
See [GitHub Discussions](https://github.com/clewline/sovereign-scan/discussions).

---

## Article 14 — Human oversight

**Legal text (summary):** High-risk AI systems shall be designed and developed
in such a way, including with appropriate human-machine interface tools, that
they can be effectively overseen by natural persons during the period in which
the AI system is in use. Human oversight shall enable individuals to intervene
in the operation of the high-risk AI system or interrupt it.

**Key obligation:** A human must be able to intervene in or halt the AI
system. This requires a documented, tested mechanism — not just an assertion
that it is possible.

### Infrastructure mapping

| Control | What to verify | Check implementation |
|---|---|---|
| Scale-to-zero capability | Can the AI inference deployment be scaled to zero by an authorised operator? | Verify inference Deployment has `replicas` field and RBAC allows authorised service accounts to patch it |
| Kill-switch documented | Is there a documented procedure for halting the AI system in production? | Check for runbook annotation or label referencing an operational procedure on the inference Deployment |
| Kill-switch tested | Has the scale-to-zero procedure been tested and the response time recorded? | Check for annotation recording last test date and measured response time |
| PodDisruptionBudget not blocking | Does the PDB configuration allow the deployment to be scaled to zero? | Verify PodDisruptionBudget for inference workloads does not have `minAvailable: 1` that would block complete shutdown |

**Mapping rationale.** Article 14(4)(e) requires that designated persons are
able to "halt the system." In Kubernetes, the most reliable mechanism for
halting an AI inference workload is scaling the deployment to zero. But this
is only a viable oversight mechanism if: the RBAC allows the responsible
operator to do it, the PodDisruptionBudget does not prevent it, and the
procedure has been tested so the response time is known.

---

## Article 15 — Accuracy, robustness, and cybersecurity

**Legal text (summary):** High-risk AI systems shall be designed and developed
in such a way that they achieve an appropriate level of accuracy, robustness,
and cybersecurity. They shall be resilient against attempts by unauthorised
third parties to alter their use, outputs or performance by exploiting system
vulnerabilities.

**Article 15(5) specifically:** Technical solutions to address AI specific
vulnerabilities shall include, where appropriate, measures to prevent, detect,
respond to, resolve and control for attacks trying to:
- manipulate the training data set (data poisoning)
- manipulate pre-trained components used in training (model poisoning)
- cause the AI model to make a mistake (adversarial examples / model evasion)
- **confidentiality attacks or model flaws**

**Key obligation.** The explicit inclusion of "confidentiality attacks" in
Article 15(5) maps directly to hardware-attested Trusted Execution
Environments for AI inference workloads. This is the one Article 15 control
that no documentation-layer compliance platform can satisfy.

### Infrastructure mapping

| Control | What to verify | Check implementation |
|---|---|---|
| Container image signing (Cosign) | Are all container images in AI namespaces signed and verified? | Check OCI registry for Cosign signatures on images; verify image digest pinning in workload manifests |
| Admission policy (Enforce mode) | Does the cluster reject unsigned or unverified images? | Verify Kyverno ClusterPolicy for image verification is in Enforce mode |
| Image digest pinning | Are images referenced by digest (not mutable tag) in manifests? | Scan Deployment/StatefulSet specs in AI namespaces for `:latest` or mutable tag references |
| Confidential nodes (TEE) | Are AI inference workloads running on hardware-attested Trusted Execution Environment nodes? | Check node labels for TEE capability (`feature.node.kubernetes.io/cpu-cpuid.SEV`, Intel TDX node labels, or equivalent); verify inference pods have node affinity to TEE nodes |
| Remote attestation | Is TEE attestation verified before inference workloads are scheduled? | Check for attestation sidecar or node feature discovery labels confirming attestation status |
| Network policy (inference isolation) | Are inference workloads isolated from unexpected network access? | Verify NetworkPolicies restrict ingress and egress for inference pods to known, required endpoints |

**Article 15(5) and confidential computing — extended rationale.**

Article 15(5) requires resilience against "confidentiality attacks." In the
context of AI systems, this includes:

- **Membership inference attacks:** inferring whether specific data points
  were in the training set
- **Model inversion attacks:** reconstructing training data from model outputs
- **Model extraction attacks:** replicating the model's behaviour through
  queries
- **Inference-time data extraction:** accessing inputs to the model that
  should be confidential

Hardware-attested Trusted Execution Environments (Intel TDX, AMD SEV-SNP,
ARM CCA) address confidentiality attacks at the hardware level by ensuring
that the model weights and inference inputs are protected even from the cloud
provider and the cluster operator. This is the architectural response to
Article 15(5) that no software-layer control can replicate.

The Linux Foundation Confidential Computing Consortium (CCC) has published
technical specifications for TEE deployment in containerised environments.
Confidential GKE Nodes (Google Cloud), AMD SEV-SNP VMs on Azure, and AWS
Nitro Enclaves all provide TEE-backed compute. Talos Linux supports TEE
deployment on compatible hardware.

A high-risk AI system under Annex III that processes sensitive personal data
(biometrics, health data, employment decisions) and does not run on
TEE-enabled infrastructure cannot demonstrate Article 15(5) compliance at
the infrastructure level.

---

## Article 16 — Obligations of providers

**Legal text (summary):** Providers shall comply with registration obligations,
draw up an EU declaration of conformity, affix CE marking, keep logs, take
corrective actions, and demonstrate conformity when requested by competent
authorities.

**Key obligation.** The Annex VIII registration dataset and Annex IV technical
documentation must be generatable and submittable on request.

### Infrastructure mapping

| Control | What to verify | Check implementation |
|---|---|---|
| etcd backup (encrypted, offsite) | Is the cluster's etcd state backed up to an encrypted, offsite location? | Check for etcd snapshot CronJob or equivalent; verify backup destination is not the same cluster |
| Backup restoration tested | Has the etcd backup restoration procedure been tested? | Check for annotation recording last successful restore test date |
| Annex VIII metadata present | Are high-risk AI system workloads annotated with the metadata required for EU AI database registration? | Scan AI namespace Deployments for required registration metadata labels |

**Mapping rationale.** Article 16(i) requires compliance with "registration
obligations referred to in Article 49." This means high-risk AI systems must
be registered in the EU AI database before being placed on the market. The
registration requires the Annex VIII dataset. A cluster with no backup with no
structured metadata cannot generate this dataset reliably.

---

## Article 17 — Quality management system

**Legal text (summary):** Providers of high-risk AI systems shall implement
a quality management system (QMS) that ensures compliance with this Regulation.
The QMS shall include strategies, procedures, and instructions for conformity
of the AI system. It shall cover design, development, testing, monitoring,
and post-market surveillance.

**Key obligation.** A QMS must cover the full AI system lifecycle. It must
be documented and produce auditable records.

### Infrastructure mapping

| Control | What to verify | Check implementation |
|---|---|---|
| GitOps as change management | Is every change to AI workload configuration reviewed and approved before deployment? | Verify Git branch protection requires pull request reviews on production-targeted branches |
| Signed commits | Are commits to the GitOps repo cryptographically signed? | Check for GPG/SSH commit signing on production branch commits |
| Test gate in CI | Is there a mandatory test stage before any AI workload reaches production? | Verify CI/CD pipeline configuration includes test jobs that gate production deployment |
| Post-market monitoring configured | Is there alerting configured for AI workload anomalies post-deployment? | Check for Prometheus alerting rules or Falco rules targeting AI namespace workloads |

**Mapping rationale.** Article 17 requires a QMS that "ensures compliance
with this Regulation." A GitOps repository with:
- signed commits (audit trail integrity)
- required pull request reviews (change management)
- CI test gates (quality control)
- enforced reconciliation (configuration drift prevention)

constitutes a technically verifiable QMS for the Kubernetes infrastructure
layer. It does not replace QMS requirements for the model development
lifecycle (training, evaluation, dataset governance) — but it satisfies the
QMS obligation for the deployment and operational configuration of the system.

---

## Open questions and known gaps

These are areas where the mapping is uncertain, incomplete, or contested.
Contributions to resolve these are particularly welcome.

**1. Managed cluster limitations.**
On EKS, GKE, and AKS, control plane API server audit logs are not accessible
to the cluster operator. Some Article 9 and Article 17 checks cannot be fully
implemented for managed clusters. The tool will return `SKIP` with a note
for these checks on managed clusters.

**2. Article 10 and training pipeline.**
The training data governance requirements of Article 10 largely occur outside
the production Kubernetes cluster — in data lakes, feature stores, and ML
pipelines. The infrastructure checks here verify access governance, not data
quality. A future `clewline scan --pipeline` mode may address MLflow, Kubeflow,
and similar systems.

**3. Article 15(5) and TEE attestation verification.**
Remote attestation — verifying that a TEE is genuine and unmodified before
trusting it — is a complex protocol. The current check verifies that inference
workloads are scheduled on TEE-labelled nodes. It does not verify that
attestation has been performed and validated. This is a known gap.

**4. The Article 13/50 label schema.**
The `clewline.dev/ai-enabled` label schema proposed in the Article 13 mapping
is not standardised. If the Kubernetes community or CNCF standardises an AI
workload label schema, this tool should adopt it. See [GitHub Discussions](https://github.com/clewline/sovereign-scan/discussions).

**5. Article 9 and conformity assessment bodies.**
We do not have confirmation from any notified body or market surveillance
authority that the GitOps-as-risk-management-system mapping will be accepted
as satisfying Article 9. If you have access to a conformity assessment body
that can validate or challenge this mapping, please open a Discussion.

---

## Revision history

| Date | Change |
|---|---|
| 2026-03-18 | Initial publication — KubeCon Amsterdam 2026 |

---

## References

- Regulation (EU) 2024/1689 — Official Journal of the EU, 12 July 2024
- EU AI Act Articles 9–17, 19, 43, 49, 50, 72
- Annex III (high-risk AI use cases), Annex IV (technical documentation), Annex VIII (registration)
- Digital Omnibus proposal, November 2025 (proposed deadline extension — not enacted)
- prEN 18286: AI Quality Management System (first harmonised standard, public enquiry October 2025)
- Linux Foundation Confidential Computing Consortium: TEE specifications
- CNCF Security TAG: Cloud Native Security Whitepaper
- kube-bench (CIS Kubernetes Benchmark) — structural reference for check architecture
