# Domain 2 — AI Governance, Ethics, Risk, and Compliance (17%)

[← Domain 1](domain-1-ai-concepts-and-security-fundamentals.md) · [README](../README.md) · [Domain 3 →](domain-3-data-privacy-model-security.md)

This is the "manager" domain. Expect questions on **which framework or law applies, who is accountable, what happens first, and how much human oversight a use case needs.** Dates and details for each framework are in [Appendix A](appendix-a-framework-quick-reference.md).

---

## 2.1 AI Governance, Frameworks and Policies

### Core AI regulations and standards
| Instrument | Nature | One-line summary |
|---|---|---|
| **EU AI Act** (Reg. (EU) 2024/1689) | **Binding law**, risk-based, applies outside the EU (to AI placed on the EU market or whose output is used in the EU) | Four risk tiers. Obligations on providers, deployers, importers, distributors. Separate rules for general-purpose AI (GPAI) models |
| **NIST AI RMF 1.0** (NIST AI 100-1) | **Voluntary** US framework | **Govern, Map, Measure, Manage**. Seven trustworthiness characteristics |
| **ISO/IEC 42001:2023** | **Certifiable management-system standard** (AIMS) | Structured like ISO 27001 (clauses 4–10, Plan-Do-Check-Act), with **38 Annex A controls** under 9 control-objective areas (A.2–A.10) |
| **GDPR** (Reg. (EU) 2016/679) | **Binding law** on personal data | Lawful basis, data minimisation, purpose limitation, DPIA, rights including erasure and safeguards on **automated decision-making (Art. 22)** |

**EU AI Act risk tiers:**
1. **Unacceptable risk: prohibited** (Art. 5). E.g. social scoring, manipulative techniques that cause harm, exploiting vulnerabilities, emotion recognition at work or school, untargeted scraping of facial images, most real-time remote biometric identification in public spaces for law enforcement. The 2026 Digital Omnibus **added** prohibitions on non-consensual intimate imagery ("nudifier" apps) and CSAM generation, applying from 2 December 2026.
2. **High-risk.** *Annex I*: AI that is a safety component of a regulated product (medical devices, machinery, toys…). *Annex III*: listed areas — biometrics, critical infrastructure, education, employment, access to essential services (e.g. credit scoring, life and health insurance pricing), law enforcement, migration and border control, administration of justice and democratic processes. Obligations: risk-management system, data governance, technical documentation, logging, transparency to deployers, **human oversight**, accuracy, robustness and **cybersecurity**, quality-management system, conformity assessment, CE marking, EU database registration, post-market monitoring, serious-incident reporting.
3. **Limited / transparency risk** (Art. 50). People must be told they are talking to AI. AI-generated content must be marked in machine-readable form. Deepfakes must be disclosed.
4. **Minimal risk:** no extra obligations (voluntary codes).

Plus **GPAI models**: technical documentation, a copyright policy, a public summary of training data. Models with **systemic risk** (presumed above 10²⁵ FLOPs of training compute) must also do model evaluations, adversarial testing, incident reporting and cybersecurity.

**AI literacy (Art. 4):** applies since 2 Feb 2025. After the Omnibus, providers and deployers must take measures to support AI literacy among the people who operate AI on their behalf. It is an obligation of means, not a guaranteed level for each person. It links directly to 2.7.

**Penalties (maximum):** €35M or 7% of global turnover for prohibited practices. €15M or 3% for most other breaches. €7.5M or 1% for supplying incorrect information.

### AI governance vs traditional IT governance
| Traditional IT governance | AI governance adds |
|---|---|
| Deterministic systems: code defines behaviour | **Probabilistic** behaviour that depends on **data** and can **drift** |
| Change = code change | Change = new data, retraining, vendor model update, prompt change, memory build-up |
| Security, availability, cost | Also **fairness, explainability, safety, societal impact**, IP and copyright |
| IT and security own it | **Multi-disciplinary**: legal, privacy, ethics, data science, business, HR |
| Point-in-time approval | **Continuous** monitoring and reassessment |
| Asset inventory | **AI use-case and model inventory**, including third-party and embedded AI |

### AI policies, standards and procedures
- **Policy** (high-level, mandatory intent): e.g. an *AI Acceptable Use Policy*, *AI Development and Procurement Policy*.
- **Standards** (specific mandatory requirements): e.g. "All production models must have a model card and be signed".
- **Procedures** (step-by-step): e.g. AI use-case intake and approval workflow.
- **Guidelines** (recommended, not mandatory).
- A typical AI policy covers: approved tools, prohibited uses, data that must not go into AI, the human oversight needed, disclosure, the intake and registration process, incident reporting, and consequences for breaches.

### Centralised AI use-case inventories
A single register of **every AI system and use case**: built in-house, bought, embedded in SaaS, and *shadow AI*. Typical fields: owner, purpose, model and version, provider, data categories, risk tier, legal basis, human-oversight mode, approval status, review date. It is the starting point for governance. **You can't govern what you haven't inventoried.**

### Organisational roles
| Role | Responsibility |
|---|---|
| **Board / executive leadership** | Sets risk appetite. Ultimately accountable |
| **Chief AI Officer (CAIO)** | Owns AI strategy and the governance programme across the enterprise |
| **AI governance committee / council** | Cross-functional body that approves high-risk use cases and policy |
| **AI Ethics Officer** | Ethics review, fairness, societal-impact oversight |
| **AI Champions** | Embedded advocates in business units who spread good practice and act as the first point of contact |
| **Model owner** | Accountable for a specific model's performance, risk and lifecycle |
| **Data owner / steward** | Accountable for and maintains the data (3.1) |
| **CISO / AI security lead** | Security requirements, threat assessment, controls testing |
| **DPO** | Privacy compliance, DPIAs (GDPR) |

---

## 2.2 Responsible AI Principles and Ethics

### Core principles (the outline's list matches Microsoft's Responsible AI Standard, minus accountability)
- **Fairness:** treat people equitably. Avoid discriminatory outcomes.
- **Reliability and safety:** perform as intended, including in unexpected conditions. Fail safely.
- **Privacy and security:** protect data and resist attack.
- **Inclusiveness:** design for everyone, including people with disabilities.
- **Transparency:** people understand when and how AI is used, and its limitations.
- **Accountability:** people remain answerable for AI systems.

NIST AI RMF's **trustworthy AI characteristics**: valid and reliable · safe · secure and resilient · accountable and transparent · explainable and interpretable · privacy-enhanced · fair, with harmful bias managed.

### Algorithmic bias mitigation and fairness across protected groups
**Sources of bias:** historical (the data reflects past discrimination), representation or sampling (groups underrepresented), measurement (proxies such as postcode standing in for race), label bias (subjective annotators), aggregation, evaluation (test set not representative), deployment and **automation bias** (people over-trusting AI output).

**Fairness metrics** (they can't all be met at once):
- **Demographic (statistical) parity:** equal positive-outcome rates across groups.
- **Equal opportunity:** equal true-positive rates.
- **Equalised odds:** equal true-positive *and* false-positive rates.
- **Predictive parity:** equal precision.
- The **four-fifths (80%) rule** is a common US screening test for disparate impact.

**Mitigation by stage:**
- *Pre-processing:* better sampling, reweighting, removing proxies, synthetic balancing.
- *In-processing:* fairness constraints, adversarial debiasing.
- *Post-processing:* group-aware thresholds, output calibration.
- *Organisational:* diverse teams, bias audits, impact assessments, HITL for consequential decisions.

### AI transparency and explainability
- **Transparency** = openness *about* the system (that AI is used, its purpose, data, limits). **Explainability** = being able to explain *why* it produced a particular output. **Interpretability** = how far a human can understand the model's mechanics.
- **Global** explanations (overall model behaviour) vs **local** explanations (one decision).
- Techniques: inherently interpretable models (decision trees, linear models), **SHAP**, **LIME**, counterfactual explanations ("you would have been approved if…"), feature importance, model cards.
- **Trade-off:** more complex models are often more accurate but less explainable. Regulated decisions (e.g. credit denial) may *require* an explanation, which can push the choice towards simpler models.

### Systemic impacts, sustainability and societal trade-offs
- Energy and water use of training and inference. Carbon reporting.
- Job displacement. Concentration of power. Misinformation at scale. Homogenisation of output. Environmental justice.
- Trade-offs: accuracy vs fairness, utility vs privacy (ε), capability vs safety, cost vs explainability. Governance should record **who decided which trade-off, and why**.

---

## 2.3 AI Risk Management and Assessments

### AI-specific risk quantification and mapping
- Risk = **likelihood × impact**. Usual approaches still apply: qualitative heat maps, quantitative (**ALE = SLE × ARO**), FAIR.
- AI-specific factors: **autonomy level**, **scale** (one flaw repeated millions of times), opacity, data sensitivity, how reversible decisions are, who is affected (vulnerable groups), regulatory exposure, and dependency on third-party models.
- **NIST AI RMF MAP** sets the context (purpose, stakeholders, impacts). **MEASURE** analyses, assesses and tracks risks. **MANAGE** prioritises and treats them. **GOVERN** runs across all three.

### Impact assessments
- **Algorithmic impact assessment / AI impact assessment** (ISO/IEC 42005 gives guidance; ISO/IEC 42001 Annex A.5 requires the process).
- **DPIA** under GDPR Art. 35 for high-risk processing of personal data.
- **Fundamental Rights Impact Assessment (FRIA)** under EU AI Act Art. 27 for certain deployers of high-risk AI (e.g. public bodies, credit and insurance).
- **Blast radius:** how far damage spreads if the AI fails or is compromised (data reachable, systems connected, number of users, downstream agents).
- **Autonomous actions:** what the system can *do* without a human (send email, move money, change config). More autonomy → bigger blast radius → stronger controls.

### Use-case risk tiers
Tier by **human impact** × **technical complexity/autonomy**. Example:

| Tier | Example | Controls |
|---|---|---|
| Low | Internal text summarisation of public data | Standard AUP, logging |
| Medium | Customer-facing chatbot with RAG on internal knowledge | Guardrails, red-team test, HOTL monitoring |
| High | Credit decisions, HR screening, agents with write access to production systems | Full impact assessment, governance approval, HITL, bias audit, continuous monitoring |
| Prohibited | Social scoring, manipulative uses | Not approved |

### Risk treatments for AI components
- **Mitigate/reduce:** guardrails, least privilege, HITL, retraining, data controls.
- **Avoid:** don't deploy, or narrow the use case (e.g. remove a tool).
- **Transfer:** contracts, indemnities, cyber/AI insurance. *Accountability can't be transferred.*
- **Accept:** documented, by the right risk owner, within the risk appetite, time-limited, with an **exception record**.

### Reassessment triggers
Model update or retrain · vendor model version change · new data source · **behavioural or performance drift** · **vulnerability disclosure** (new jailbreak class, CVE in a framework) · new tool or permission granted to an agent · change in use case or user population · regulatory change · incident or near-miss · scheduled periodic review.

---

## 2.4 Data Privacy, Protection and IP Rights

### Regulated and sensitive data types
| Type | Examples | Typical regime |
|---|---|---|
| **PII** | Name, email, ID numbers, location, online identifiers | GDPR, India DPDP Act 2023, CCPA/CPRA |
| **Special category / sensitive** | Health, biometrics, race, religion, sexual orientation, political views | GDPR Art. 9 |
| **PHI** | Health information held by covered entities | HIPAA (US) |
| **Financial** | Cardholder data (PAN), account data | PCI DSS, GLBA |
| **Export-controlled** | Controlled technical data, some cryptography and AI model weights | ITAR, EAR (US), EU dual-use regulation |

### IP, copyright and fair use of training data
- Training on copyrighted material is **legally contested**, and the law differs by country. Courts are still deciding.
- **US:** "fair use" uses a four-factor test (purpose and character of use, nature of the work, amount used, effect on the market).
- **EU:** text-and-data-mining exceptions (DSM Directive, Art. 3 for research, Art. 4 general, which lets rights holders **opt out**). The EU AI Act requires GPAI providers to have a **copyright policy** that respects opt-outs, and to publish a **training-content summary**.
- Also: licence terms of datasets and models (e.g. non-commercial licences), whether outputs can be copyrighted, outputs that reproduce training data, trade secrets in prompts.
- Controls: dataset licence review, provenance records, output filters for regurgitated text, indemnity clauses with vendors.

### Data derivation and regulatory contamination
- **Derivation:** AI can **infer** sensitive attributes (health, orientation) from harmless-looking data. The inference is itself personal or sensitive data.
- **Regulatory contamination:** when regulated data (PHI, PAN, EU personal data, export-controlled data) gets into a training set, fine-tune, embedding store or logs, **the model and its derived artefacts can inherit those obligations**. Example: fine-tuning on PHI brings the model weights and logs into HIPAA scope. Prevent it with classification, DLP at ingestion, and separate pipelines per regulatory boundary.

### Data retention and deletion
- Retention schedules for training data, prompts and completions, logs, embeddings, model versions.
- **Deletion is hard once data is in the weights.** Options: retrain without the data, **machine unlearning** (approximate, SISA-style sharded training), filters that suppress output, or retiring the model (3.2, 4.3, 5.7).
- Don't forget copies in vector stores, caches, fine-tuning datasets, backups and vendor logs.

### Consent and use of public data
- A lawful basis is needed (GDPR Art. 6: consent, contract, legal obligation, vital interests, public task, legitimate interests). Consent must be freely given, specific, informed, unambiguous, and **withdrawable**.
- **Publicly available ≠ free to use.** Scraped personal data is still personal data. Website terms and robots.txt may forbid scraping. Purpose limitation still applies.
- Reusing customer data to train models needs a compatible purpose or a new basis, plus transparency.

---

## 2.5 Third-Party and AI Supply Chain Risks

### Third-party AI due diligence
Ask vendors about: training-data sources and rights · whether **customer data is used for training** (and opt-out) · data residency · retention of prompts and outputs · model cards and evaluation results · red-team results · certifications (**ISO/IEC 42001**, ISO 27001, SOC 2 Type II) · sub-processors · incident history · how model updates are communicated.

### Procurement controls, security SLAs, incident notification
- Contract clauses: data-use limits, deletion on exit, audit rights, **security SLAs** (availability, response times), **incident-notification deadlines** (often 24–72h, matching GDPR's 72-hour regulator notification), notice of model changes, liability and IP indemnity, exit and portability.
- Procurement gates: security and privacy review before purchase, risk tiering, approval by the AI governance committee for high-risk use.

### AI component dependency tracking (SBOM, AIBOM)
- **SBOM:** inventory of software components and versions (SPDX, CycloneDX).
- **AIBOM (AI Bill of Materials):** extends the SBOM to **models (base model, version, hash), datasets, training provenance, fine-tunes and adapters, frameworks, hardware dependencies, licences**. CycloneDX supports ML-BOMs. OWASP runs an AIBOM initiative.
- Purpose: answer "are we affected?" fast when a model, dataset or library is found to be compromised.

### Shared responsibility models
Responsibility moves with how much of the stack you control. The **AWS Generative AI Security Scoping Matrix** is a useful framing:

| Scope | You use… | You own most of… |
|---|---|---|
| 1 Consumer app | Public GenAI app (e.g. a public chatbot) | Usage policy, what data users enter |
| 2 Enterprise app | SaaS with embedded GenAI | Configuration, data governance, contracts |
| 3 Pre-trained model | A model via API, building your own app | App security, prompts, RAG, output handling |
| 4 Fine-tuned model | A base model fine-tuned on your data | Plus fine-tuning data, model artefact |
| 5 Self-trained model | A model you train from scratch | Everything, including training data and the training pipeline |

### Data centre security (TEEs, confidential computing)
- **Confidential computing** protects **data in use** by processing it inside a hardware-based **Trusted Execution Environment (TEE)**: memory is encrypted and isolated from the host OS, the hypervisor and the cloud operator. **Remote attestation** proves what code is running.
- Examples: Intel SGX/TDX, AMD SEV-SNP, Arm CCA, NVIDIA confidential computing on H100-class GPUs.
- Use cases: protecting model weights from the hosting provider, processing sensitive prompts, multi-party training.

---

## 2.6 Accountability, Human Oversight and Auditing

### HITL and HOTL oversight
See 1.3. The question to ask is how severe and how reversible the action is. The EU AI Act (Art. 14) requires high-risk AI to be **designed so humans can effectively oversee it**: understand its limits, avoid **automation bias**, interpret outputs, decide not to use or to override it, and **stop it** ("stop button").

### Intervention, override and sign-off authorities
- Define **who** can pause, override, roll back or retire a model, and who signs off deployment (model owner plus risk or governance approver). Segregate the builder from the approver (**separation of duties**).
- Record decisions in **decision logs**.

### Shadow AI detection and management
- **Shadow AI** = AI tools or features used without approval (public chatbots, browser extensions, AI features switched on in SaaS, personal API keys).
- **Detect:** CASB/SSE and proxy/DNS logs, endpoint and browser-extension inventory, SaaS discovery, expense and procurement review, DLP alerts on uploads to AI domains, surveys.
- **Manage:** don't just block. Offer **approved alternatives**, update the AUP, train people, offer amnesty or registration, bring the tool into the inventory, and block high-risk destinations.

### Governance artefacts
Model cards · datasheets for datasets · AI impact assessments · **decision logs** (who approved what, when, on what evidence) · **exception records** (accepted risks, with expiry) · the use-case inventory · evaluation and red-team reports · audit trails · the AIBOM.

### AI interaction labelling
- Tell people when they're **talking to an AI** (EU AI Act Art. 50).
- **Synthetic content marking:** machine-readable watermarks or metadata (e.g. **C2PA** Content Credentials). Visible labels for **deepfakes**.
- Labelling supports trust and lets downstream systems detect AI-generated content.

### Internal and external audits
- What to audit: **compliance** (law, policy, ISO 42001), **bias** (fairness metrics across groups), **drift** (performance against the baseline), **business outcomes** (is the AI delivering the intended value without harm?), plus security controls.
- Internal audit gives assurance to management. External audit or certification (e.g. ISO/IEC 42001 certification, or EU AI Act conformity assessment by a notified body where required) gives assurance to third parties.
- Auditors need **independence** and access to logs, documentation and test environments.

---

## 2.7 AI Security Education and Awareness

- **Skills assessments and gap analyses:** compare current competencies (prompt-injection awareness, secure ML engineering, AI risk assessment) against the competencies each role needs. Use the results to target training and hiring.
- **Role-based training:**

| Audience | Focus |
|---|---|
| All staff | AUP, which data must never go into AI, spotting AI-enabled phishing and deepfakes, shadow AI, how to report |
| Developers / ML engineers | Secure AI development, prompt injection, output handling, supply chain (pickle, model hubs), secrets |
| Data scientists | Data provenance, poisoning, privacy techniques, bias |
| AI operators / SOC | AI telemetry, AI incident playbooks, kill switches |
| Executives / board | Risk appetite, regulatory exposure, accountability |
| Procurement / legal | Vendor due diligence, contract clauses, IP |

- **Effectiveness metrics:** completion rates (a leading indicator only), assessment scores, phishing and deepfake simulation results, **reduction in shadow-AI usage** and DLP incidents involving AI, time to report AI incidents, policy exceptions, audit findings. A **risk-aware culture** shows up as more voluntary reporting and registered use cases, not just completion figures.

---

## Exam traps — Domain 2

- **EU AI Act = law. NIST AI RMF = voluntary. ISO/IEC 42001 = certifiable management system.**
- **GOVERN** is cross-cutting in NIST AI RMF. MAP sets context, MEASURE assesses, MANAGE treats.
- EU AI Act high-risk dates moved under the **Digital Omnibus**: Annex III → **2 Dec 2027**, Annex I → **2 Aug 2028**. Older sources say 2 Aug 2026 and 2027.
- **Accountability can't be transferred.** Risk can be shared by contract.
- **First step** for governance is usually **inventory + classification**, not a tool.
- Shadow AI: **enable safely** with approved tools, rather than blocking everything.
- **Publicly available data is still personal data.**
- Fairness metrics conflict. You **choose and document** a fairness definition that fits the context.
- Regulated data inside training data can bring the **model itself** into regulatory scope (contamination).

## Recall checklist
- [ ] Name the EU AI Act's four risk tiers with two examples each, plus the GPAI obligations
- [ ] Recite NIST AI RMF's four functions and seven trustworthiness characteristics
- [ ] Explain how ISO/IEC 42001 differs from ISO 27001, and what Annex A contains
- [ ] Tell apart HITL, HOTL and fully automated, with a use case for each
- [ ] List eight reassessment triggers
- [ ] Explain the five AWS scoping-matrix scopes and what shifts in shared responsibility
- [ ] Define confidential computing and remote attestation
- [ ] List what an AIBOM adds to an SBOM
