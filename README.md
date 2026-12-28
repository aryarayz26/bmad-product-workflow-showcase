# BMAD Product Workflow Showcase

A sanitized, reusable portfolio showcase demonstrating how **BMAD (Breakthrough Method for Agile AI-Driven Development)** agents transform unstructured product discovery into structured, traceable, implementation-ready product and engineering artifacts.

> **Note:** All domain content in this repository uses a fictional reference product (**PulseOps AI** — an autonomous incident diagnostics platform for distributed enterprise services) and anonymized example personas. No proprietary, employer, or customer-confidential documents are included.

---

## Why This Repo Exists

Most teams struggle to bridge the gap between **product discovery** (interviews, gap analyses, competitive research) and **engineering execution** (clear acceptance criteria, architecture constraints, traceable specs). Using BMAD agents, that entire pipeline produces version-controlled, cross-linked markdown and YAML artifacts that both humans and coding agents can consume directly.

This repository showcases the full `_bmad-output/` artifact pattern so you can:
1. **See the output structure** produced by BMAD product, spec, and backlog agents.
2. **Fork or copy it** as a starter template for your own product or feature initiative.
3. **Feed the canonical spec and stories** directly into downstream architecture, UX, and dev agents.

---

## Repository Structure

```text
bmad-product-workflow-showcase/
├── README.md                                  # Workflow guide & reuse instructions
├── LICENSE                                    # MIT License
├── .gitignore                                 # Ignores OS/editor junk files
└── _bmad-output/
    ├── planning-artifacts/
    │   ├── prd.md                             # Product Requirements Document (vision, UJs, FRs, metrics)
    │   └── epics.md                           # Epics & User Stories backlog (Given/When/Then ACs)
    └── specs/
        └── spec-pulseops-ai/
            ├── SPEC.md                        # Canonical, preservation-validated MVP contract
            ├── competitive-context.md         # Companion positioning & gap matrix
            ├── stories.yaml                   # Machine-readable story breakdown with checkpoint gates
            └── .memlog.md                     # Append-only decision, constraint & validation log
```

---

## How the BMAD Artifact Pipeline Works

```mermaid
flowchart LR
    A[Discovery & Research Inputs] --> B[PRD<br/>prd.md]
    A --> C[Canonical Spec<br/>SPEC.md + competitive-context.md]
    C --> D[Memlog<br/>.memlog.md]
    B --> E[Epics & User Stories<br/>epics.md]
    C --> F[Story Queue<br/>stories.yaml]
    E --> G[Architecture, UX & Dev Agents]
    F --> G
```

| Artifact | Purpose | Key Design Pattern |
| :--- | :--- | :--- |
| **`prd.md`** | Product vision, JTBD, user journeys, FRs, non-goals, MVP scope, and success/counter metrics | Every FR has testable *Consequences* and maps back to a user journey (`UJ-1`…`UJ-3`). |
| **`epics.md`** | Strategic decomposition of the PRD into implementable Epics and Stories | Includes a Requirements Coverage Map and strict `Given / When / Then` acceptance criteria. |
| **`SPEC.md`** | Lean, canonical contract for what Phase 1 builds, tests, and validates | Separates **Capabilities** (`CAP-1`…`CAP-7`), hard **Constraints**, **Non-goals**, and **Open Questions**. |
| **`competitive-context.md`** | Companion positioning file kept outside the core spec | Lists differentiators, competitor overlaps, risks, and capability coverage without bloating `SPEC.md`. |
| **`stories.yaml`** | Structured YAML queue consumed by developer agents | Uses `spec_checkpoint`, `done_checkpoint`, and `invoke_dev_with` guardrails per story. |
| **`.memlog.md`** | Append-only chronological log of decisions, assumptions, and validation passes | Ensures traceability and prevents scope drift across agent sessions. |

---

## How to Reuse This Template

1. **Copy the `_bmad-output/` folder** into your project repository.
2. **Replace the example product (`PulseOps AI`)** with your own product name and domain:
   - Rename `_bmad-output/specs/spec-pulseops-ai/` to `_bmad-output/specs/spec-<your-product>/`.
   - Start with `prd.md` or `SPEC.md` (define **Why**, **Capabilities**, **Constraints**, and **Non-goals** first).
3. **Keep hard constraints explicit.** Document guardrails like human-in-the-loop gates, privacy boundaries, and performance budgets early so downstream stories inherit them.
4. **Add counter-metrics.** Pair primary metrics (e.g., faster MTTR) with counter-metrics (e.g., max CPU/RAM overhead, zero uncited assertions) so agents and teams don't optimize one at the expense of the other.
5. **Log decisions in `.memlog.md`.** Append new `[decision]`, `[constraint]`, `[assumption]`, `[question]`, and `[event]` lines as your spec evolves.

---

## Key BMAD Principles Demonstrated Here

- **Human-in-the-loop by design:** Phase 1 explicitly ships detection, explanation, and recommendations before autonomous execution.
- **Evidence-first AI UX:** Every AI root-cause claim must cite verifiable artifacts (logs, stack traces, metrics) and show a confidence rating.
- **Traceability without duplication:** Source rationale lives in discovery inputs; `SPEC.md` holds only the canonical contract; `stories.yaml` carries actionable implementation guardrails.
- **Enterprise-ready governance:** Built-in consideration for air-gapped / VPC-only Bring-Your-Own-Model (BYOM) deployment, local PII sanitization, RBAC, and audit trails.

---

## License

MIT — feel free to fork, adapt, and reuse this structure in your own projects.
