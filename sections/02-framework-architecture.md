# 2. Proposed Framework Architecture

[Common index](../README.md) | [Previous: Framework Objectives](01-framework-objectives.md) | [Next: Implementation Roadmap](03-implementation-roadmap.md)

---

Retain the four original layers and add a cross-cutting **Knowledge Lifecycle and Change Intelligence Control Plane**. It determines when knowledge becomes outdated and which artifacts must be regenerated.

```mermaid
flowchart TB
    AI[Claude Code / Copilot / Codex / Custom Agents] <--> I[Unified Context and Skills Interface: MCP / API / CLI]
    I <--> L4[ L4: Knowledge and RAG ]
    I <--> L3[ L3: Ontology and Graph ]
    I <--> L2[ L2: Kinetic Execution ]
    I <--> L1[ L1: Neuro-Symbolic Verification ]
    S[Enterprise sources: Git / DB / Jira / Contracts / CI / Policies] --> CP[Lifecycle Control Plane]
    CP <--> L1
    CP <--> L2
    CP <--> L3
    CP <--> L4
    CP <--> I
```

| Layer | Question it answers | Primary responsibility |
|---|---|---|
| L1 – Neuro-Symbolic | Is the proposed change correct? | Verification and enforcement |
| L2 – Kinetic | What can AI execute safely? | Controlled actions and tools |
| L3 – Ontology | How is the application structured? | Relationships and semantic understanding |
| L4 – Knowledge/RAG | Why does the application behave this way? | Context and business knowledge |
| Control plane | What changed, and what needs updating? | Continuous synchronization and governance |

Linters and automated tests are deterministic verification mechanisms, not a complete neuro-symbolic reasoning system. Extend L1 with formal business invariants, constraint solvers and symbolic reasoning where justified.

See [Phase-wise execution plan](04-phase-wise-execution-plan.md) and [Knowledge lifecycle engine](05-knowledge-lifecycle-engine.md).

---

[Common index](../README.md) | [Previous: Framework Objectives](01-framework-objectives.md) | [Next: Implementation Roadmap](03-implementation-roadmap.md)
