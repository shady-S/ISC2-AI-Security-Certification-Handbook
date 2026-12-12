# Appendix A — Framework Quick Reference

[← README](../README.md)

Editions and dates checked on **12 December 2026**. If a question's wording doesn't match a list here, think about whether it's using an older edition. The 2025 OWASP numbering is the most common mismatch.

---

## A.1 OWASP Top 10 for LLM Applications — 2026 edition

Published **4 August 2026** by the OWASP GenAI Security Project. It is the first edition to use **real incident data**: about 75% of the weighting came from practitioner consensus and 25% from data on real-world incidents. Scope: risks where **the model is a component inside an application**. Agent-specific risks go to the Agentic Top 10 (A.2).

| 2026 ID | Risk | 2025 position | Notes |
|---|---|---|---|
| **LLM01** | Prompt Injection | #1 | Now explicitly covers cross-modal injection (images, audio) |
| **LLM02** | Sensitive Information Disclosure | #2 | |
| **LLM03** | Excessive Agency | #6 | Biggest riser. Too much functionality, permission or autonomy |
| **LLM04** | Supply Chain | #3 | Models, datasets, libraries, adapters |
| **LLM05** | Data and Model Poisoning | #4 | Now includes fine-tuning subversion |
| **LLM06** | Unbounded Consumption | #10 | Resource and cost exhaustion, denial of wallet, extraction through volume |
| **LLM07** | Misinformation | #9 | Rose on incident evidence: confident wrong output that drives decisions or tool calls |
| **LLM08** | Hidden Context Exposure | #7 *(as "System Prompt Leakage")* | Renamed and broadened: exposure of system prompts and other hidden context |
| **LLM09** | Vector and Embedding Weaknesses | #8 | RAG and vector-store risks |
| **LLM10** | Improper Output Handling | #5 | Fell furthest. Now explicitly covers terminal/ANSI sinks and renderers that fetch automatically |

**2025 list, for comparison** (still in many courses): LLM01 Prompt Injection · LLM02 Sensitive Information Disclosure · LLM03 Supply Chain · LLM04 Data and Model Poisoning · LLM05 Improper Output Handling · LLM06 Excessive Agency · LLM07 System Prompt Leakage · LLM08 Vector and Embedding Weaknesses · LLM09 Misinformation · LLM10 Unbounded Consumption.

> **Exam tip:** if an answer option says "LLM06 Excessive Agency", it's using 2025 numbering. Go by the **risk name**, not the number.

Source: [genai.owasp.org — LLM Top 10 2026](https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/)

---

## A.2 OWASP Top 10 for Agentic Applications (2026)

Published **9 December 2025** by OWASP's Agentic Security Initiative (ASI).

| ID | Risk | One-liner | Key controls |
|---|---|---|---|
| **ASI01** | Agent Goal Hijack | Malicious content changes the agent's objectives or decision path | Treat all inputs as untrusted, separate goals from data, human approval for goal changes |
| **ASI02** | Tool Misuse & Exploitation | Legitimate tools used in unsafe or unintended ways | Tool allow-lists, parameter validation, least privilege, sandboxing |
| **ASI03** | Identity & Privilege Abuse | Agents inherit, escalate or misuse credentials and delegated authority | Distinct agent identities, short-lived scoped tokens, no credential pass-through |
| **ASI04** | Agentic Supply Chain Vulnerabilities | Compromised tools, plugins, MCP servers, registries, other agents | Signed and verified components, AIBOM, vetting, pinning |
| **ASI05** | Unexpected Code Execution (RCE) | Agents generate or run unsafe code or commands | Sandboxes, no egress, code review or approval, restricted interpreters |
| **ASI06** | Memory & Context Poisoning | Poisoned memory, RAG or embeddings change future behaviour | Memory provenance, validation, segmentation, expiry, integrity checks |
| **ASI07** | Insecure Inter-Agent Communication | Spoofed, intercepted or tampered agent messages | Mutual authentication, message signing and encryption, schema validation |
| **ASI08** | Cascading Failures | One agent's fault spreads across connected workflows | Circuit breakers, isolation, rate and depth limits, validation between agents |
| **ASI09** | Human-Agent Trust Exploitation | Over-trust in agents is used to manipulate users or approvers | Clear provenance and uncertainty cues, independent verification, approver training |
| **ASI10** | Rogue Agents | Compromised or misaligned agents act harmfully while looking legitimate | Behavioural monitoring, kill switches, attestation, least agency |

Guiding principle in the document: **least agency** (give agents the minimum autonomy, tools and authority they need), plus strong observability.

Source: [genai.owasp.org — Agentic Top 10](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/)

---

## A.3 MITRE ATLAS — tactics

*Adversarial Threat Landscape for Artificial-Intelligence Systems*: an ATT&CK-style knowledge base of **tactics, techniques, mitigations and real-world case studies** against AI. Recent releases have **16 tactics**. Technique counts grow with each release (2026 releases have more than 100 techniques).

| # | Tactic | ID |
|---|---|---|
| 1 | Reconnaissance | AML.TA0002 |
| 2 | Resource Development | AML.TA0003 |
| 3 | Initial Access | AML.TA0004 |
| 4 | **AI Model Access** *(ATLAS-specific)* | AML.TA0000 |
| 5 | Execution | AML.TA0005 |
| 6 | Persistence | AML.TA0006 |
| 7 | Privilege Escalation | AML.TA0012 |
| 8 | Defense Evasion | AML.TA0007 |
| 9 | Credential Access | AML.TA0013 |
| 10 | Discovery | AML.TA0008 |
| 11 | Lateral Movement | AML.TA0015 |
| 12 | Collection | AML.TA0009 |
| 13 | **AI Attack Staging** *(ATLAS-specific)* | AML.TA0001 |
| 14 | Command and Control | AML.TA0014 |
| 15 | Exfiltration | AML.TA0010 |
| 16 | Impact | AML.TA0011 |

Technique IDs look like `AML.T0051` (LLM Prompt Injection). Uses: threat modelling, red-team planning, mapping detections, tagging findings (6.5), building the TTP register (5.7).

Source: [atlas.mitre.org](https://atlas.mitre.org/matrices/ATLAS)

---

## A.4 NIST AI Risk Management Framework (AI RMF 1.0, NIST AI 100-1)

Released **26 January 2023**. Voluntary. Applies to any sector.

**Core functions** (19 categories, 72 subcategories):
| Function | Purpose |
|---|---|
| **GOVERN** | Culture, policies, accountability, roles, third-party risk. **Cross-cutting**: informs the other three |
| **MAP** | Establish context: purpose, users, impacts, risks, assumptions |
| **MEASURE** | Analyse, assess, benchmark and track risks (metrics, testing, TEVV) |
| **MANAGE** | Prioritise and act on risks. Response, recovery, communication, monitoring |

**Trustworthy AI characteristics:** valid and reliable (the base) · safe · secure and resilient · accountable and transparent (spans the others) · explainable and interpretable · privacy-enhanced · fair, with harmful bias managed.

Companions: **AI RMF Playbook** (suggested actions per subcategory), **profiles** (use-case or sector-specific applications of the RMF).

> **Status (Dec 2026):** on **9 December 2026** NIST released a **draft revision**, now titled the *Super Intelligence Risk Management Framework (SI RMF) 2.0*. Comments are open until **8 February 2027**. NIST says the draft keeps the existing structure. **AI RMF 1.0 is still the final version, and it is what the exam outline refers to.**

Source: [nist.gov/itl/ai-risk-management-framework](https://www.nist.gov/itl/ai-risk-management-framework)

### NIST AI 600-1 — Generative AI Profile (July 2024)
Applies the AI RMF to GenAI. **12 GenAI risks:** CBRN information or capabilities · confabulation · dangerous, violent or hateful content · data privacy · environmental impacts · harmful bias and homogenisation · human-AI configuration · information integrity · information security · intellectual property · obscene, degrading and/or abusive content · value chain and component integration.

### NIST AI 100-2 E2025 — Adversarial Machine Learning: Taxonomy and Terminology
- **Predictive AI:** evasion, poisoning (availability, targeted, backdoor, model poisoning), privacy attacks (data reconstruction, membership inference, property inference, model extraction).
- **Generative AI:** adds supply-chain attacks, **direct prompting** attacks (incl. jailbreaks), **indirect prompt injection**, and attacker objectives including **misuse enablement**.
- Classification axes: attacker **objective** (availability, integrity, privacy, misuse), lifecycle **stage**, attacker **capabilities and knowledge**.

Source: [csrc.nist.gov/pubs/ai/100/2/e2025/final](https://csrc.nist.gov/pubs/ai/100/2/e2025/final)

---

## A.5 EU AI Act (Regulation (EU) 2024/1689) — with Digital Omnibus changes

| Date | What applies |
|---|---|
| 1 Aug 2024 | Entry into force |
| 2 Feb 2025 | **Prohibited practices** (Art. 5) and **AI literacy** (Art. 4). The Omnibus kept the literacy duty but recast it: providers and deployers must take measures to *support* staff AI literacy, with no guaranteed level per person |
| 2 Aug 2025 | **GPAI model** obligations. Governance (AI Office). Penalties regime |
| 2 Aug 2026 | Most remaining provisions, including **Art. 50 transparency** obligations |
| 2 Dec 2026 | *(Omnibus)* **New prohibitions**: non-consensual intimate imagery ("nudifiers") and CSAM. Deadline for Art. 50(2) synthetic-content marking for systems already on the market before 2 Aug 2026 |
| **2 Dec 2027** | *(Omnibus, previously 2 Aug 2026)* **High-risk obligations for Annex III** (stand-alone) systems |
| **2 Aug 2028** | *(Omnibus, previously 2 Aug 2027)* **High-risk obligations for Annex I** (AI in regulated products) |
| 2 Aug 2030 | High-risk systems used by public authorities (already on the market) must comply |

**Digital Omnibus on AI:** proposed by the Commission 19 Nov 2025, provisional agreement 7 May 2026, Council final approval 29 June 2026, published in the Official Journal 24 July 2026, in force three days later. It also extends the GDPR legal basis for processing special-category data **for bias detection**, under strict necessity, and adds a simplified regime for SMEs and "small mid-caps".

**Roles:** *provider* (develops or places on the market) · *deployer* (uses under its own authority) · *importer* · *distributor* · *authorised representative*.

**Penalties (max):** €35M / 7% (prohibited practices) · €15M / 3% (most other obligations) · €7.5M / 1% (incorrect information).

Source: [artificialintelligenceact.eu](https://artificialintelligenceact.eu/), [European Parliament legislative train: Digital Omnibus on AI](https://www.europarl.europa.eu/legislative-train/package-digital-package/file-digital-omnibus-on-ai)

---

## A.6 ISO/IEC AI standards family

| Standard | What it is |
|---|---|
| **ISO/IEC 42001:2023** | **AI Management System (AIMS)**, certifiable. Clauses 4–10 (context, leadership, planning, support, operation, performance evaluation, improvement) in the harmonised management-system structure, like ISO 27001. Requires an **AI risk assessment, AI risk treatment, Statement of Applicability, and AI system impact assessment** |
| ↳ Annex A (normative) | **38 controls** under **9 areas, A.2–A.10**: A.2 Policies related to AI · A.3 Internal organisation · A.4 Resources for AI systems · A.5 Assessing impacts of AI systems · A.6 AI system life cycle · A.7 Data for AI systems · A.8 Information for interested parties · A.9 Use of AI systems · A.10 Third-party and customer relationships |
| ↳ Annexes B–D | B: implementation guidance for Annex A. C: possible AI objectives and risk sources. D: use across domains and sectors |
| ISO/IEC 23894:2023 | Guidance on **AI risk management** (builds on ISO 31000) |
| ISO/IEC 42005:2025 | Guidance on **AI system impact assessment** |
| ISO/IEC 42006:2025 | Requirements for bodies that **audit and certify** AIMS |
| ISO/IEC 22989:2022 | AI **concepts and terminology** |
| ISO/IEC 23053:2022 | Framework for AI systems using ML |
| ISO/IEC 27001 / 27701 | ISMS / privacy extension (often combined with 42001) |

---

## A.7 GDPR articles that come up in AI questions

| Article | Topic |
|---|---|
| Art. 4 | Definitions (personal data, pseudonymisation, controller, processor) |
| Art. 5 | Principles (lawfulness, fairness, transparency, purpose limitation, minimisation, accuracy, storage limitation, integrity and confidentiality, accountability) |
| Art. 6 | Lawful bases |
| Art. 9 | Special categories of data |
| Art. 13–15 | Information and access, including "meaningful information about the logic involved" in automated decisions |
| Art. 17 | Right to erasure |
| Art. 22 | Automated individual decision-making, including profiling |
| Art. 25 | Data protection by design and by default |
| Art. 28 | Processor contracts |
| Art. 32 | Security of processing |
| Art. 33–34 | Breach notification (regulator within **72h**; data subjects if high risk) |
| Art. 35 | DPIA |
| Art. 44–49 | International transfers |
| Art. 83 | Fines up to **€20M / 4%** |

---

## A.8 Threat-modelling methods

- **STRIDE:** Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege. See 6.1.
- **PASTA:** 7 stages: objectives → technical scope → decomposition → threat analysis → vulnerability analysis → attack modelling → risk and impact analysis.
- **MAESTRO** (CSA, Feb 2025): L1 Foundation Models · L2 Data Operations · L3 Agent Frameworks · L4 Deployment & Infrastructure · L5 Evaluation & Observability · L6 Security & Compliance (vertical) · L7 Agent Ecosystem. Source: [CSA MAESTRO](https://cloudsecurityalliance.org/blog/2025/02/06/agentic-ai-threat-modeling-framework-maestro)

---

## A.9 Other frameworks to recognise

| Framework | Key facts |
|---|---|
| **Google Secure AI Framework (SAIF)** | Six core elements: expand strong security foundations to the AI ecosystem · extend detection and response to AI · automate defences · harmonise platform-level controls · adapt controls and create faster feedback loops · contextualise AI risks in the surrounding business processes. [saif.google](https://saif.google/) |
| **UK NCSC / US CISA — Guidelines for Secure AI System Development** (Nov 2023) | Four lifecycle areas: **secure design, secure development, secure deployment, secure operation and maintenance**. [ncsc.gov.uk](https://www.ncsc.gov.uk/collection/guidelines-secure-ai-system-development) |
| **CISA/NSA/FBI — AI Data Security: Best Practices** (AA25-142A, May 2025) | Securing data across the AI lifecycle: data supply chain, maliciously modified (poisoned) data, data drift. [cisa.gov](https://www.cisa.gov/news-events/cybersecurity-advisories/aa25-142a) |
| **OWASP AI Exchange** | 300+ pages of threats and controls (general controls, input threats, development-time threats, runtime threats, testing, privacy). Feeds into ISO/IEC and EU standards work. [owaspai.org](https://owaspai.org/) |
| **OWASP Machine Learning Security Top 10** | Classic (non-LLM) ML risks, e.g. input manipulation, data poisoning, model inversion, membership inference, model theft |
| **AWS Generative AI Security Scoping Matrix** | Scopes 1–5, from consumer app to self-trained model. Shared responsibility shifts with scope (2.5) |
| **CycloneDX ML-BOM / SPDX 3.0 AI profile** | Formats for AIBOMs |
| **C2PA** | Content Credentials: provenance metadata for media, supports synthetic-content labelling |
| **NIST SP 800-61 Rev. 3** (Apr 2025) | Incident response, aligned to CSF 2.0 |
| **NIST SP 800-88** | Media sanitisation: Clear, Purge, Destroy |
| **NIST SP 800-226** | Evaluating differential-privacy guarantees |
