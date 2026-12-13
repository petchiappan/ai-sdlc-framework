# 7. SDLC and CI/CD Integration

[Common index](../README.md) | [Previous: Implementation Strategy: New vs. Legacy Application](06-new-vs-legacy-application.md) | [Next: Skills Management and AI Coding Tool Integration](08-skills-management.md)

---

## 7.1 Continuous Knowledge Integration (CKI)

Introduce **CI/CD/CKI — Continuous Integration, Continuous Delivery and Continuous Knowledge Integration**. Knowledge generation and verification become part of GitLab CI/CD.

```mermaid
flowchart TD
    MR[Developer or AI raises merge request] --> D[Detect and classify changes]
    D --> I[Analyze impact using existing graph]
    I --> G[Generate candidate knowledge and tests]
    G --> V{Application and knowledge validation}
    V -->|Fail| X[Block and correct]
    V -->|Pass| A[Human review and approval]
    A --> M[Merge approved changes]
    M --> P[Publish consistent knowledge snapshot]
    P --> R[Refresh agent context and skills cache]
    R --> DEP[Deployment under normal release policy]
```

Failed mandatory checks block merge or publication. Deployment remains subject to independent release approvals.

Suggested GitLab pipeline stages (illustrative, not a complete executable pipeline):

```yaml
stages:
  - detect_changes
  - impact_analysis
  - generate_knowledge
  - verify_application
  - verify_knowledge
  - security_scan
  - publish_knowledge
  - deploy
```

Before merging, generate and validate a branch-specific candidate knowledge snapshot. After merging, publish a snapshot bound to the actual merged commit. Production agents must use the snapshot associated with the deployed application version, not automatically use the latest main branch.

## 7.2 Change management example

A developer introduces a new redemption eligibility rule.

| Stage | Framework action |
|---|---|
| Requirement change | Detect approved business rule revision |
| Planning | Retrieve current redemption ontology |
| Impact analysis | Identify services, APIs, tables and tests |
| Implementation | AI proposes changes within sandbox |
| Verification | Execute eligibility and concurrency tests |
| Ontology update | Update redemption rule relationships |
| Knowledge update | Refresh business rule documentation |
| Skill update | Refresh redemption implementation skill |
| Approval | Domain owner and engineering reviewer validate |
| Publication | Publish versioned knowledge snapshot |

The knowledge lifecycle becomes part of the definition of done for every application change.

See [Lifecycle engine](05-knowledge-lifecycle-engine.md) and [Governance and security](11-governance-security.md).

---

[Common index](../README.md) | [Previous: Implementation Strategy: New vs. Legacy Application](06-new-vs-legacy-application.md) | [Next: Skills Management and AI Coding Tool Integration](08-skills-management.md)
