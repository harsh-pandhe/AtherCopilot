<div align="center">

# Ather Co-Pilot — AI Workspace for Documents, Code & Knowledge

**Full-stack AI productivity workspace combining Next.js 15, Google Gemini 2.5 Flash, Genkit, Clerk auth, and Firebase Firestore.**

<p>
  <img src="https://img.shields.io/badge/Domain-AI_Productivity_Workspace-0f172a?style=for-the-badge" alt="Domain" />
  <img src="https://img.shields.io/badge/Status-Live_Demo_Deployed-16a34a?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/Source-Private_Core-111827?style=for-the-badge" alt="Private Core" />
  <img src="https://img.shields.io/badge/Docs_%26_Releases-Public-2563eb?style=for-the-badge" alt="Public Docs" />
  <a href="https://ather-copilot.vercel.app/"><img src="https://img.shields.io/badge/Live_Portal-Visit-0891b2?style=for-the-badge" alt="Live Portal" /></a>
</p>

<sub>
  <a href="#overview">Overview</a> ·
  <a href="#metrics">Metrics &amp; Validation</a> ·
  <a href="#architecture">System Architecture</a> ·
  <a href="#runtime-flow">Runtime Flow</a> ·
  <a href="#lifecycle">Lifecycle</a> ·
  <a href="#subsystems">Subsystems</a> ·
  <a href="#roadmap">Roadmap &amp; Releases</a> ·
  <a href="#faq">FAQ</a> ·
  <a href="#contact">Contact</a>
</sub>

</div>

---

> **Dual-Repository Security Notice:** This public repository is the official **product showcase, architecture documentation, changelog, roadmap, and issue-tracking hub** for `AtherCopilot`. To protect proprietary source code, credentials, and production security, the underlying implementation is maintained privately in `AtherCopilot-core`.

<a name="overview"></a>
## 1. Overview & Motivation

### The Problem
Knowledge workers constantly bounce between chat tabs, PDF readers, code snippets, and web links without persistent context or unified document-grounded identity security.

### The Solution
**Ather Co-Pilot** unifies real-time PDF and URL RAG analysis, intelligent chat, and code generation in a live Next.js 15 workspace powered by **Google Gemini 2.5 Flash**, **Google Genkit**, **Clerk Auth**, and a custom **Clerk-to-Firebase token-minting bridge** for secure Firestore persistence.

### Key Capabilities
- **Multi-Document & URL RAG**: Real-time ingestion and streaming Q&A across uploaded PDFs and web URLs.
- **Identity-Bridged Auth**: Clerk authentication bridged via custom token minting into Firebase Firestore security rules.
- **Unified Workspace**: Intelligent chat, code generation, and knowledge analysis in one Next.js 15 web application.

---

<a name="metrics"></a>
## 2. Verified Metrics & Validation

| Metric / Dimension | Observed Result | Scope & Notes |
|---|---|---|
| **Live Deployment** | `ather-copilot.vercel.app` | Production Next.js 15 deployment on Vercel |
| **AI Stack** | `Gemini 2.5 Flash + Genkit` | Streaming multi-document & URL RAG responses |
| **Security Architecture** | `Clerk -> Firebase Bridge` | Cryptographically minted custom tokens enforcing per-user Firestore rules |

---

<a name="architecture"></a>
## 3. System Architecture

```mermaid
flowchart LR
  User["Next.js 15 Workspace"] --> Auth["Clerk -> Firebase Token Bridge"]
  User --> Genkit["Google Genkit + Gemini 2.5 Flash"]
  Genkit --> Store["Firestore + Embedding Index"]
```

---

<a name="runtime-flow"></a>
## 4. End-to-End Runtime Flow

```mermaid
sequenceDiagram
  autonumber
  participant User as Next.js 15 UI
  participant Clerk as Clerk Auth
  participant Bridge as Token Minting Endpoint
  participant Genkit as Google Genkit + Gemini 2.5 Flash
  participant FS as Firebase Firestore
  User->>Clerk: Sign in
  Clerk->>Bridge: Exchange verified session for Firebase custom token
  User->>Genkit: Upload PDF / URL & prompt
  Genkit->>FS: Retrieve user-scoped embeddings & save thread
  Genkit-->>User: Stream grounded answer
```

---

<a name="lifecycle"></a>
## 5. Operational State Lifecycle

```mermaid
stateDiagram-v2
  [*] --> Authenticated: Clerk -> Firebase Bridge
  Authenticated --> Indexing: Upload PDF or URL
  Indexing --> Ready: Embeddings Stored in Firestore
  Ready --> Streaming: Gemini 2.5 Flash RAG Response
```

---

<a name="subsystems"></a>
## 6. Subsystems & Technology Stack

### Core Subsystems

| Subsystem | Role | Technical Summary |
|---|---|---|
| **RAG Ingestion Pipeline** | PDF & URL Indexing | Chunks documents and web pages into an embedding store for grounded citations. |
| **Genkit AI Flows** | Gemini 2.5 Flash | Streaming chat, code synthesis, and structured document analysis. |
| **Auth-to-DB Bridge** | Clerk + Firebase Rules | Propagates Clerk user identity cleanly into Firebase Firestore security rules. |

### Technology Stack
`Next.js 15` `TypeScript` `Google Gemini 2.5 Flash` `Google Genkit` `Firebase Firestore` `Clerk Auth` `Tailwind CSS`

---

<a name="roadmap"></a>
## 7. Roadmap & Recent Releases

### Milestone Matrix

| Milestone | Status | Summary |
|---|---|---|
| **Live Production Workspace** | `Completed` | Deployed on Vercel (`https://ather-copilot.vercel.app/`). |
| **Workspace Security Split** | `Completed` | Moved application code & Firestore rules to private `AtherCopilot-core`. |

### Recent Release Notes

### Public Showcase Split (2026-12-09)
- Privatized application source in `AtherCopilot-core`; keeping public documentation, release notes, and live demo links here.

### Vercel Deployment & Branding Polish (2026-04-16)
- Finalized Vercel production deployment and unified Ather Co-Pilot branding across workspace modules.

Full milestone history: [CHANGELOG.md](./CHANGELOG.md) · Tagged releases: [GitHub Releases](../../releases)

---

## 8. Governance, Security & Feedback

| Resource | Purpose | Link |
|---|---|---|
| **Changelog** | Chronological milestone & release log | [CHANGELOG.md](./CHANGELOG.md) |
| **Security Policy** | Private vulnerability disclosure (`harshpandhehome@gmail.com`) | [SECURITY.md](./SECURITY.md) |
| **Contributing** | Bug reports, feature requests, and docs PR workflow | [CONTRIBUTING.md](./CONTRIBUTING.md) |
| **License Notice** | Proprietary source protection & public docs terms | [LICENSE](./LICENSE) |
| **Issue Tracker** | Report bugs or request features cleanly | [Open an Issue](../../issues/new/choose) |

---

<a name="faq"></a>
## 9. Frequently Asked Questions

<details>
<summary><strong>Can I try Ather Co-Pilot live?</strong></summary>

Yes — visit https://ather-copilot.vercel.app/.

</details>

<details>
<summary><strong>Where is the private source repo?</strong></summary>

Maintained privately in `AtherCopilot-core`.

</details>

---

<a name="contact"></a>
## Contact & Links

<p align="center">
  <a href="https://harshpandhe.com"><img src="https://img.shields.io/badge/Portfolio-harshpandhe.com-0891b2?style=for-the-badge" alt="Portfolio" /></a>
  <a href="https://cal.com/harshpandhe"><img src="https://img.shields.io/badge/Book_a_15--min_chat-Cal.com-7c3aed?style=for-the-badge" alt="Book a call" /></a>
  <a href="https://www.linkedin.com/in/harshpandhe/"><img src="https://img.shields.io/badge/LinkedIn-Harsh_Pandhe-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://x.com/HarshPandhe"><img src="https://img.shields.io/badge/X-@HarshPandhe-000000?style=for-the-badge&logo=x&logoColor=white" alt="X" /></a>
  <a href="https://dev.to/harshpandhe"><img src="https://img.shields.io/badge/Dev.to-harshpandhe-0A0A0A?style=for-the-badge&logo=devdotto&logoColor=white" alt="Dev.to" /></a>
  <a href="mailto:harshpandhehome@gmail.com"><img src="https://img.shields.io/badge/Email-harshpandhehome@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

- **Maintainer:** [Harsh Pandhe](https://github.com/harsh-pandhe) · Navi Mumbai, India
- **Email:** [harshpandhehome@gmail.com](mailto:harshpandhehome@gmail.com)
- **Portfolio:** [harshpandhe.com](https://harshpandhe.com)

