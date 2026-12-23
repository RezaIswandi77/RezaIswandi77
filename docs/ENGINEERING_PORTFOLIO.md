# Engineering Portfolio

> Technical case studies for selected independent software projects. Each page separates documented implementation, design rationale, known limitations, and future verification.

## Featured case studies

| Project | Domain | Focus | Current maturity |
|---|---|---|---|
| [Pocket Dev Studio](projects/pocket-dev-studio.md) | Android developer tooling | Bounded local workflows, reviewed AI changes, deliberate execution | Active development |
| [Nexus Business Intelligence](projects/nexus-business-intelligence.md) | Business systems | Multi-tenant access, auditability, workspace governance | Active development |

## Engineering themes

- **Security by boundary** — enforce access where data is stored and processed.
- **Explicit control** — make permissions, commands, and destructive actions visible.
- **Constrained environments** — design around device and operational limits.
- **Maintainability** — document architecture and keep workflows reproducible.
- **Evidence-based maturity** — distinguish implemented behavior from tested behavior and future plans.

## Verification record

See [Quality Evidence](QUALITY_EVIDENCE.md) for dated CI runs, source commit references, verified workflow steps, and explicit limits of what those checks prove.

## How to evaluate this portfolio

Review the linked source repositories, commit history, architecture decision records, and automated checks. These case studies summarize design intent and documented implementation; they are not substitutes for source review or independent verification.

**Status vocabulary**
- **Active development:** implementation is ongoing; behavior and interfaces may change.
- **Validated workflow:** a specific automated workflow passed at a particular commit.
- **Production-ready:** not claimed for these projects at this stage.

---

*Update these case studies only after verifying the corresponding source, tests, and workflows.*
