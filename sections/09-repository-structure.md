# 9. Proposed Framework Repository Structure

[Common index](../README.md) | [Previous: Skills Management and AI Coding Tool Integration](08-skills-management.md) | [Next: Unified Technology Stack](10-unified-technology-stack.md)

---

Separate the central framework repository from individual application repositories.

## Central framework repository

```text
enterprise-ai-sdlc-framework/
├── core/
│   ├── application_registry/
│   ├── artifact_registry/
│   ├── configuration/
│   └── orchestration/
├── layers/
│   ├── verification/
│   │   ├── validators/
│   │   ├── policies/
│   │   └── test_runners/
│   ├── kinetic/
│   │   ├── sandbox/
│   │   ├── tool_registry/
│   │   └── mcp_gateway/
│   ├── ontology/
│   │   ├── extractors/
│   │   ├── metamodel/
│   │   ├── graph_store/
│   │   └── impact_analysis/
│   └── knowledge/
│       ├── ingestion/
│       ├── indexing/
│       ├── retrieval/
│       └── evaluation/
├── lifecycle/
│   ├── change_detector/
│   ├── change_classifier/
│   ├── layer_router/
│   ├── dependency_tracker/
│   ├── update_engine/
│   ├── reconciliation/
│   └── snapshot_manager/
├── adapters/
│   ├── laravel/
│   ├── yii/
│   ├── nodejs/
│   ├── react/
│   ├── python/
│   └── databricks/
├── skills/
│   ├── discovery/
│   ├── implementation/
│   ├── remediation/
│   ├── security/
│   └── migration/
├── integrations/
│   ├── gitlab/
│   ├── jira/
│   ├── claude/
│   ├── copilot/
│   └── codex/
├── governance/
├── observability/
├── evaluation/
├── tests/
├── infrastructure/
└── documentation/
```

## Individual application repository

Each enterprise application contains its authoritative application-specific definitions.

```text
enterprise-application/
├── app/
├── tests/
├── docs/
│   ├── adr/
│   ├── business-rules/
│   └── runbooks/
├── contracts/
│   ├── openapi.yml
│   └── schemas/
├── .ai/
│   ├── ai-framework.yml
│   ├── ontology/
│   ├── knowledge/
│   ├── skills/
│   ├── policies/
│   └── invariants/
├── AGENTS.md
├── CLAUDE.md
├── .github/
│   └── copilot-instructions.md
└── .gitlab-ci.yml
```

Generated graph indexes, embeddings and execution logs can reside in centralized services rather than being committed to Git.

These trees describe the proposed software implementation, not the documentation package itself.

---

[Common index](../README.md) | [Previous: Skills Management and AI Coding Tool Integration](08-skills-management.md) | [Next: Unified Technology Stack](10-unified-technology-stack.md)
