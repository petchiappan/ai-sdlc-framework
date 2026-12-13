# 5. Knowledge Lifecycle and Change Intelligence Engine

[Common index](../README.md) | [Previous: Detailed Phase-wise Execution Plan](04-phase-wise-execution-plan.md) | [Next: Implementation Strategy: New vs. Legacy Application](06-new-vs-legacy-application.md)

---

The **Knowledge Lifecycle Management Engine (KLME)** is a dedicated cross-cutting platform component. Without it, ontology, RAG, skills and verification rules become outdated. Implement basic tracking in the foundation release and extend it incrementally.

## 5.1 Continuous knowledge evolution architecture

```mermaid
flowchart TD
    E[Git / MR, schema, Jira / ADR, dependency, advisory, policy events] --> D[Change detection: diff / hash / version]
    D --> C[Classification: code / data / business / security / infrastructure]
    C --> I[Impact analysis and layer router]
    I --> L1[L1: Verification]
    I --> L2[L2: Kinetic]
    I --> L3[L3: Ontology]
    I --> L4[L4: RAG]
    I --> S[Skills]
    L1 --> V[Validation and human approval]
    L2 --> V
    L3 --> V
    L4 --> V
    S --> V
    V --> P[Publish versioned knowledge snapshot]
    R[Periodic reconciliation] --> D
```

## 5.2 Change detection sources

| Source | Detection mechanism | Frequency |
|---|---|---|
| Git repository | Git diff, webhook | Every MR and merge |
| Database schema | Migration diff, schema fingerprint | On change + daily reconciliation |
| OpenAPI contracts | Structural contract comparison | Every MR |
| Package dependencies | Lockfile comparison, SBOM | Every MR |
| Jira requirements | Webhook, revision comparison | On approved change |
| Knowledge documents | Content hash comparison | On change |
| Security advisories | Advisory feeds | Daily or event-based |
| Infrastructure | IaC and configuration diff | On change |
| Coding skills | Skill version and content hash | On change |
| Organizational policies | Policy revision | On approved change |

Perform incremental updates based on affected entities instead of regenerating all knowledge for every commit.

## 5.3 Change-to-Layer Impact Matrix

**R** = required action; **C** = conditional impact; **—** = no direct impact. Required action may mean rerunning verification rather than rewriting its rules.

| Change type | L1 Verification | L2 Kinetic | L3 Ontology | L4 RAG | Skills |
|---|---|---|---|---|---|
| Method implementation | R | — | C | C | — |
| New class or service | R | — | R | C | C |
| Database schema | R | C | R | R | C |
| API contract | R | C | R | R | C |
| Business rule | R | C | R | R | R |
| Dependency upgrade | R | R | C | C | C |
| Security policy | R | R | C | R | R |
| Docker configuration | R | R | C | C | C |
| Documentation only | — | — | C | R | C |
| New MCP tool | R | R | C | C | R |
| Bug fix | R | — | C | C | C |
| Role / permission | R | R | R | R | C |
| Skill instruction | R | C | — | C | R |

The matrix is the initial deterministic decision mechanism. Resolve conditional impacts using structural comparisons and dependency analysis before scheduling updates.

## 5.4 Semantic change detection

File-level detection is insufficient. Renaming a local variable in `RedemptionService.php` typically requires code validation only; modifying redemption eligibility may affect business ontology, documents, tests and skills.

| Level | Mechanism |
|---|---|
| 1 – File | Git diff and path rules |
| 2 – Structural | AST differences, signatures, imports |
| 3 – Contract | OpenAPI, JSON Schema, DDL comparisons |
| 4 – Semantic | Business rule and behavioral change analysis |
| 5 – Dependency | Knowledge graph traversal |
| 6 – Risk | Security, compliance and business criticality |

Use deterministic mechanisms wherever possible for the first three levels. An LLM may assist semantic classification; uncertain or high-risk classifications require review.

## 5.5 Dependency-driven impact analysis

Each artifact must reference the sources and entities it depends on. Example: the `points_balance` column changes type or precision.

```mermaid
flowchart TD
    C[points_balance column changes] --> O[L3: Points Ledger model / RedemptionService / Balance API]
    C --> V[L1: Schema, balance and redemption tests]
    C --> K[L2: Refresh schema cache and validate DB inspection tool]
    C --> R[L4: Data dictionary and module documentation]
    O --> U[Regenerate affected artifacts only]
    V --> U
    K --> U
    R --> U
```

Unrelated modules retain their existing knowledge.

Example graph relationships:

```text
BusinessRule IMPLEMENTED_BY Method
Method CALLS Method
Method READS DatabaseColumn
Method WRITES DatabaseColumn
Endpoint INVOKES Method
TestCase VERIFIES BusinessRule
Document DESCRIBES DomainEntity
Skill DEPENDS_ON Document
Tool EXPOSES Capability
Policy RESTRICTS Tool
```

## 5.6 Knowledge Artifact Registry

Register every managed or generated artifact with provenance, version, dependencies, owner and update policy.

```yaml
artifact_id: redemption-service-knowledge
application_id: loyalty-platform
artifact_type: module_knowledge
layer: knowledge
source:
  repository: loyalty-platform
  commit: abc123
  files:
    - app/Services/RedemptionService.php
dependencies:
  - entity: redemption
  - entity: points_ledger
  - rule: REDEMPTION-001
  - test: redemption_concurrency_test
metadata:
  version: 1.4.0
  content_hash: sha256:...
  owner: loyalty-team
  classification: internal
  status: active
update_policy:
  mode: incremental
  approval_required: true
```

| Registry table | Purpose |
|---|---|
| `applications` | Registered enterprise applications |
| `knowledge_artifacts` | Knowledge, ontology, skills and verification artifacts |
| `artifact_dependencies` | Artifact relationships |
| `artifact_versions` | Version history |
| `change_events` | Detected source changes |
| `impact_analysis` | Affected entities and layers |
| `update_jobs` | Regeneration tasks |
| `verification_results` | Validation evidence |
| `approval_requests` | Human approval workflow |
| `knowledge_snapshots` | Published consistent knowledge versions |
| `audit_logs` | Traceability |

PostgreSQL is suitable for metadata; Neo4j can support complex graph traversal.

## 5.7 Knowledge lifecycle states

```mermaid
stateDiagram-v2
    [*] --> Active
    Active --> ChangeDetected
    ChangeDetected --> Stale
    Stale --> Updating
    Updating --> Validating
    Validating --> ApprovalPending: Review required
    Validating --> Published: Automatic approval permitted
    ApprovalPending --> Published: Approved
    ApprovalPending --> Quarantined: Rejected
    Validating --> Quarantined: Validation failed
    Updating --> Quarantined: Update failed
    Quarantined --> Updating: Retry
    Published --> Active: New version
```

A failed candidate is quarantined; the previous validated snapshot remains available only for compatible revisions.

### Critical design requirements

- Every knowledge artifact has source provenance and version information.
- Agents retrieve knowledge matching the application branch or commit being modified.
- Deleted source entities invalidate dependent artifacts.
- Duplicate events must not create duplicate update jobs.
- Failed updates support retries and rollback.
- Conflicting business knowledge is escalated to an authorized owner.
- High-risk stale knowledge is never silently served as current.
- Knowledge, graph and skill updates are staged and published through a consistent snapshot.

## 5.8 Change impact model — example scenarios

The original interactive selector is represented here as a static reference table. Conditional impacts must be resolved before updates are scheduled.

| Change | L1 | L2 | L3 | L4 | Skills |
|---|---|---|---|---|---|
| Database schema change | R: Run schema, migration and integration tests | C: Refresh schema tool/cache | R: Update tables, columns, constraints and entities | R: Refresh dictionaries and module docs | C: Update skills referencing structures |
| Business rule change | R: Update approved invariants and regression tests | C: Review tools exposing business operations | R: Update concepts, constraints and relationships | R: Update approved rules | R: Update rule-specific skills |
| Method implementation | R: Run affected tests and analysis | —: No tool change expected | C: Compare references and calls | C: Refresh summaries if behavior changes | —: No direct update expected |
| Dependency upgrade | R: Run regression, compatibility and security checks | R: Rebuild/validate sandbox images | C: Refresh dependency relationships | C: Index relevant version-specific docs | C: Review package-specific skills |
| Documentation update | —: No code check change expected | —: No tool change expected | C: Check changed concepts/relationships | R: Reindex documents and remove obsolete chunks | C: Refresh referencing skills |
| Security policy change | R: Update policy-as-code and security gates | R: Revalidate permissions and sandbox restrictions | C: Refresh security relationships | R: Update security standards | R: Update security skills |

See [CI/CD and CKI integration](07-cicd-cki-integration.md), [Skills management](08-skills-management.md) and [Operational ownership](12-operational-ownership.md).

---

[Common index](../README.md) | [Previous: Detailed Phase-wise Execution Plan](04-phase-wise-execution-plan.md) | [Next: Implementation Strategy: New vs. Legacy Application](06-new-vs-legacy-application.md)
