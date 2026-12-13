# 10. Unified Technology Stack

[Common index](../README.md) | [Previous: Proposed Framework Repository Structure](09-repository-structure.md) | [Next: Governance and Security](11-governance-security.md)

---

| Component | Recommended initial technology |
|---|---|
| Framework backend | Python + FastAPI |
| Workflow orchestration | Deterministic Python workflows; LangGraph for agentic workflows |
| Artifact registry | PostgreSQL |
| Knowledge graph | Neo4j |
| Source code parsing | Tree-sitter, SCIP |
| Ontology extraction | Custom adapters, optionally Semantica |
| Vector database | pgvector |
| RAG orchestration | LlamaIndex or LangChain |
| Semantic schemas | JSON Schema, OpenAPI |
| Formal reasoning | RDF/OWL, SHACL, Z3 where required |
| Policy enforcement | OPA |
| Static analysis | Semgrep, SonarQube |
| Sandbox | Hardened Docker for controlled workloads |
| Stronger isolation | gVisor, microVM-based runtimes where justified |
| Tool protocol | MCP |
| Background processing | Celery + Redis |
| CI/CD | GitLab |
| Artifact storage | S3 or approved on-premises object storage |
| Observability | OpenTelemetry, Langfuse |
| Evaluation | Pytest, DeepEval or custom evaluation suites |
| Administration | React + FastAPI |
| LLM provider | Provider-independent adapter |

Do not introduce every technology in the first release. Start with Git, Python, PostgreSQL, Docker, Tree-sitter, existing test runners and GitLab CI/CD. Introduce graph databases, vector retrieval and formal reasoning as requirements justify them.

These are proposed tools; validate licensing, security, integration support and compatibility against the chosen pilot before adoption.

---

[Common index](../README.md) | [Previous: Proposed Framework Repository Structure](09-repository-structure.md) | [Next: Governance and Security](11-governance-security.md)
