# 8. Skills Management and AI Coding Tool Integration

[Common index](../README.md) | [Previous: SDLC and CI/CD Integration](07-cicd-cki-integration.md) | [Next: Proposed Framework Repository Structure](09-repository-structure.md)

---

Skills are first-class, versioned artifacts rather than static prompts created once and forgotten.

| Component | Purpose |
|---|---|
| Ontology | Describes what exists and how things relate |
| Knowledge | Describes what is known and why |
| Tool | Provides an executable capability |
| Skill | Defines how to perform a task |
| Verification | Determines whether the outcome meets requirements |
| Control plane | Keeps these components synchronized |

## Common enterprise skills

| Skill | Purpose | Dependent layers |
|---|---|---|
| Application discovery | Understand unfamiliar applications | L3, L4 |
| Change impact analysis | Identify affected components | L3, L4 |
| Feature implementation | Safely implement a requirement | All |
| Bug remediation | Diagnose and fix defects | All |
| Dependency remediation | Safely upgrade vulnerable packages | All |
| Test generation | Generate relevant test cases | L1, L3, L4 |
| Security review | Validate security requirements | L1, L2, L4 |
| Database migration | Modify schema safely | All |
| Legacy migration | Preserve approved behavior during migration | All |
| Knowledge synchronization | Maintain current knowledge | Control plane |

## Example skill structure

```yaml
skill:
  id: implement-redemption-change
  version: 1.2.0
dependencies:
  ontology:
    - redemption-domain
    - points-ledger
  knowledge:
    - redemption-business-rules
    - transaction-management-adr
  verification:
    - REDEMPTION-001
required_tools:
  - analyze_dependencies
  - inspect_schema
  - run_tests
  - run_static_analysis
workflow:
  - retrieve_application_context
  - analyze_impact
  - propose_change
  - execute_in_sandbox
  - verify_business_invariants
  - generate_knowledge_update
  - request_review
```

The centralized framework owns the canonical skill definition and generates compatible adapters or instructions for Claude Code, Copilot, Codex and custom agents. Avoid maintaining unrelated copies of the same skill for different tools.

See [Artifact registry and impact matrix](05-knowledge-lifecycle-engine.md#56-knowledge-artifact-registry) and [Repository structure](09-repository-structure.md).

---

[Common index](../README.md) | [Previous: SDLC and CI/CD Integration](07-cicd-cki-integration.md) | [Next: Proposed Framework Repository Structure](09-repository-structure.md)
