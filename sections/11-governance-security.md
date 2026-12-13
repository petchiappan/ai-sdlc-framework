# 11. Governance and Security

[Common index](../README.md) | [Previous: Unified Technology Stack](10-unified-technology-stack.md) | [Next: Operational Ownership and Continuous Maintenance](12-operational-ownership.md)

---

The framework has access to substantial enterprise application knowledge and must be treated as a sensitive enterprise platform.

| Governance area | Required control |
|---|---|
| Identity | Enterprise SSO and service identities |
| Authorization | Application-level and artifact-level RBAC |
| Knowledge isolation | Tenant and application boundaries |
| Prompt injection | Treat retrieved documents and logs as untrusted data |
| Tool execution | Least privilege and explicit authorization |
| Secrets | Secret manager; exclude secrets from indexed knowledge |
| Data protection | PII classification, masking and access restrictions |
| Auditability | Record AI tool calls, decisions and verification outcomes |
| Supply chain | SBOM, dependency scanning and trusted build images |
| Knowledge modification | Approval for authoritative business-rule changes |
| Production access | Denied by default for coding agents |
| Knowledge poisoning | Source validation, provenance and controlled publication |

The agent must never be allowed to modify both its own verification controls and application implementation without independent review. Mandatory policies and protected verification gates remain outside the agent's authority.

See [Verification and kinetic phases](04-phase-wise-execution-plan.md) and [Knowledge lifecycle states](05-knowledge-lifecycle-engine.md#57-knowledge-lifecycle-states).

---

[Common index](../README.md) | [Previous: Unified Technology Stack](10-unified-technology-stack.md) | [Next: Operational Ownership and Continuous Maintenance](12-operational-ownership.md)
