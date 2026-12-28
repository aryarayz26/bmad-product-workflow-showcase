---
id: SPEC-pulseops-ai
companions:
  - competitive-context.md
sources:
  - _bmad-output/planning-artifacts/prd.md
  - discovery/interviews-synthesis.md (example)
  - discovery/competitive-matrix.md (example)
---

> **Canonical contract.** This SPEC and the files in `companions:` are the complete, preservation-validated contract for what to build, test, and validate. Source documents listed in frontmatter are for traceability — consult them only if you need narrative rationale that this contract intentionally omits.

# PulseOps AI — Phase 1 MVP

## Why

Enterprise teams running large estates of mission-critical distributed services spend **70–75% of incident MTTR on diagnosis alone**, because generic observability platforms stop at symptom alerts (CPU, memory, latency) and lose forensic state when ephemeral containers crash. **PulseOps AI** closes that gap by pairing domain-specific runtime intelligence (live topology awareness, dump/trace reasoning, configuration history) with conversational investigation AI embedded directly in the operator's existing console. Phase 1 ships three agentic pillars: **Monitoring** (detect), **Response** (explain + recommend), and **Assistance** (guide + generate).

## Capabilities

- **CAP-1 — Agentic Monitoring**
  - **intent:** Continuously monitor services, runtimes, and resource pools; detect anomalies in real time; and emit proactive alerts with impact assessment before outages occur.
  - **success:** An operator receives an alert with impact assessment for a developing OOM, GC degradation, connection pool exhaustion, or thread saturation issue before an application-visible outage, and can open an investigation directly from the alert.

- **CAP-2 — Agentic Response**
  - **intent:** Given an active alert or investigation, correlate logs, metrics, traces, and topology to identify root cause with a confidence rating and cited evidence, then recommend fixes and next actions.
  - **success:** For high-priority issue classes (OOM, hung thread, certificate expiry, performance regression), the system produces a root-cause explanation with cited evidence and at least one recommended action — demonstrable against injected faults.

- **CAP-3 — Agentic Assistance**
  - **intent:** Allow operators to ask natural-language operations questions and receive context-aware answers grounded in official documentation, runbooks, and live system state, including step-by-step guidance.
  - **success:** A question about a configuration task, diagnostic procedure, or security setting returns an answer citing a specific document or runbook, scoped to the active environment topology.

- **CAP-4 — Investigation Lifecycle Management**
  - **intent:** Every investigation can be opened, tracked across sessions with episodic memory, closed, and reopened; every action is RBAC-gated and audit-logged.
  - **success:** An investigation created on Day 1 can be resumed on Day 3 with full context, assigned to a different operator, and exported with a complete audit trail of actions taken and AI recommendations shown.

- **CAP-5 — Support Ticket & Handover Assist**
  - **intent:** From an active investigation, generate a pre-populated issue ticket or vendor support bundle containing collected diagnostics, symptoms, and environment metadata without leaving the console.
  - **success:** An operator initiates a handover package from inside an investigation with diagnostics pre-attached in significantly fewer steps than the manual workflow.

- **CAP-6 — Custom Documentation Upload**
  - **intent:** Allow teams to upload organization-specific runbooks, architecture docs, and policies so the AI uses them as additional RAG context and cites them by filename.
  - **success:** A question answered using an uploaded runbook cites that filename; the same question without the upload does not cite it.

- **CAP-7 — Scoped Remediation Script Generation**
  - **intent:** Generate remediation/diagnostic scripts grounded in the live environment topology (actual service, cluster, and resource names) and explain what the script does before offering copy/download actions.
  - **success:** A generated script executes without modification in a matching test environment and matches the stated intent.

## Constraints

- **Human-in-the-loop gate (hard).** No configuration change or script execution runs against a live system without explicit per-action admin approval. Phase 1 ships recommendations only; automated execution is Phase 2.
- **Air-gap and VM-compatible deployment.** Must install and operate without public internet access and support both containerized and VM-based estates.
- **Focused runtime scope.** Detection, response, and script generation are scoped to managed application runtimes rather than bare-metal OS or network monitoring.
- **Warnings before changes.** Every recommendation involving a configuration or operational change must carry a risk annotation and require explicit acknowledgment before becoming actionable.
- **Customer-controlled AI foundation (BYOM).** Must support local or customer-managed VPC LLM endpoints; no mandatory external SaaS LLM dependency.

## Non-goals

- **Phase 2 auto-remediation:** Executing approved fixes autonomously, predefined runbook automation, and rollback flows.
- **Autonomous policy-driven operations:** Self-healing and self-optimizing loops.
- **Broad third-party alert routing:** Full parity with dedicated incident paging platforms is not an MVP commitment.
- **General infrastructure observability:** Not a replacement for broad multi-cloud or OS/network monitoring platforms.
- **Full ITSM replacement:** Full enterprise incident workflow and on-call scheduling remain in existing ITSM tools.

## Success signal

An operator managing a mission-critical estate can detect a developing issue via a proactive alert, open an investigation, receive a cited root-cause explanation and a topology-scoped remediation script, and generate a pre-populated handover ticket — all without leaving the operations console and with a complete audit trail.

## Assumptions

- PulseOps AI is embedded in or launched from the existing operations console as the primary UX surface; no standalone portal is required in Phase 1.
- Phase 1 supports pluggable local/VPC inference endpoints using standard API adapters.
- Persistent investigation memory is stored server-side with RBAC aligned to existing console roles.

## Open Questions

- What is the preferred monetization model — per-node, per-runtime, per-seat, or flat subscription?
- What is the minimum supported runtime version matrix for Phase 1?
- Should proactive pre-OOM capture ship in Phase 1 GA or as an opt-in beta flag?
- Is investigation lifecycle management (CAP-4) a first-class UI view or API-first capability in Phase 1?
