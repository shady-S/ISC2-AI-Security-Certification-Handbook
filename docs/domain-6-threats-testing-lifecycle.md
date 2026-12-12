# Domain 6 — AI Threats, Testing, and Lifecycle Management (17%)

[← Domain 5](domain-5-operations-incident-response.md) · [README](../README.md) · [Appendix A →](appendix-a-framework-quick-reference.md)

The offensive and assurance side: threat modelling, the secure AI development lifecycle, supply-chain assurance, red teaming, and turning findings into validated mitigations.

---

## 6.1 AI Threat Modelling and Intelligence

### Threat modelling methods
**STRIDE** (Microsoft): one threat per violated property.

| Threat | Property violated | AI example |
|---|---|---|
| **S**poofing | Authentication | Agent impersonation over A2A. Forged tool responses |
| **T**ampering | Integrity | Data poisoning. Model-weight tampering. Index manipulation |
| **R**epudiation | Non-repudiation | Agent actions with no attributable identity or logs |
| **I**nformation disclosure | Confidentiality | Training-data extraction. Hidden context exposure. RAG leakage |
| **D**enial of service | Availability | Token exhaustion. Sponge inputs. Agent loops |
| **E**levation of privilege | Authorisation | Prompt injection driving privileged tool calls. Confused deputy |

**PASTA** (Process for Attack Simulation and Threat Analysis): a **risk-centric, 7-stage** method:
1. Define business objectives
2. Define technical scope
3. Decompose the application
4. Threat analysis
5. Vulnerability and weakness analysis
6. Attack modelling (simulation)
7. Risk and impact analysis

**MAESTRO** (Cloud Security Alliance, 2025): *Multi-Agent Environment, Security, Threat, Risk, and Outcome*. Built for **agentic AI**. It extends STRIDE/PASTA-style thinking with a **seven-layer reference architecture** and threats at each layer plus **cross-layer** threats:

| Layer | Covers | Example threats |
|---|---|---|
| L1 Foundation Models | The core models | Adversarial examples, model stealing, backdoors |
| L2 Data Operations | Data, RAG, vector stores, memory | Data and memory poisoning, RAG injection, exfiltration |
| L3 Agent Frameworks | Orchestration, planners, tool bindings | Framework vulnerabilities, input-validation flaws, supply chain |
| L4 Deployment & Infrastructure | Compute, containers, networks, secrets | Compromised containers, resource hijacking, DoS |
| L5 Evaluation & Observability | Monitoring, evals, telemetry | Poisoned evaluations, evasion of detection, log tampering |
| L6 Security & Compliance | Identity, policy, audit (**vertical, cuts across all layers**) | Security-agent poisoning, non-compliance |
| L7 Agent Ecosystem | Peer agents, marketplaces, registries, A2A/MCP | Agent impersonation, malicious agents, goal manipulation |

Choose: **STRIDE** for quick component threat lists. **PASTA** when business risk drives the work. **MAESTRO** for multi-agent systems. Use **MITRE ATLAS** for adversary TTPs and case studies.

### AI threat actors, objectives and insider threats
- **Actors:** nation-states (espionage, IP theft of models), cybercriminals (fraud, ransomware, deepfake fraud, selling stolen access), hacktivists (reputational harm, misinformation), competitors (model extraction), researchers, **insiders** (data scientists with access to weights and data, labellers who can poison labels).
- **Non-human threat actors:** compromised or **rogue agents** (OWASP ASI10), malicious MCP servers or tools, or agents manipulated to act against their principal.
- **Objectives:** steal (data, weights), corrupt (integrity), disrupt (availability, cost), misuse (generate harmful content, automate attacks), deceive (manipulate decisions).

### Adversarial ML attacks
| Attack | Stage | Goal | Primary defences |
|---|---|---|---|
| **Evasion** | Inference | Misclassify crafted inputs | Adversarial training, input preprocessing, ensembles, certified robustness |
| **Poisoning** | Training | Degrade or steer the model | Provenance, validation, robust training |
| **Model extraction** | Inference | Copy functionality | Rate limits, query monitoring, output reduction, watermarking |
| **Model inversion** | Inference | Reconstruct training features | Output reduction (labels only), DP |
| **Membership inference** | Inference | Was record X in training? | DP training, regularisation, limit confidence output |
| **Backdoors** | Training / supply chain | Trigger-activated behaviour | Trusted sources, trigger scanning, fine-pruning |

NIST AI 100-2 E2025 groups attacks by **attacker objective**: *availability breakdown, integrity violation, privacy compromise*, plus *misuse enablement* for GenAI. It also groups them by **lifecycle stage** and **attacker knowledge** (white-box, grey-box, black-box).

### Threats specific to GenAI, RAG, agents and multimodal systems
- **GenAI:** direct and indirect prompt injection, jailbreaks, sensitive information disclosure, hidden context (system prompt) exposure, misinformation, improper output handling.
- **RAG:** knowledge-base poisoning, indirect injection, permission bypass, embedding inversion, cross-tenant leakage.
- **Agentic:** goal hijack (ASI01), tool misuse (ASI02), identity and privilege abuse (ASI03), agentic supply chain (ASI04), unexpected code execution (ASI05), memory and context poisoning (ASI06), insecure inter-agent communication (ASI07), cascading failures (ASI08), human-agent trust exploitation (ASI09), rogue agents (ASI10).
- **Multimodal:** instructions hidden in images, audio or video (**cross-modal injection**), adversarial perturbations, steganographic payloads, deepfakes.

### Availability attacks
- **Compute exhaustion:** sponge examples, very long or complex prompts, recursive agent loops.
- **Token exhaustion / denial of wallet:** run up usage costs or hit quotas so legitimate users lose service (OWASP **LLM06:2026** *Unbounded Consumption*).
- Defences: rate limits, quotas, max tokens, timeouts, loop limits, cost alerts, budget caps, circuit breakers.

---

## 6.2 Secure AI Development Lifecycle (AIDLC) and Change Management

### Security across the AI/ML pipeline and CI/CD (MLOps/LLMOps)
Map security activities onto each stage (cf. the UK NCSC / US CISA *Guidelines for Secure AI System Development*: **secure design → secure development → secure deployment → secure operation and maintenance**):

| Stage | Security activities |
|---|---|
| Plan / design | Use-case risk tiering, threat model, privacy review, data-rights check |
| Data | Provenance, classification, validation, versioning, poisoning checks |
| Build / train | Secure environments, signed artefacts, dependency scanning, experiment tracking |
| Evaluate | Accuracy, bias, robustness, safety and jailbreak tests, red team |
| Deploy | Gating, signing verification, least-privilege serving, guardrails |
| Operate | Monitoring, drift detection, incident response, periodic reassessment |
| Retire | Decommissioning, data deletion, credential revocation |

### Environmental controls
- **Separation** of dev, test, staging and production (accounts, networks, data). **Production data is not used in dev** without approval and masking.
- **Least privilege** for people, pipelines and notebooks.
- **Secure API integration:** authenticated, scoped, rate-limited connections to model providers and tools. Secrets in vaults.

### AI-specific change management
Version **and** change-control all of these: **model** (weights, base model, fine-tunes), **dataset**, **retrieval index / knowledge base**, **prompts and system instructions**, guardrail configs, tool grants, and vendor model versions. A change to any of them can change behaviour, so each change needs evaluation and approval in proportion to its risk.

### Staged rollouts and rollback
| Strategy | How it works |
|---|---|
| **Shadow deployment** | The new model runs on live traffic but its outputs aren't used. Compare against production |
| **Canary deployment** | Route a small % of traffic to the new model. Watch metrics. Expand step by step |
| **Blue/green** | Two identical environments. Switch traffic. Instant switch back |
| **A/B testing** | Split traffic to compare outcomes (a business experiment) |
| **Feature flags** | Turn capabilities (e.g. a new tool) on or off without redeploying |

Rollback criteria and procedures are defined **before** release, and tested.

---

## 6.3 Secure AI Supply Chain, Procurement and Provenance

### Third-party vendor risks, certifications and assessment reports
Risks: data use for training, data residency, sub-processors, silent model changes, outages, vendor lock-in, IP indemnity, insufficient security testing. Evidence to ask for: **ISO/IEC 42001** and ISO 27001 certificates, **SOC 2 Type II** reports, penetration and red-team summaries, model cards and system cards, CSA STAR entries, EU AI Act conformity documentation (where relevant).

### Acquisition practices, data ownership, licensing and legal considerations
- Contracts set **who owns** inputs, outputs, fine-tuned weights and derived data, and whether the vendor may **train on your data**.
- **Licences:** open-weight model licences differ (permissive such as Apache-2.0/MIT, vs custom licences with use restrictions or commercial thresholds). Dataset licences (e.g. non-commercial). Copyright of outputs.
- Legal: export controls, sector regulation, liability, indemnities, audit rights, exit and data return or deletion.

### Pedigree and provenance verification
- **Pedigree:** the history and lineage of a component (who made it, from what base, through which modifications).
- **Provenance verification:** **cryptographic hashing** (does the file match the published digest?) and **digital signatures** (did a trusted publisher sign it?). Build attestations (e.g. SLSA, in-toto). Verified publishers on model hubs.

### AI Bill of Materials (AIBOM)
An inventory of **hardware, software and data dependencies** for an AI system: base and fine-tuned models (versions, hashes, licences), datasets (sources, versions, licences), frameworks and libraries, inference runtime, accelerator and hardware requirements, external APIs, tools and MCP servers. Formats: CycloneDX ML-BOM, SPDX 3.0 AI and Dataset profiles. Use it for vulnerability response, licence compliance and audit.

---

## 6.4 AI Security Testing and Red Teaming

### Scope, objectives and test scenarios
- **Rules of engagement:** authorisation, in-scope systems (model, app, RAG, agents, tools), out-of-scope items, test accounts, data handling (no real PII exfiltration), safety stop conditions, timing, communication.
- **Objectives:** e.g. "Can an external user cause the support agent to disclose another customer's data or issue a refund?" Objectives should come from the **threat model and risk tier**.
- **Scenarios:** direct/indirect injection, jailbreak, data leakage, excessive agency, tool abuse, cost exhaustion, harmful content, bias, poisoning (in test environments).

### Adversarial testing of GenAI, RAG and agentic systems
- **GenAI:** jailbreak suites, multi-turn escalation (e.g. Crescendo-style), encoding and obfuscation, many-shot, multilingual, multimodal payloads, system-prompt extraction.
- **RAG:** plant malicious documents, test permission-aware retrieval, cross-tenant leakage, embedding inversion.
- **Agentic:** goal hijack through tool outputs, privilege escalation via tool chaining, memory poisoning that persists, inter-agent spoofing, unsafe code execution, human-approval bypass (e.g. misleading summaries shown to the approver).

### AI red-teaming methods
- **AI red teaming** covers both **security** (attacks on confidentiality, integrity, availability) and **responsible-AI/safety harms** (harmful content, bias, misinformation). It is broader than traditional pentesting.
- Mix of **manual, creative probing** and **automated attack generation** at scale. **Diverse** red teamers (domain experts, different languages and cultures).
- Iterate: test → mitigate → retest. Measure **attack success rate (ASR)**. Treat results as probabilistic: repeat attempts, because outputs are non-deterministic.
- Methodology sources: Microsoft AI Red Team, OWASP GenAI Red Teaming Guide, CSA Agentic AI Red Teaming Guide, MITRE ATLAS.

### AI-assisted security tools
Automated frameworks that use AI to attack AI: **PyRIT** (Microsoft), **garak** (LLM vulnerability scanner), promptfoo and others. Uses: attacker LLMs generating jailbreaks, scoring LLMs judging success, fuzzing, **discovering new attack paths** through tool chains. Caveats: LLM judges can be wrong, so validate findings by hand.

---

## 6.5 Evaluating, Validating and Reporting Assessment Findings

### Triage of findings
Rate by **severity** (impact), **exploitability** (skill and access needed, is the technique public), **reproducibility** (how often it succeeds; e.g. 3/10 attempts, which matters given non-determinism), and **business impact** (data, actions, regulation, reputation, number of users).

### Security vulnerabilities vs model limitations
| Model limitation | Security vulnerability |
|---|---|
| Inherent, probabilistic behaviour of the model (hallucination, occasional inconsistency, knowledge cutoff) | A flaw an **adversary can exploit** to break a security property or policy |
| Fixed with better models, grounding, UX disclosure, HITL | Fixed with design and control changes (scoping, permission checks, output encoding) |
| e.g. the chatbot invents a non-existent policy | e.g. a poisoned document makes the chatbot email customer data out |

The same behaviour can be either, depending on **impact and exploitability**. A hallucination that triggers an unvalidated payment is a security finding about **missing controls**. Report it that way.

### Correlating findings with industry frameworks
Tag each finding with **OWASP LLM Top 10 (2026)** and/or **Agentic Top 10** IDs, **MITRE ATLAS** technique IDs, and where relevant **NIST AI 100-2** categories and CWE. This gives a common language, makes metrics possible, and makes it easy to check coverage gaps.

### Evidence and reproducibility steps
Exact prompts or payloads, conversation transcripts, model and version, parameters (temperature), system prompt and config version, retrieved documents, tool calls, timestamps, success rate across N attempts, screenshots or logs, environment. Handle sensitive evidence securely.

### Risk communication
- **Technical audience:** root cause, reproduction steps, framework IDs, specific fixes.
- **Non-technical / executive audience:** business impact, likelihood, regulatory exposure, recommended decision (fix, accept, restrict), cost and time. Avoid jargon. Use risk ratings tied to the risk appetite.

---

## 6.6 Defining, Implementing and Validating Mitigations

### Targeted mitigations
| Mitigation | Addresses |
|---|---|
| **Adversarial training** (train on adversarial examples) | Evasion, some jailbreaks |
| **Provenance tracking** | Poisoning, supply chain, synthetic-data contamination |
| **Data validation** | Poisoning, quality problems |
| **Permission-aware retrieval** | RAG data leakage |
| **Least-privilege tools + HITL** | Excessive agency, injection impact |
| **Output encoding / validation** | Improper output handling |
| **DP training** | Membership inference, memorisation |

### Filtering, sandboxing, rate limiting and watermarking
- **Filtering:** input and output guardrails (probabilistic, can be bypassed: one layer only).
- **Sandboxing:** contains code execution and tool effects.
- **Rate limiting:** limits extraction, brute-force jailbreaking and cost attacks.
- **Watermarking:** proves ownership, labels synthetic content. Supports detection and accountability; it is not a preventive control.

### Prioritising mitigations by risk, feasibility and business context
Prioritise by **risk reduction per unit of effort**, feasibility (technical, cost, latency, usability impact), business context (how critical the use case is, regulatory deadlines) and **dependencies** (e.g. permission-aware retrieval may need data classification first). Quick wins: remove unnecessary tools, add approval gates, rate limits.

### Validating mitigations with regression testing
Re-run the original exploit and **variants** (attackers adapt). Keep an **adversarial regression suite** in CI/CD so future changes don't reintroduce the issue. Check that the mitigation **doesn't break functionality** (false refusals) or fairness.

### Continuous monitoring for residual risk
No mitigation reaches zero risk for AI. Track **residual risk**: monitor attack attempts, guardrail bypass rates, new public techniques. Reassess on triggers (2.3). Formally accept residual risk at the right level.

---

## Exam traps — Domain 6

- **STRIDE** = threat categories per property. **PASTA** = 7-stage risk-centric process. **MAESTRO** = 7-layer agentic framework (L6 Security & Compliance is **vertical**).
- **Inversion** reconstructs *features*. **Membership inference** tests *presence*. **Extraction** copies *functionality*.
- **AI red teaming covers both security and responsible-AI harms.** It is broader than a pentest.
- Report **success rates over multiple attempts**, because outputs are non-deterministic.
- Hallucination = limitation, *unless* it can be exploited or drives actions without controls.
- **Canary** = small % of live traffic. **Shadow** = live traffic, outputs not used. **Blue/green** = switch environments.
- **Version prompts and retrieval indexes** as well as models and datasets.
- Hashing proves **integrity**. A digital signature proves integrity **and the publisher's identity**.
- Mitigations are only done once **validated by regression tests** and monitored for residual risk.

## Recall checklist
- [ ] Apply STRIDE to a RAG agent (one threat per letter)
- [ ] Recite PASTA's 7 stages and MAESTRO's 7 layers
- [ ] Explain the 6 adversarial ML attacks with their stage and defences
- [ ] Explain canary vs shadow vs blue/green
- [ ] List what goes in an AIBOM
- [ ] Draft red-team rules of engagement for an agent with payment tools
- [ ] Write a finding with severity, reproducibility, ATLAS/OWASP mapping and an executive summary
- [ ] Explain why regression testing and residual-risk monitoring are needed after mitigation
