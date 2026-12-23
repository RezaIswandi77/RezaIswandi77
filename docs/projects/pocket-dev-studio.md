# Case Study / Pocket Dev Studio

> A native Android coding workspace exploring developer workflows under mobile hardware and platform constraints.

[Repository](https://github.com/RezaIswandi77/pocket-dev-studio.) · [Architecture decisions](https://github.com/RezaIswandi77/pocket-dev-studio./tree/main/docs/decisions)

## 1. Problem framing

A smartphone is not a smaller laptop. Memory, storage, screen size, input methods, filesystem access, and process execution all impose different constraints.

The project explores a mobile-first developer workspace rather than attempting to reproduce every feature of a desktop IDE.

## 2. System outline

![Pocket Dev Studio conceptual workflow architecture](../../assets/architecture/pocket-dev-studio.svg)

This is a conceptual workflow map based on the project's documented design. It is not a guarantee of identical behavior across Android versions or storage providers.

## 3. Resource-aware design

The project documents explicit upper bounds for local inspection and context construction:

| Operation | Documented limit |
|---|---:|
| Project scan | 600 files / 10 directory levels |
| Manifest inspection | 12 files / 12 KB each / 48 KB total |
| Source context extraction | 80 files / 16 KB each / 512 KB total |
| Visible symbol matches | 80 |
| Context bundle | 8 files / 8 KB each / 32 KB total |
| Task planner candidates | Up to 8 paths after neighbor expansion |
| Multi-file proposal | 1–10 files / 64 KB per replacement |

These are guardrails for resource use, not performance guarantees or proof that every relevant file will be discovered.

## 4. Human approval as an architectural boundary

### AI output is a proposal

The developer chooses the provider, base URL, and model. The request is editable, and source context is sent only after an explicit action. Provider output is treated as untrusted proposed text.

### File changes are reviewed

The app presents proposed targets and content before replacement. It re-reads the original target and compares it with the reviewed version to detect stale-file changes.

Multi-file replacement is sequential, not atomic. If a later write fails, earlier writes are subject to best-effort rollback; this is not a transactional guarantee.

### Terminal commands remain deliberate

Termux is optional and separately installed. The app prepares command text for inspection and confirmation. Quick actions populate the command editor; they do not execute commands automatically.

## 5. Known limitations

- Heuristic source analysis is not a compiler, language server, or complete dependency graph.
- Bounded scans can omit relevant files in larger projects.
- Android Storage Access Framework providers differ in supported operations.
- Remote AI depends on network and provider availability; source sharing requires user care.
- Termux must be separately installed and configured.
- No local language model is bundled in the application.
- Sequential file writes cannot guarantee atomic multi-file updates.

## 6. Verification status

**Validated workflow snapshot:** [Android build run #51442315484](https://github.com/RezaIswandi77/pocket-dev-studio./actions/runs/51442315484), for source commit [`1b5d1aab`](https://github.com/RezaIswandi77/pocket-dev-studio./commit/1b5d1aab25b6a54881f8437d584fa8e0c07f5538), completed successfully on 2026-12-23.

The workflow passed manifest validation, the configured `testDebugUnitTest` task, `assembleDebug`, and debug APK artifact upload. This is CI evidence for that commit—not proof of complete feature correctness, device compatibility, release signing, or production readiness. See [full quality evidence](../QUALITY_EVIDENCE.md).

Further verification is required for:

1. Scan limits, exclusions, and unsafe path handling.
2. Storage Access Framework behavior across providers.
3. Stale-file detection and partial multi-file failure.
4. Malformed AI proposals and provider failures.
5. Termux cancellation, permission denial, and result delivery.
6. End-to-end behavior on a low-memory Android device.

**Maturity:** Active development.

## 7. Next milestones

- Continue extracting pure logic from the main activity and test it independently.
- Verify clean-checkout build reproducibility.
- Improve editor ergonomics and project navigation.
- Test file operations and command execution boundaries.
- Define a stable extension boundary only after core workflows are reliable.

## 8. What this project demonstrates

The central challenge is balancing capability with control on constrained hardware. The project treats bounded resource use, explicit transmission, reviewed file changes, and deliberate command execution as design concerns—not optional interface details.
