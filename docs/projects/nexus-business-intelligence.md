# Case Study / Nexus Business Intelligence

> A workspace-oriented sales operations application, developed as an independent engineering project.

[Repository](https://github.com/RezaIswandi77/nexus-business-intelligence-) · [Architecture decisions](https://github.com/RezaIswandi77/nexus-business-intelligence-/tree/main/docs/decisions)

## 1. Problem framing

Sales information becomes difficult to coordinate when customer, lead, deal, and activity records are scattered across tools. A workspace-based application introduces another important requirement: one organization's users must not gain access to another organization's records.

The engineering problem is therefore not only CRUD functionality. It includes identity, tenant boundaries, privileged operations, and traceability.

## 2. System outline

![Nexus conceptual architecture](../../assets/architecture/nexus.svg)

The diagram is a conceptual view of the documented boundaries, not a deployment topology or a claim that every request follows an identical path.

## 3. Engineering decisions

### Tenant isolation belongs at the data boundary

UI-level filtering is not sufficient authorization. PostgreSQL RLS policies are used to constrain access to organization-scoped data. Application logic can improve usability, but must not be treated as the sole security boundary.

### Identity is not authorization

Supabase Auth establishes the signed-in identity. Workspace membership and role checks determine which organization-scoped actions are permitted.

### Audit capture is implemented for selected entities

A PostgreSQL trigger function records INSERT, UPDATE, and DELETE operations for leads, deals, and customers. The audit records include organization, actor when available, operation, entity identity, and before/after snapshots.

This is deliberately described as selected audit coverage—not complete event sourcing or a record of every action in the application.

### Sensitive membership operations are centralized

The database function `manage_workspace_member(...)` centralizes role changes and member removal with explicit role and ownership checks. The invitation Edge Function validates the caller before using its privileged service-role client.

## 4. Security trade-offs

| Decision | Benefit | Remaining concern |
|---|---|---|
| RLS policies | Enforce data visibility in PostgreSQL | Must be tested across multiple organizations and roles |
| SECURITY DEFINER functions | Centralize privileged operations | Owner, grants, search path, and behavior require careful review |
| Audit row snapshots | Preserve selected before/after state | Retention and sensitive-field redaction need policy |
| Invitation expiry | Limits the lifetime of pending invitations | Duplicate, revoked, and failure/retry cases need tests |

## 5. Verification status

**Validated workflow snapshot:** [Lint and type-check run #51436816034](https://github.com/RezaIswandi77/nexus-business-intelligence-/actions/runs/51436816034), for source commit [`86674f2b`](https://github.com/RezaIswandi77/nexus-business-intelligence-/commit/86674f2b887152f55fb3e54b09469669cb4ca40d), completed successfully on 2026-12-23.

The workflow passed dependency installation, dependency vulnerability reporting, ESLint, and TypeScript checking. It does not run database integration tests or establish PostgreSQL RLS correctness. See [full quality evidence](../QUALITY_EVIDENCE.md).

Priority verification cases:

1. A user from workspace A cannot read workspace B audit records.
2. A regular member cannot change or remove workspace memberships.
3. An admin cannot escalate another member to admin or manage another admin.
4. An invitation cannot grant membership before email confirmation.
5. Expired, revoked, duplicate, or mismatched invitations cannot grant access.

**Maturity:** Active development. This case study does not claim independent security review or production hardening.

## 6. Next milestones

- Database-level tests for RLS and privileged functions.
- Integration tests for lead and deal lifecycle transitions.
- Production build validation.
- Error monitoring, backup/recovery procedures, and operational runbooks.

## 7. What this project demonstrates

The central engineering concern is the placement of trust boundaries. A polished interface is useful, but multi-tenant software depends on enforcing authorization where data is read and changed—and proving those rules with tests.
