# 3. Implementation Roadmap

[Common index](../README.md) | [Previous: Proposed Framework Architecture](02-framework-architecture.md) | [Next: Detailed Phase-wise Execution Plan](04-phase-wise-execution-plan.md)

---

An indicative **16-week MVP** for a small dedicated team onboarding one pilot application. Enterprise-wide adoption is a subsequent program. These are planning estimates, not committed dates.

```mermaid
gantt
    title Indicative 16-week MVP (relative weeks)
    dateFormat X
    axisFormat %s
    section Foundation and layers
    Foundation            :0, 2
    L1 Verification       :1, 4
    L2 Kinetic            :3, 6
    L3 Ontology           :5, 9
    L4 Knowledge          :8, 11
    section Cross-cutting
    Lifecycle engine      :1, 13
    Agent integration     :11, 14
    Pilot and hardening   :13, 16
```

| Workstream | Weeks |
|---|---|
| Foundation | 1–2 |
| L1 – Verification | 2–4 |
| L2 – Kinetic | 4–6 |
| L3 – Ontology | 6–9 |
| L4 – Knowledge | 9–11 |
| Lifecycle engine | 2–13 |
| Agent integration | 12–14 |
| Pilot and hardening | 14–16 |

The lifecycle engine starts early with artifact tracking and evolves as each layer becomes available.

| Epic | Implementation | Deliverable |
|---|---|---|
| E01 | Framework foundation | Standards, configuration and application registry |
| E02 | Neuro-symbolic layer | Verification engine |
| E03 | Kinetic layer | Secure sandbox and MCP tool gateway |
| E04 | Ontology layer | Application knowledge graph |
| E05 | Knowledge layer | Versioned knowledge base and RAG |
| E06 | Knowledge lifecycle | Change detection and impact analysis engine |
| E07 | Agent integration | Skills, MCP interfaces and coding workflows |
| E08 | Evaluation | Reliability, security and freshness metrics |
| E09 | Enterprise adoption | Reusable application onboarding process |

See [Phased product releases](14-phased-product-releases.md) for incremental release scope.

---

[Common index](../README.md) | [Previous: Proposed Framework Architecture](02-framework-architecture.md) | [Next: Detailed Phase-wise Execution Plan](04-phase-wise-execution-plan.md)
