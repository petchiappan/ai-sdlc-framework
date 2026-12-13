# 6. Implementation Strategy: New vs. Legacy Application

[Common index](../README.md) | [Previous: Knowledge Lifecycle and Change Intelligence Engine](05-knowledge-lifecycle-engine.md) | [Next: SDLC and CI/CD Integration](07-cicd-cki-integration.md)

---

The framework remains the same. Only the onboarding approach differs.

```mermaid
flowchart TD
    subgraph New[New application: design-first]
      N1[Define business requirements] --> N2[Design ontology and contracts] --> N3[Define invariants and tests] --> N4[Create execution sandbox] --> N5[Develop application] --> N6[Generate knowledge and skills]
    end
    subgraph Legacy[Legacy application: reverse-engineering]
      L1[Discover existing application] --> L2[Capture existing behavior] --> L3[Establish safety baseline] --> L4[Create execution sandbox] --> L5[Extract ontology and code graph] --> L6[Extract knowledge and skills]
    end
    N6 --> C[Continuous synchronization]
    L6 --> C
```

| Area | New application | Legacy application |
|---|---|---|
| Business ontology | Author during design | Extract and validate |
| Code graph | Generate during development | Reverse-engineer existing code |
| Database | Schema-first | Inspect existing database |
| Tests | Test-driven or contract-driven | Characterization and regression tests |
| Business rules | Define explicitly | Discover from code and stakeholders |
| Knowledge base | Author documents | Extract and curate existing knowledge |
| Security | Enforce from first commit | Baseline and progressively remediate |
| Technical debt | Prevent new violations | Baseline existing violations |
| Skills | Create from engineering standards | Generate from validated existing patterns |
| Knowledge updates | Event-driven | Event-driven plus periodic discovery |

Characterization tests capture existing behavior, but existing behavior is not automatically correct business behavior. Distinguish known defects from approved business rules.

See [Phase-wise execution](04-phase-wise-execution-plan.md) and [Pilot implementation](15-pilot-implementation.md).

---

[Common index](../README.md) | [Previous: Knowledge Lifecycle and Change Intelligence Engine](05-knowledge-lifecycle-engine.md) | [Next: SDLC and CI/CD Integration](07-cicd-cki-integration.md)
