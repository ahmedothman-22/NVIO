<div align="center">
  
<img width="100%" alt="NVIO banner: Personal Growth Intelligence Platform" src="./assets/nvio_banner.png" />

# NVIO
### **Personal Growth Intelligence Platform**
*Understand Yourself. Discover Your Needs. Evolve.*

<p align="center">
  <img src="https://img.shields.io/badge/Flutter-02569B?style=flat&logo=flutter&logoColor=white" alt="Flutter" />
  <img src="https://img.shields.io/badge/Firebase-FFCA28?style=flat&logo=firebase&logoColor=black" alt="Firebase" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/Vercel-000000?style=flat&logo=vercel&logoColor=white" alt="Vercel" />
  <a href="https://github.com/ahmedothman-22">
    <img src="https://img.shields.io/badge/Developer-%40ahmedothman--22-6552DD?style=flat&logo=github" alt="Developer Profile" />
  </a>
</p>

</div>

**NVIO** is a cross-platform Flutter mobile application designed for university students and young adults to unify daily self-understanding, explainable pattern discovery, ML-assisted productivity estimation, and structured personal evolution.

## Why NVIO?

Many students are ambitious but face too many choices and little clarity about which goals actually fit them. To-do apps organize what you have already decided; general AI assistants rarely keep a maintained understanding of you. NVIO targets this **Personal Growth Gap**: the distance between wanting to grow and knowing your needs well enough to choose a suitable path.


## App Experience 

> 🎬 **Watch the NVIO App Experience:**

https://github.com/user-attachments/assets/7ec2cd8a-571c-4efd-b7f8-a481e3bd37ce

<p align="center">
  <a href="https://drive.google.com/file/d/1KfCHlrskRFUilV1UKqjlRWsCjuBs-Mpt/view?usp=drive_link" target="_blank">
    <img src="https://img.shields.io/badge/NVIO-Final%20Video-4285F4?style=for-the-badge&logo=googledrive&logoColor=white" alt="NVIO - Final Video" />
  </a>
</p>

<p align="center">
  <a href="https://drive.google.com/file/d/1DeldNoY5J42w1qiN5cppjHnH_TnyHkVM/view?usp=sharing" target="_blank">
    <img src="https://img.shields.io/badge/Download-Android%20APK-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Download Android APK" />
  </a>
  &nbsp;
  <a href="https://drive.google.com/file/d/1KfCHlrskRFUilV1UKqjlRWsCjuBs-Mpt/view?usp=drive_link" target="_blank">
    <img src="https://img.shields.io/badge/NVIO-Final%20Video-4285F4?style=for-the-badge&logo=googledrive&logoColor=white" alt="NVIO - Final Video" />
  </a>
</p>

## Core Framework

NVIO connects personal growth into one continuous loop governed by **Consent-First** privacy and **Human-in-the-Loop** control:

1. **Understand Me** — Onboarding, Personal Profile, Daily Check-ins (mood, energy, mental stress), Independent Reflections, and granular `PrivacyConsent` controls.
2. **Discover Me** — Default and custom Life Areas, explainable behavioral pattern analysis, transparent recommendations, and an experimental ML-based **Productivity Estimate**.
3. **Evolve With Me** — Personal Goals decomposed into modular Growth Steps, a decoupled Daily Planner, Focus Sessions, My Library, and the **NVIO Personal Assistant** (with explicit `ActionProposal` approval).

## Tech Stack

| Layer | Technology | Status |
| :--- | :--- | :--- |
| **Mobile Client** | Flutter (Dart) — Android & iOS (Arabic RTL & English) | Implemented |
| **Authentication** | Firebase Authentication (Email/Password & Google Sign-In) | Implemented |
| **Database & Sync** | Cloud Firestore (NoSQL) with Local Offline Persistence | Implemented |
| **ML Inference API** | FastAPI + `scikit-learn` (Linear Regression) on Vercel | Implemented |
| **NVIO Assistant AI** | Abstracted LLM Service (Custom / Self-Hosted LLM R&D) | Planned (Phase 3) |

<p align="center">
  <img width="100%" alt="nvio divider" src="./assets/nvio_divider.png" />  
</p>

## Repository Structure

```text
NVIO/
├── mobile-app/                     # Flutter mobile application (Client)
├── ai/
│   ├── focus-productivity-api/     # FastAPI + scikit-learn ML API (Vercel)
│   └── README.md
├── docs/
│   ├── product/
│   │   ├── 01-SRS.pdf
│   │   └── 02-System-Analysis-and-Domain-Model.pdf
│   ├── technical/
│   │   ├── 03-System-Architecture-and-Data-Design.pdf
│   │   └── 04-Technical-and-Development-Plan.pdf
│   ├── proposal/
│   │   └── NVIO-Final_Proposal.pdf
│   └── README.md                   # Documentation index & reading order
├── assets/
│   ├── presentations/              # Project slide decks
│   ├── Video/               
├── prototype/
│   └── NVIO_updated.html                  # Interactive HTML product demo (mock data)
├── .gitignore
└── README.md
```
### Quick Links

- **Android App (APK):** [Download NVIO APK ](https://drive.google.com/file/d/1DeldNoY5J42w1qiN5cppjHnH_TnyHkVM/view?usp=sharing)
- **Documentation Index:** [`docs/README.md`](./docs/README.md)
- **Final Academic Proposal:** [`NVIO-Final_Proposal.pdf`](./docs/proposal/NVIO-Final_Proposal.pdf)
- **ML Productivity API:** [`ai/focus-productivity-api/README.md`](./ai/focus-productivity-api/README.md) (`POST /predict`, `GET /health`)

- **Interactive Prototype:** [`prototype/index.html`](./prototype/NVIO_updated.html) *(static demo using mock data)*

## Privacy, Transparency & AI Safety

- **Strict Data Isolation:** Per-user data scoping enforced via Cloud Firestore Security Rules.
- **Explainable ML:** Productivity estimates (`0–100`) are clearly labeled as exploratory indications and displayed alongside the 5 user-provided input features.
- **Human-in-the-Loop:** No impactful change to tasks, goals, or priorities is executed without explicit user approval.
- **Non-Medical Boundary:** NVIO is a personal reflection and growth companion, not a medical or psychological diagnostic service.

<div align="center">

---

<div align="center">

#### Built with care by the **NVIO Team**
<sub>
  © 2026 <strong>NVIO Team</strong>. All rights reserved.<br/>
</sub>

***Understand Yourself. Discover Your Needs. Evolve.*** 🤖💜
</div>
