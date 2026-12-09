<div align="center">

# Ather Co-Pilot — AI Workspace for Documents, Code & Knowledge

**Full-stack AI productivity workspace combining Next.js 15, Google Gemini 2.5 Flash, Genkit, Clerk auth, and Firebase Firestore.**

<p>
  <img src="https://img.shields.io/badge/Status-Live_Demo_Deployed-16a34a?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/Source-Private_Core-111827?style=for-the-badge" alt="Private Core" />
  <img src="https://img.shields.io/badge/Docs_%26_Releases-Public-2563eb?style=for-the-badge" alt="Public Docs" />
  <a href="https://ather-copilot.vercel.app/"><img src="https://img.shields.io/badge/Live_Portal-Visit-0891b2?style=for-the-badge" alt="Live Portal" /></a>
</p>

</div>

---

> **Repository Notice:** This public repository is the official **documentation, release-notes, roadmap, and issue-tracking hub** for `AtherCopilot`. To protect intellectual property, credentials, and production security, the underlying source code is maintained privately in `AtherCopilot-core`.

## Overview

Ather Co-Pilot: AI-powered productivity workspace for real-time PDF/URL RAG analysis, code generation, and chat built with Next.js 15, Gemini 2.5 Flash, Genkit, Clerk, and Firebase. Public docs & updates.

## Key Capabilities

- **Multi-Document & URL RAG**: Real-time ingestion and streaming Q&A across uploaded PDFs and web URLs.
- **Identity-Bridged Auth**: Clerk authentication bridged via custom token minting into Firebase Firestore security rules.
- **Unified Workspace**: Intelligent chat, code generation, and knowledge analysis in one Next.js 15 web application.

## High-Level Architecture

```mermaid
flowchart LR
  User["Next.js 15 Workspace"] --> Auth["Clerk -> Firebase Token Bridge"]
  User --> Genkit["Google Genkit + Gemini 2.5 Flash"]
  Genkit --> Store["Firestore + Embedding Index"]
```

## Technology Stack

| Component / Technology |
|---|
| `Next.js 15` |
| `TypeScript` |
| `Google Gemini 2.5 Flash` |
| `Google Genkit` |
| `Firebase Firestore` |
| `Clerk Auth` |
| `Tailwind CSS` |

## Latest Updates

### Vercel Deployment & Branding Polish (2026-04-16)
- Finalized Vercel production deployment and unified Ather Co-Pilot branding across workspace modules.

See [CHANGELOG.md](./CHANGELOG.md) for the full milestone history and [Releases](../../releases) for tagged announcements.

## Documentation & Governance

- [Changelog & Release History](./CHANGELOG.md)
- [Security & Vulnerability Disclosure](./SECURITY.md)
- [Contributing & Issue Guidelines](./CONTRIBUTING.md)
- [Open an Issue or Feature Request](../../issues/new/choose)

## Contact

- **Author:** Harsh Pandhe
- **Portfolio:** [harshpandhe.com](https://harshpandhe.com)
- **LinkedIn:** [linkedin.com/in/harshpandhe](https://www.linkedin.com/in/harshpandhe/)
- **Email:** [harshpandhehome@gmail.com](mailto:harshpandhehome@gmail.com)
