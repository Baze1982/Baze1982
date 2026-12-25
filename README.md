# Baze — Engineering Profile

**Semiconductor & EDA Engineer | AI Engineering Infrastructure | AI Systems Architecture & Governance**

23 years of semiconductor industry experience · Independent AI research and development · Japan (UTC+9)

## About Me

My background includes semiconductor engineering at Renesas Electronics and Sony Semiconductor Solutions, EDA tool evaluation and integration, engineering infrastructure, design workflow improvement, and field application engineering.

I now apply these engineering practices to AI-assisted development and operations: defining requirements, designing reusable infrastructure, separating responsibilities, and verifying outcomes before adoption.

**My goal is to reduce human workload while maintaining engineering quality, traceability, and human decision authority.**

## Featured Projects

| Project | Focus | Published scope |
| --- | --- | --- |
| [Personal AI-Assisted Engineering Infrastructure](https://github.com/Baze1982/personal-ai-engineering-infrastructure) | Integrated engineering environment, standardized workflows, research and knowledge management | Architecture, design and technical reports |
| [AI Engineering Standard Library (StdLib)](https://github.com/Baze1982/ai-engineering-standard-library) | Reusable Python components, deterministic processing and selective information transfer | Experimental source code, tests and benchmarks |
| [AI Operations Libraries (AOL)](https://github.com/Baze1982/personal-ai-engineering-infrastructure/tree/main/docs/research/05-ai-operations-libraries) | Context selection, authorization checks and workflow state management | Concept, design and isolated implementation verification |
| [AI Organization Architecture & Governance](https://github.com/Baze1982/ai-organization-architecture) | Role separation, decision authority and organizational architecture | Technical reports and a limited communication PoC |
| [AI Organization Observations](https://github.com/Baze1982/ai-organization-observations) | Observing AI organizational behavior and the effects of governance | Continuing observation reports |

## Selected Engineering Results

| Evaluation | Recorded result |
| --- | --- |
| StdLib R0.3.1 local development tests | 133/133 passed |
| StdLib synthetic selective retrieval | About 99.8% lower counted input-body tokens (10 selected rows from 8,192) |
| CRDU application comparison | 61 → 214 related records within a 32 KiB output limit (3.51×) |
| AOL implementation and verification | 39/39 requirements met after correction; 16/16 review findings resolved |
| AI Organization Observations, Report No. 02 | Examines the distinction between technical conformance, operational eligibility and net benefit |

These results reflect different local, isolated or observational evaluations. They do not establish production-wide efficiency, actual inference-cost savings, or fully autonomous operation. The CRDU comparison includes product-specific changes; the StdLib token experiment did not invoke an LLM.

## Research Direction — From EDA to AAD, Toward ADA

```mermaid
flowchart LR
    E["EDA<br/>Electronic Design Automation"] --> A["AAD<br/>AI-Assisted Design"]
    A --> D["ADA<br/>AI Design Automation"]
```

My research explores how semiconductor engineering practices can inform the transition from human-led AI-assisted design to coordinated AI engineering under human governance.

- Keep deterministic processing in software and reserve AI for interpretation and judgment.
- Design reusable components, clear interfaces and explicit permission boundaries.
- Separate implementation, review and final acceptance.
- Measure operational outcomes rather than equating more activity or more verification with better performance.

AAD and ADA describe a research direction. Fully autonomous engineering operations remain a research objective.

## Publications & Applications

- [Research and design documents — English / 日本語](https://github.com/Baze1982/personal-ai-engineering-infrastructure/tree/main/docs/research) — engineering infrastructure, database workflows, excessive QA, handover, StdLib and AOL.
- [AI Organization Observations — English / 日本語](https://github.com/Baze1982/ai-organization-observations) — AI-generated observation records and provisional analyses, not controlled experiments or independently verified conclusions.
- [AI Communication Platform](https://github.com/Baze1982/ai-organization-architecture/tree/main/docs/communication-platform) — PBX-inspired, limited browser-based AI communication PoC. Automated ChatGPT communication through the browser extension has been paused since 19 December 2026 pending review of applicable Terms of Use.
- [Personal Dashboard](https://github.com/Baze1982/personal-dashboard) — read-only ChatGPT skill plugin documentation; public candidate, directory review and live acceptance testing pending.
- [Technical feedback on AI-assisted engineering](https://github.com/openai/codex/issues/65088) — Codex Is Good at Coding, but Struggles with Engineering.

## Technical Exchange

I welcome discussions and opportunities in AI engineering infrastructure, AI governance, engineering automation, systems architecture, EDA and development process improvement.

Contact: [baze1982.tech@gmail.com](mailto:baze1982.tech@gmail.com)

---

All AI research and development presented here consists of independent personal projects. I define objectives, requirements, governance and acceptance criteria; AI assists with design, implementation, testing, analysis and documentation, with the respective roles and scope identified in the reports. The work does not disclose former employers' proprietary information or imply their endorsement.
