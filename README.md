# ISC2 AI Security Certification — Pilot Exam Study Handbook

An unofficial study handbook for the **ISC2 Artificial Intelligence Security Pilot Exam**, built section by section from the *AI Security Pilot Exam Outline* (effective 26 October 2026).

> **Unofficial.** This is not ISC2 material and is not endorsed by ISC2. It follows the public exam outline. For anything official, go to the outline itself and [isc2.org/new-ai-certification](https://www.isc2.org/new-ai-certification).
>
> **Facts checked on 12 December 2026.** Frameworks in this field change often. The [framework quick reference](docs/appendix-a-framework-quick-reference.md) records the edition and date of each one.

## About this handbook

- **Prepared with Claude.** This handbook was written with the help of [Claude](https://www.anthropic.com/claude), Anthropic's AI assistant, working from the ISC2 pilot exam outline. Facts were checked against the primary sources linked throughout. AI-assisted material can still contain mistakes, so check anything you rely on against the source, and please [open an issue](https://github.com/shady-S/ISC2-AI-Security-Certification-Handbook/issues) if you find an error.
- **Regularly updated.** The author is preparing for the pilot exam and will keep updating the handbook while he studies: corrections, clearer explanations, and new editions of the frameworks it covers. Changes are listed in [CHANGELOG.md](CHANGELOG.md).
- **Public sources only.** Updates come from the published outline and public frameworks. Nothing from the exam itself will be added, before or after the author sits it (see [Exam integrity](#exam-integrity)).

---

## The exam at a glance

| Item | Detail |
|---|---|
| Items | 160 multiple-choice |
| Time | 3 hours maximum, including optional breaks and information screens |
| Format | **Linear**: you cannot skip an item and come back to it |
| Delivery | In person only, at ISC2-authorised Pearson Professional Centers (English) |
| Pilot window | Mid-December 2026 to 24 January 2027 (ISC2 may shorten or extend it) |
| Cost | Free for selected pilot volunteers |
| Results | Pass/fail only, on your ISC2 dashboard, 8–12 weeks after the pilot window closes. No score, no domain feedback |
| Accommodations | Not offered for the pilot |
| Experience | 4 years cumulative paid full-time work in cybersecurity or AI fields: 2 in cybersecurity, and 1 in two or more outline domains. An active **CISSP**, ISSAP, ISSEP, ISSMP, CCSP or CSSLP covers the whole requirement. A relevant degree can waive one year |

If the pilot succeeds and becomes the operational exam, candidates who pass and meet the experience requirement will be among the first to earn the certification. ISC2 has said the name, pricing and availability will be announced after the pilot.

## Domains and weights

| # | Domain | Weight | ≈ Items (of 160) | Chapter |
|---|---|---|---|---|
| 1 | AI Concepts and Security Fundamentals | 10% | ~16 | [Domain 1](docs/domain-1-ai-concepts-and-security-fundamentals.md) |
| 2 | AI Governance, Ethics, Risk, and Compliance | 17% | ~27 | [Domain 2](docs/domain-2-governance-ethics-risk-compliance.md) |
| 3 | AI Data Management, Privacy, and Model Security | 19% | ~30 | [Domain 3](docs/domain-3-data-privacy-model-security.md) |
| 4 | Secure AI Architecture, Engineering, and IAM | 18% | ~29 | [Domain 4](docs/domain-4-architecture-engineering-iam.md) |
| 5 | Secure AI Operations and Incident Response | 19% | ~30 | [Domain 5](docs/domain-5-operations-incident-response.md) |
| 6 | AI Threats, Testing, and Lifecycle Management | 17% | ~27 | [Domain 6](docs/domain-6-threats-testing-lifecycle.md) |

Item counts are estimates from the weights. ISC2 does not publish per-domain counts.

## What's in this handbook

| File | What it gives you |
|---|---|
| [00 — Exam strategy](docs/00-exam-strategy.md) | How ISC2 questions are built, the "manager mindset", pacing for a linear exam |
| [Domain 1](docs/domain-1-ai-concepts-and-security-fundamentals.md) – [Domain 6](docs/domain-6-threats-testing-lifecycle.md) | One chapter per domain. Headings follow the outline's numbering (1.1, 1.2 …), and every outline bullet is covered. Each chapter ends with exam traps and a recall checklist |
| [Appendix A — Framework quick reference](docs/appendix-a-framework-quick-reference.md) | OWASP LLM Top 10 (2026), OWASP Agentic Top 10, MITRE ATLAS tactics, NIST AI RMF, NIST AI 100-2, NIST AI 600-1, EU AI Act (with Digital Omnibus dates), ISO/IEC 42001 family, GDPR articles, MAESTRO, STRIDE, PASTA, Google SAIF, UK NCSC/CISA guidelines |
| [Appendix B — Attack ↔ control matrix](docs/appendix-b-attack-control-matrix.md) | Every major AI attack mapped to how it's detected, prevented and responded to |
| [Appendix C — Glossary and acronyms](docs/appendix-c-glossary.md) | Every acronym in the outline, plus the terms you need to tell apart |
| [Appendix D — Practice questions](docs/appendix-d-practice-questions.md) | 60 scenario questions in ISC2 style (10 per domain), with answers and the reasoning |
| [Appendix E — Free resources](docs/appendix-e-free-resources.md) | Free primary sources, mapped to outline sections |
| [Appendix F — Outline coverage map](docs/appendix-f-outline-coverage.md) | Every outline section, where this handbook covers it, and the main source to read |

## How to use it

1. **Read [00 — Exam strategy](docs/00-exam-strategy.md) first.** Fifteen minutes.
2. **Work through the domains by weight and by gap.** Domains 3 and 5 carry the most weight (19% each). If you already hold a CISSP, the IAM, crypto, BC/DR and IR parts of Domains 3–5 will feel familiar. Your time goes further on the AI-specific layer: agents, RAG, adversarial ML, the EU AI Act and ISO/IEC 42001.
3. **Keep [Appendix A](docs/appendix-a-framework-quick-reference.md) and [Appendix B](docs/appendix-b-attack-control-matrix.md) open** while you study. Many questions come down to "which framework is this" or "which control fits this attack".
4. **At the end of each domain**, go through its recall checklist and its 10 questions in [Appendix D](docs/appendix-d-practice-questions.md). If you get one wrong, go back to the outline section it's tagged with.
5. **In the final week**, re-read the "Exam traps" box in each chapter and Appendix A.

## Accuracy notes

- **OWASP Top 10 for LLM Applications**: the **2026 edition** (published 4 August 2026) reordered the list and renamed *System Prompt Leakage* to *Hidden Context Exposure*. Many study materials still use the 2025 numbering. This handbook gives both.
- **NIST AI RMF**: version 1.0 (January 2023) is still the final version. On 9 December 2026 NIST published a draft **2.0**, under the new title *Super Intelligence Risk Management Framework (SI RMF)*, and is taking comments until 8 February 2027. NIST says the draft keeps the Govern/Map/Measure/Manage structure. The outline was written against AI RMF 1.0, so study 1.0.
- **EU AI Act**: the Digital Omnibus on AI (adopted 2026) moved the high-risk dates to **2 December 2027** (Annex III) and **2 August 2028** (Annex I products), and added new prohibitions that apply from 2 December 2026. Older material will show 2 August 2026 and 2027.
- **MITRE ATLAS** now has **16 tactics**, including *Lateral Movement*. The technique count changes with each release.

Corrections are welcome: [open an issue](https://github.com/shady-S/ISC2-AI-Security-Certification-Handbook/issues). Pull requests are limited to collaborators. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Exam integrity

This handbook is written **only from public sources**: the published exam outline, and the frameworks and laws it names. It contains **no actual or recalled exam questions**. The practice questions are original.

ISC2 candidates agree to a non-disclosure agreement, and sharing exam content breaches the ISC2 Code of Ethics. **Contributions that include real or remembered exam items will be rejected.** See [CONTRIBUTING.md](CONTRIBUTING.md).

## Licence

[![CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

© 2026 shady-S. This handbook is licensed under the [Creative Commons Attribution 4.0 International licence (CC BY 4.0)](LICENSE). You may share and adapt it for any purpose, including commercially, as long as you give appropriate credit, link to the licence, and say whether you made changes.

Suggested attribution:
> *ISC2 AI Security Certification — Pilot Exam Study Handbook* by shady-S, https://github.com/shady-S/ISC2-AI-Security-Certification-Handbook, licensed under CC BY 4.0.

The licence covers this handbook's own text only. It does **not** cover the third-party material it refers to: framework names, risk IDs and short quoted items belong to their owners (ISC2, OWASP, MITRE, NIST, ISO/IEC, CSA, the EU), and their own terms apply. The ISC2 outline PDF is not included. Download it from ISC2.

## Trademarks and affiliation

ISC2 and CISSP are registered trademarks of ISC2, Inc. MITRE ATLAS is a trademark of The MITRE Corporation. OWASP is a registered trademark of the OWASP Foundation. All other trademarks belong to their owners. This project is **not affiliated with, sponsored by or endorsed by** ISC2 or any of these organisations.

## Disclaimer

Provided "as is", for study purposes. It is not legal advice. Passing the exam is not guaranteed. Check time-sensitive facts against the primary sources linked throughout.
