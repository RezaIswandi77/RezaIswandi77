<!-- Reza Iswandi | Independent Software Development Portfolio -->

<div align="center">
  <img src="assets/profile-header.svg" alt="Reza Iswandi — Independent Engineering" width="100%" />

  <p><strong>INDEPENDENT SOFTWARE DEVELOPER · FULL-STACK & ANDROID · PRODUCT BUILDER</strong></p>
  <p>Designing, building, and validating useful software systems.</p>

  <p>
    <a href="#selected-work">Selected work</a> ·
    <a href="#engineering-evidence">Engineering evidence</a> ·
    <a href="#technical-toolkit">Technical toolkit</a> ·
    <a href="#principles">Principles</a>
  </p>
  <p>
    <a href="docs/ENGINEERING_PORTFOLIO.md">Engineering portfolio</a> ·
    <a href="docs/QUALITY_EVIDENCE.md">CI & quality evidence</a> ·
    <a href="https://github.com/RezaIswandi77?tab=repositories">All repositories</a>
  </p>

  <p><strong>CORE TECHNOLOGIES</strong></p>
  <p>
    <img src="https://img.shields.io/badge/KOTLIN-7F52FF?style=flat-square&logo=kotlin&logoColor=white" alt="Kotlin" />
    <img src="https://img.shields.io/badge/TYPESCRIPT-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
    <img src="https://img.shields.io/badge/REACT-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React" />
    <img src="https://img.shields.io/badge/NEXT.JS-111111?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js" />
    <img src="https://img.shields.io/badge/NODE.JS-215732?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js" />
    <img src="https://img.shields.io/badge/POSTGRESQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
    <img src="https://img.shields.io/badge/THREE.JS-111111?style=flat-square&logo=threedotjs&logoColor=white" alt="Three.js" />
  </p>
  <p>
    <a href="https://github.com/RezaIswandi77/pocket-dev-studio/actions/workflows/android.yml"><img src="https://github.com/RezaIswandi77/pocket-dev-studio/actions/workflows/android.yml/badge.svg" alt="Pocket Dev Studio Android CI" /></a>
    <a href="https://github.com/RezaIswandi77/nexus-business-intelligence/actions/workflows/quality.yml"><img src="https://github.com/RezaIswandi77/nexus-business-intelligence/actions/workflows/quality.yml/badge.svg" alt="Nexus quality checks" /></a>
    <a href="https://github.com/RezaIswandi77/galaxy-engine/actions/workflows/android-apk.yml"><img src="https://github.com/RezaIswandi77/galaxy-engine/actions/workflows/android-apk.yml/badge.svg" alt="Galaxy Engine Android CI" /></a>
  </p>
</div>

---

## 00 / Engineering profile

I'm an independent software developer building applications end-to-end: interfaces, application logic, APIs, data models, authentication, persistence, and delivery workflows.

My work spans full-stack web development and Android applications. I approach engineering as a systems problem: define boundaries, make trade-offs explicit, account for operational constraints, and verify behavior with code and tests.

I value maintainability, clear technical reasoning, and useful outcomes over technology for its own sake. I document what is implemented, what has been tested, and what remains unverified.

<a id="selected-work"></a>

## 01 / Selected work

### 01 — [POCKET DEV STUDIO](https://github.com/RezaIswandi77/pocket-dev-studio)

**Android · Mobile developer environment**

A native Android workspace exploring practical coding workflows on resource-constrained devices, with a controlled path from project inspection to AI-assisted changes.

- **Stack:** Kotlin, Jetpack Compose, Android SDK, JUnit
- **Engineering focus:** Project navigation, bounded file operations, reviewed AI changes, and explicit command execution.
- **Status:** Active development.

Project notes:
- [System architecture](https://github.com/RezaIswandi77/pocket-dev-studio/blob/main/assets/system-architecture.svg)
- [AI change lifecycle](https://github.com/RezaIswandi77/pocket-dev-studio/blob/main/assets/ai-change-lifecycle.svg)
- [Engineering case study](docs/projects/pocket-dev-studio.md)

### 02 — [GALAXY ENGINE](https://github.com/RezaIswandi77/galaxy-engine)

**Android · Procedural 3D visualization**

An offline-first Android application for generating and exploring cinematic, galaxy-inspired 3D structures. Includes seeded generation, visual presets, touch camera controls, and a local library for saved configurations.

- **Stack:** TypeScript, Expo, React Native, Three.js, React Three Fiber, Expo GL
- **Engineering focus:** Procedural generation, rendering boundaries, touch interaction, offline persistence, and Android CI delivery.
- **Status:** Engineering alpha; Android APK build available. Recent interaction and storage changes still need physical-device validation.

Project links:
- [Source code](https://github.com/RezaIswandi77/galaxy-engine)
- [Latest Android CI build](https://github.com/RezaIswandi77/galaxy-engine/actions/runs/51788779403)
- [Engineering documentation](https://github.com/RezaIswandi77/galaxy-engine#readme)

### 03 — [NEXUS BUSINESS INTELLIGENCE](https://github.com/RezaIswandi77/nexus-business-intelligence)

**Business operations · Multi-tenant web application**

A sales operations workspace for organizing leads, deals, activities, and organization-scoped data.

- **Stack:** Next.js, React, TypeScript, PostgreSQL, Supabase Auth
- **Engineering focus:** Tenant boundaries, identity and authorization, auditability, and workflow quality.
- **Status:** Active development.

Project notes:
- [Engineering case study](docs/projects/nexus-business-intelligence.md)
- [Architecture and decisions](https://github.com/RezaIswandi77/nexus-business-intelligence/tree/main/docs)

<a id="engineering-evidence"></a>

## 02 / Engineering evidence

Evidence matters more than decorative activity counters. The following records point to specific automated workflow runs and their scope.

| Project | Recorded CI result | Evidence |
|:--|:--|:--|
| Pocket Dev Studio | Android debug build and configured JVM unit-test task passed for the recorded commit | [Workflow run ↗](https://github.com/RezaIswandi77/pocket-dev-studio/actions/runs/51442315484) |
| Galaxy Engine | Android APK distribution workflow completed successfully; quality checks passed for the recorded commit | [Android build ↗](https://github.com/RezaIswandi77/galaxy-engine/actions/runs/51788779403) · [Quality checks ↗](https://github.com/RezaIswandi77/galaxy-engine/actions/runs/51788779373) |
| Nexus Business Intelligence | ESLint and TypeScript checks passed for the recorded commit | [Workflow run ↗](https://github.com/RezaIswandi77/nexus-business-intelligence/actions/runs/51436816034) |

[Read the verification record, source commits, and limitations →](docs/QUALITY_EVIDENCE.md)

<details>
  <summary><strong>What CI does — and does not — prove</strong></summary>
  <ul>
    <li>A successful build proves that the configured workflow completed for a particular commit. It does not establish complete feature correctness or production readiness.</li>
    <li>A passing unit-test task only covers the tests that actually ran; it does not prove all application behavior.</li>
    <li>Galaxy Engine's latest camera and local-library changes still need physical-device validation.</li>
    <li>Nexus's lint and type-check results do not establish PostgreSQL RLS correctness, database integration coverage, or end-to-end security.</li>
    <li>Workflow links are dated evidence snapshots, not permanent guarantees about the current default branch.</li>
  </ul>
</details>

<a id="technical-toolkit"></a>

## 03 / Technical toolkit

<div align="center">
  <p><strong>APPLICATION DEVELOPMENT</strong></p>
  <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white" alt="Kotlin" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/Next.js-111111?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/Node.js-215732?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Three.js-111111?style=for-the-badge&logo=threedotjs&logoColor=white" alt="Three.js" />
</div>

| Domain | Technologies and practices |
|:--|:--|
| Web applications | TypeScript, JavaScript, React, Next.js, Node.js |
| Backend and data | API design, PostgreSQL, Supabase, Prisma, relational modeling |
| Android | Kotlin, Jetpack Compose, React Native, Expo |
| 3D graphics | Three.js, React Three Fiber, Expo GL |
| Quality and delivery | Git, GitHub Actions, linting, type checking, unit testing |
| Interface engineering | Responsive UI, component systems, design systems |

<details>
  <summary><strong>How to interpret this toolkit</strong></summary>
  This list reflects hands-on use or active exploration. It is not a claim of equal proficiency in every technology.
</details>

## 04 / Engineering principles

<a id="principles"></a>

- **Boundaries before features** — define ownership, permissions, and failure domains early.
- **Evidence before claims** — distinguish implemented behavior, tested behavior, and planned work.
- **Human control matters** — make sensitive actions, automation, and AI-assisted changes reviewable.
- **Constraints are design inputs** — account for device resources, operational realities, and user workflows.
- **Small verified steps** — prefer testable improvements over large, opaque rewrites.

## 05 / Current engineering direction

The current direction is to deepen application architecture, Android development, backend engineering, and controlled AI integration through projects with real implementation constraints.

1. Continue developing Pocket Dev Studio's core engineering foundation.
2. Validate Galaxy Engine on physical Android devices and expand its rendering and export capabilities.
3. Strengthen tenant-isolation and lifecycle tests in Nexus Business Intelligence.
4. Improve reproducible quality checks and technical documentation across projects.

## 06 / Collaboration

Open to thoughtful collaboration, technical discussion, code review, and learning from experienced engineers and product builders.

<div align="center">
  <sub>BUILD DELIBERATELY · VERIFY THE DETAILS · SHIP USEFUL SYSTEMS</sub>
</div>
