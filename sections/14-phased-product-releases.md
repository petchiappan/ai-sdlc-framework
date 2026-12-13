# 14. Phased Product Releases

[Common index](../README.md) | [Previous: Framework Evaluation and Success Metrics](13-evaluation-success-metrics.md) | [Next: Suggested Pilot Implementation](15-pilot-implementation.md)

---

Develop the framework as an internal engineering product instead of implementing everything in one release.

| Release | Theme | Scope |
|---|---|---|
| V0.1 | Foundation and AI Safety | Application registry, deterministic verification, secure sandbox |
| V0.2 | Application Intelligence | Code graph, database graph, dependency and impact analysis |
| V0.3 | Knowledge Intelligence | Knowledge base, RAG, versioned skills and coding tool integration |
| V0.4 | Continuous Knowledge Evolution | Event-driven routing, incremental regeneration, drift detection and snapshots |
| V1.0 | Enterprise AI-Ready SDLC | Multi-application onboarding, governance, observability, evaluation and production hardening |
| V2.0 | Intelligent Engineering Automation | Agent-assisted modernization, vulnerability remediation, test generation and controlled feature implementation |

The lifecycle engine has basic functionality from V0.1 onward. V0.4 represents advanced capabilities, not its first introduction.

```mermaid
flowchart LR
    A[V0.1 Safety] --> B[V0.2 Application Intelligence] --> C[V0.3 Knowledge Intelligence] --> D[V0.4 Continuous Evolution] --> E[V1.0 Enterprise SDLC] --> F[V2.0 Automation]
```

See [Implementation roadmap](03-implementation-roadmap.md) and [Pilot implementation](15-pilot-implementation.md).

---

[Common index](../README.md) | [Previous: Framework Evaluation and Success Metrics](13-evaluation-success-metrics.md) | [Next: Suggested Pilot Implementation](15-pilot-implementation.md)
