# 4. Detailed Phase-wise Execution Plan

[Common index](../README.md) | [Previous: Implementation Roadmap](03-implementation-roadmap.md) | [Next: Knowledge Lifecycle and Change Intelligence Engine](05-knowledge-lifecycle-engine.md)

---

## Phase 0 — Framework foundation (Weeks 1–2)

| Task ID | Task |
|---|---|
| F-01 | Identify application types and technology stacks. |
| F-02 | Define application registration standards. |
| F-03 | Define common metadata and artifact schemas. |
| F-04 | Define knowledge ownership and authoritative sources. |
| F-05 | Define agent access and security policies. |
| F-06 | Establish framework repository structure. |
| F-07 | Define versioning and lifecycle standards. |
| F-08 | Select pilot application and critical business module. |

Example `ai-framework.yml`:

```yaml
application:
  id: loyalty-platform
  type: legacy
  repository: loyalty-platform
  owner: engineering-team
technology:
  backend: laravel
  frontend: react
  database: mysql
layers:
  verification:
    enabled: true
    adapter: php
  kinetic:
    enabled: true
    sandbox: docker
  ontology:
    enabled: true
    adapter: laravel
  knowledge:
    enabled: true
lifecycle:
  incremental_update: true
  triggers:
    - merge_request
    - main_branch_merge
    - schema_change
    - dependency_change
    - policy_change
  reconciliation: daily
governance:
  human_approval: true
  production_access: false
```

The application registry enables processing without hardcoding application-specific logic.

**Exit criteria:** An application can register using standardized configuration.

## Phase 1 — L1: Neuro-Symbolic Verification (Weeks 2–4)

```mermaid
flowchart TD
    C[AI or human generated code] --> V[Verification engine]
    V --> A[Syntax and type checking]
    V --> B[Static and security analysis]
    V --> T[Unit and integration tests]
    V --> D[Contracts and business invariants]
    A --> G{All mandatory checks pass?}
    B --> G
    T --> G
    D --> G
    G -->|Yes| R[Eligible for review]
    G -->|No| X[Block or request correction]
```

| Task ID | Task |
|---|---|
| V-01 | Implement language-specific static analysis adapters. |
| V-02 | Integrate unit and integration testing. |
| V-03 | Create architectural fitness tests. |
| V-04 | Integrate SAST, SCA and secret scanning. |
| V-05 | Implement API contract validation. |
| V-06 | Define machine-readable business invariants. |
| V-07 | Implement policy-as-code. |
| V-08 | Integrate verification gates into GitLab CI/CD. |
| V-09 | Standardize verification result format. |

| Technology | Tools |
|---|---|
| Laravel/PHP | PHPStan, Larastan, PestPHP, PHPUnit, Pint |
| Node.js | TypeScript, ESLint, Jest, Vitest |
| Python | Ruff, mypy, Pytest |
| React | ESLint, Vitest, Playwright |
| Security | Semgrep, SonarQube, Gitleaks, Trivy |
| Policy-as-code | OPA, Conftest |
| Formal reasoning | Z3, property-based testing, TLA+ where justified |
| Semantic validation | SHACL for RDF-based ontologies |

OPA and Conftest can enforce machine-readable policies independently of the model, including in CI/CD.

### Example: business rule verification

```yaml
rule_id: REDEMPTION-001
domain: redemption
invariants:
  - balance_must_not_be_negative
  - redemption_must_be_atomic
  - duplicate_redemption_must_be_prevented
required_tests:
  - insufficient_balance
  - concurrent_redemption
  - duplicate_transaction
  - transaction_rollback
```

The YAML must reference actual executable tests and policies; the definition alone does not enforce rules.

**Exit criteria:** Mandatory verification failures prevent an AI-generated change from being merged.

## Phase 2 — L2: Kinetic Execution (Weeks 4–6)

```mermaid
flowchart TD
    A[AI coding agent] <--> G[MCP tool gateway: auth / policy / audit]
    G --> S[Isolated execution sandbox]
    S --> R[Read code / inspect schema / analyze dependencies]
    S --> T[Run tests / build / inspect sanitized logs]
    S -. denied .-> P[Production DB / secrets / host filesystem / unauthorized network]
```

Use restricted networking, temporary filesystems, resource limits and least privilege.

| Task ID | Task |
|---|---|
| K-01 | Create Docker-based execution environments. |
| K-02 | Implement sandbox lifecycle management. |
| K-03 | Implement MCP gateway. |
| K-04 | Create standardized tool registry. |
| K-05 | Implement application-specific tool adapters. |
| K-06 | Define read, write and execution permissions. |
| K-07 | Implement network isolation and resource limits. |
| K-08 | Implement execution logging and audit trails. |
| K-09 | Implement human approval for privileged operations. |

| Tool | Purpose | Permission |
|---|---|---|
| `read_code` | Read application source | Read |
| `search_symbol` | Locate class or method | Read |
| `inspect_schema` | Inspect database metadata | Read |
| `analyze_dependencies` | Identify dependencies | Read |
| `run_tests` | Execute approved tests | Sandbox |
| `run_static_analysis` | Analyze source code | Sandbox |
| `build_application` | Build application | Sandbox |
| `apply_patch` | Modify temporary workspace | Restricted write |
| `create_merge_request` | Submit proposed changes | Approval-controlled |
| `deploy_production` | Production deployment | Not exposed to coding agents |

MCP is a communication interface, not a security boundary. Enforce permissions independently of the model at the gateway, sandbox and target systems. Treat tool output as untrusted content.

**Exit criteria:** AI can inspect, build, modify and test an isolated application without production access.

## Phase 3 — L3: Ontology and Application Knowledge Graph (Weeks 6–9)

Capture technical and business understanding, not just database tables.

```mermaid
flowchart TD
    LP[Loyalty Program] -->|contains| R[Redemption]
    R -->|implemented by| S[RedemptionService]
    R -->|constrained by| A[Atomicity Rule]
    S -->|enforces| A
    S -->|updates| B[Points Balance]
    B -->|stored in| P[points_ledger]
    A -->|verified by| T[Concurrency Test]
    T -->|traces to| D[Business Rule Document]
```

| Category | Entities |
|---|---|
| Business ontology | Customer, Program, Redemption, Reward |
| Code ontology | Class, Method, Service, Controller, Model |
| Data ontology | Database, Table, Column, Constraint |
| API ontology | Endpoint, Request, Response, Consumer |
| Infrastructure ontology | Server, Container, Queue, Scheduler |
| Security ontology | Role, Permission, Policy, PII classification |
| Verification ontology | Test case, Invariant, Requirement |
| Knowledge ontology | ADR, Document, Business rule, Skill |

| Task ID | Task |
|---|---|
| O-01 | Define common ontology metamodel. |
| O-02 | Implement source code parsers. |
| O-03 | Extract classes, methods and references. |
| O-04 | Extract database schema relationships. |
| O-05 | Extract API routes and contracts. |
| O-06 | Map technical entities to business entities. |
| O-07 | Link business rules to implementations and tests. |
| O-08 | Implement graph storage and query interface. |
| O-09 | Implement dependency and blast-radius analysis. |
| O-10 | Implement incremental graph updates. |

| Requirement | Technology |
|---|---|
| Source code parsing | Tree-sitter |
| Semantic code indexing | SCIP, language-specific indexers |
| Graph database | Neo4j or Memgraph |
| Data modeling | JSON Schema, database DDL |
| API contracts | OpenAPI |
| Formal ontology | RDF, OWL |
| Ontology constraints | SHACL |
| Semantic extraction | Semantica as an optional evaluated component |

SCIP provides a language-independent code indexing protocol for definitions, references and implementations. Dynamic relationships (e.g., Laravel dependency injection, Eloquent and event listeners) require application-specific extraction.

**Exit criteria:** Identify components, data entities and tests potentially affected by a changed method or business rule.

## Phase 4 — L4: Knowledge Base and RAG (Weeks 9–11)

Capture information that cannot be inferred completely from code.

| Knowledge type | Source |
|---|---|
| Business rules | Requirement documents |
| Architectural decisions | ADRs |
| Coding standards | Engineering guidelines |
| Historical decisions | Jira tickets and merge requests |
| Operational knowledge | Runbooks |
| Known issues | Incident reports |
| Security knowledge | Security policies |
| Package knowledge | Version-specific documentation |
| Application knowledge | Module descriptions |
| Migration knowledge | Legacy-to-new mapping documents |

| Task ID | Task |
|---|---|
| R-01 | Define knowledge document standards. |
| R-02 | Build document extraction pipeline. |
| R-03 | Implement structured document chunking. |
| R-04 | Implement keyword and semantic search. |
| R-05 | Implement embedding and vector storage. |
| R-06 | Link documents to ontology entity IDs. |
| R-07 | Implement source citations and provenance. |
| R-08 | Implement version-aware retrieval. |
| R-09 | Implement incremental indexing and deletion. |
| R-10 | Implement retrieval quality evaluation. |

Recommended technologies: Python, LlamaIndex or LangChain, PostgreSQL with pgvector, OpenSearch where appropriate, Git-versioned Markdown and YAML.

The vector database is a derived retrieval index, not the authoritative source of business knowledge. It must be regenerable from approved sources.

**Exit criteria:** AI retrieves relevant, authorized, version-compatible knowledge with original source references.

Continue with the [Knowledge Lifecycle Management Engine](05-knowledge-lifecycle-engine.md).

---

[Common index](../README.md) | [Previous: Implementation Roadmap](03-implementation-roadmap.md) | [Next: Knowledge Lifecycle and Change Intelligence Engine](05-knowledge-lifecycle-engine.md)
