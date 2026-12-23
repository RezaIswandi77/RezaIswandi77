# Engineering Portfolio

> A technical overview of selected independent projects. This document separates implemented scope from active work and future direction.

## Featured systems

### 1. Nexus Business Intelligence

**Domain:** Sales operations and business intelligence  
**Repository:** [RezaIswandi77/nexus-business-intelligence-](https://github.com/RezaIswandi77/nexus-business-intelligence-)

#### Problem space

Small and growing sales teams need a shared view of organizations, customers, leads, deals, activities, and sales performance without mixing data between organizations.

#### Engineering approach

- **Application:** Next.js 15, React 19, TypeScript
- **Identity:** Supabase Auth and server-side session handling
- **Persistence:** PostgreSQL
- **Authorization boundary:** organization membership and PostgreSQL Row Level Security (RLS)
- **Operational domain:** leads, deals, activities, targets, and audit events

#### Architectural decisions

See [ADR 0001: Audit Trail and Workspace Governance](https://github.com/RezaIswandi77/nexus-business-intelligence-/blob/main/docs/decisions/0001-audit-trail-and-workspace-governance.md) for the implemented database audit triggers, membership governance, invitation lifecycle, trade-offs, and remaining security-test requirements.


1. **Enforce tenant boundaries in the database.** UI filtering is not a security boundary. RLS policies should determine which rows a signed-in user can access.
2. **Keep identity and authorization distinct.** Authentication establishes who the user is; organization membership determines the scope of their access.
3. **Treat auditability as a domain concern.** Selected data changes should be traceable rather than relying exclusively on application logs.
4. **Make security assumptions explicit.** Tenant isolation must be tested with multiple users and organizations, not inferred from a successful happy-path login.

#### Current maturity

Active portfolio project. The repository contains architecture and security documentation and a GitHub Actions quality workflow. The workflow currently validates linting and TypeScript; it should not be interpreted as proof of production readiness or complete authorization coverage.

#### Next engineering milestones

- Automated tests for cross-organization access and RLS policies
- Integration tests for lead/deal lifecycle transitions
- Production build validation
- Error monitoring, backup/recovery procedures, and operational runbooks

---

### 2. Pocket Dev Studio

**Domain:** Mobile developer productivity  
**Repository:** [RezaIswandi77/pocket-dev-studio](https://github.com/RezaIswandi77/pocket-dev-studio)

#### Problem space

A phone is a constrained development environment: memory, storage, input ergonomics, and execution capabilities differ significantly from a desktop workstation. A useful mobile coding environment must account for those constraints rather than simply imitate a desktop IDE.

#### Engineering direction

- **Platform:** Native Android
- **UI:** Kotlin and Jetpack Compose
- **Workflow:** project/file navigation and editing
- **Execution integration:** Termux command bridge with explicit user confirmation
- **AI interaction:** reviewable proposals rather than silent modifications

#### Design principles

See [ADR 0001: Bounded Context and Human-Approved File Changes](https://github.com/RezaIswandi77/pocket-dev-studio./blob/main/docs/decisions/0001-bounded-context-and-reviewed-execution.md) for the implemented resource limits, explicit AI transmission, reviewed file replacement, Termux execution boundaries, and outstanding verification work.


1. **Mobile-first constraints.** Keep workflows practical for limited screen space and device resources.
2. **Explicit execution.** Commands and potentially destructive operations should require clear user intent.
3. **Human review.** AI-generated changes should be inspectable before they are applied.
4. **Offline-oriented workflow.** Core editing and navigation should not depend on a continuously available remote AI service.

#### Current maturity

Active development. The project has a documented direction and a previously successful Android debug build workflow. Build artifacts and current source should be checked before treating any specific feature as release-ready.

#### Next engineering milestones

- Verify install/build reproducibility from a clean checkout
- Add tests for file operations and command execution boundaries
- Improve editor ergonomics and project navigation
- Define a stable plugin/extension boundary before expanding integrations

---

## Engineering themes

Across these projects, several recurring concerns shape the implementation:

| Theme | Practical interpretation |
| --- | --- |
| Security by boundary | Enforce access where data is stored and processed |
| Explicit control | Make permissions, commands, and destructive actions visible |
| Constrained environments | Design around actual device and operational limits |
| Maintainability | Document architecture and keep workflows reproducible |
| Evidence-based maturity | Distinguish shipped behavior from planned capability |

## How to evaluate this portfolio

For each repository, review the source code, commit history, documentation, and automated checks. The project descriptions above are summaries, not substitutes for technical verification.

**Status vocabulary**
- **Active development:** implementation is ongoing; behavior and interfaces may change.
- **Validated workflow:** a specific automated workflow passed at a particular commit.
- **Production-ready:** intentionally not claimed for these projects at this stage.

---

*This portfolio is maintained as the projects evolve. Update maturity statements only after verifying the corresponding code and tests.*
