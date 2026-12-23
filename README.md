<!-- Reza Iswandi | Independent Engineering Portfolio -->

<div align="center">
  <img src="assets/profile-header.svg" alt="Reza Iswandi — Independent Engineering" width="100%" />

  <p><strong>SOFTWARE ENGINEER · FULL-STACK DEVELOPER · INDEPENDENT PRODUCT BUILDER</strong></p>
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

  <p>
    <img src="https://img.shields.io/badge/FOCUS-APPLICATION%20ENGINEERING-101820?style=for-the-badge&labelColor=101820&color=7CFFB2" alt="Focus: Application Engineering" />
    <img src="https://img.shields.io/badge/BUILDING-POCKET%20DEV%20STUDIO-101820?style=for-the-badge&labelColor=101820&color=7CFFB2" alt="Building Pocket Dev Studio" />
    <img src="https://img.shields.io/badge/BASE-INDONESIA-101820?style=for-the-badge&labelColor=101820&color=7CFFB2" alt="Based in Indonesia" />
  </p>
  <p>
    <img src="https://img.shields.io/badge/ENGINEERING-FULL--STACK-263238?style=flat-square&logo=github&logoColor=white" alt="Full-stack engineering" />
    <img src="https://img.shields.io/badge/PLATFORM-ANDROID-3DDC84?style=flat-square&logo=android&logoColor=101820" alt="Android platform" />
    <img src="https://img.shields.io/badge/PLATFORM-WEB%20APPLICATIONS-3178C6?style=flat-square&logo=googlechrome&logoColor=white" alt="Web applications" />
    <img src="https://img.shields.io/badge/APPROACH-INDEPENDENT%20BUILDER-7CFFB2?style=flat-square&logo=opensourceinitiative&logoColor=101820" alt="Independent product builder" />
  </p>
  <p>
    <a href="https://github.com/RezaIswandi77/pocket-dev-studio./actions/workflows/android.yml"><img src="https://github.com/RezaIswandi77/pocket-dev-studio./actions/workflows/android.yml/badge.svg" alt="Pocket Dev Studio Android CI" /></a>
    <a href="https://github.com/RezaIswandi77/nexus-business-intelligence-/actions/workflows/quality.yml"><img src="https://github.com/RezaIswandi77/nexus-business-intelligence-/actions/workflows/quality.yml/badge.svg" alt="Nexus quality checks" /></a>
  </p>
</div>

---

<p align="center">
  <img src="assets/pocket-dev-studio-showcase.svg" alt="Pocket Dev Studio: project inspection, reviewed AI proposals, and developer-controlled execution" width="100%" />
</p>

## 00 / Engineering profile

I'm an independent developer building software end-to-end: interfaces, application logic, APIs, data models, authentication, and delivery workflows.

I approach engineering as a systems problem. I define boundaries, make trade-offs explicit, account for operational constraints, and verify behavior with code and tests. I value maintainability and useful outcomes over technology for its own sake.

<a id="selected-work"></a>

## 01 / Selected work

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/RezaIswandi77/pocket-dev-studio.">01 — POCKET DEV STUDIO</a></h3>
      <p><strong>Android · Mobile developer environment</strong></p>
      <p>A native Android workspace exploring practical coding workflows on resource-constrained devices, with a controlled path from project inspection to AI-assisted changes.</p>
      <p><code>Kotlin</code> <code>Jetpack Compose</code> <code>Android SDK</code> <code>JUnit</code></p>
      <p><strong>Engineering focus</strong><br/>Project navigation, bounded file operations, reviewed AI changes, and explicit command execution.</p>
      <p><sub>STATUS · Active development</sub></p>
      <p>
        <a href="https://github.com/RezaIswandi77/pocket-dev-studio./blob/main/assets/system-architecture.svg">System map ↗</a><br/>
        <a href="https://github.com/RezaIswandi77/pocket-dev-studio./blob/main/assets/ai-change-lifecycle.svg">AI change lifecycle ↗</a><br/>
        <a href="docs/projects/pocket-dev-studio.md">Engineering case study →</a>
      </p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/RezaIswandi77/nexus-business-intelligence-">02 — NEXUS BUSINESS INTELLIGENCE</a></h3>
      <p><strong>Business operations · Multi-tenant web application</strong></p>
      <p>A sales operations workspace for organizing leads, deals, activities, and organization-scoped data.</p>
      <p><code>Next.js 15</code> <code>React 19</code> <code>TypeScript</code> <code>PostgreSQL</code> <code>Supabase Auth</code></p>
      <p><strong>Engineering focus</strong><br/>Tenant boundaries, identity and authorization, auditability, and workflow quality.</p>
      <p><sub>STATUS · Active development</sub></p>
      <p>
        <a href="docs/projects/nexus-business-intelligence.md">Engineering case study →</a><br/>
        <a href="https://github.com/RezaIswandi77/nexus-business-intelligence-/tree/main/docs">Architecture & decisions ↗</a>
      </p>
    </td>
  </tr>
</table>

<p align="center">
  <img src="assets/project-map.svg" alt="Project map showing business systems and mobile developer tooling" width="100%" />
</p>

<a id="engineering-evidence"></a>

## 02 / Engineering evidence

Evidence matters more than decorative activity counters. These are specific workflow results with documented scope and limitations.

| Project | Verified automation | Evidence |
|:--|:--|:--|
| Pocket Dev Studio | Android debug build and configured JVM unit-test task passed in CI | <a href="https://github.com/RezaIswandi77/pocket-dev-studio./actions/runs/51442315484">Workflow run ↗</a> |
| Nexus Business Intelligence | ESLint and TypeScript checks passed in CI | <a href="https://github.com/RezaIswandi77/nexus-business-intelligence-/actions/runs/51436816034">Workflow run ↗</a> |

<p><a href="docs/QUALITY_EVIDENCE.md">Read the verification record, source commits, and explicit limitations →</a></p>

<details>
  <summary><strong>What these checks do — and do not — prove</strong></summary>
  <ul>
    <li>Pocket's workflow demonstrates that its configured unit-test task and debug APK build completed for the recorded commit. It does not establish device-level behavior, release readiness, or complete feature correctness.</li>
    <li>Nexus's workflow demonstrates lint and type-check completion. It does not establish PostgreSQL RLS correctness, database integration coverage, or end-to-end security.</li>
    <li>Workflow results are dated evidence snapshots, not permanent guarantees about the current default branch.</li>
  </ul>
</details>

<a id="technical-toolkit"></a>

## 03 / Technical toolkit

<div align="center">
  <p><strong>CORE APPLICATION STACK</strong></p>
  <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white" alt="Kotlin" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/Next.js-111111?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/Node.js-215732?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
</div>

| Domain | Technologies |
|:--|:--|
| Web application | TypeScript, JavaScript, React, Next.js, Node.js |
| Backend & data | API design, PostgreSQL, Supabase, Prisma, relational modeling |
| Android | Kotlin, Jetpack Compose, Java |
| Quality & delivery | Git, GitHub Actions, linting, type checking, unit testing |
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

The current focus is to deepen application architecture, Android development, backend engineering, and controlled AI integration through projects with real implementation constraints.

1. Improve modularity and test coverage in Pocket Dev Studio.
2. Strengthen tenant-isolation and lifecycle tests in Nexus.
3. Build reproducible quality checks and clearer engineering documentation.

## 06 / Collaboration

Open to thoughtful collaboration, code review, and technically challenging problems.

<div align="center">
  <sub>BUILD DELIBERATELY · VERIFY THE DETAILS · SHIP USEFUL SYSTEMS</sub>
</div>
