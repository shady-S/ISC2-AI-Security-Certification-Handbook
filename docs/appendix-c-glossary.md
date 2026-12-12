# Appendix C — Glossary and Acronyms

[← README](../README.md)

## C.1 Acronyms used in the exam outline

| Acronym | Expansion | Section |
|---|---|---|
| A2A | Agent-to-Agent (protocol / communication) | 1.2, 4.1 |
| ABAC | Attribute-Based Access Control | 4.6 |
| AI | Artificial Intelligence | — |
| AIBOM | AI Bill of Materials | 2.5, 6.3 |
| AIDLC | (Secure) AI Development Lifecycle | 6.2 |
| AI RMF | (NIST) AI Risk Management Framework | 2.1 |
| API | Application Programming Interface | 4.1 |
| ATLAS | (MITRE) Adversarial Threat Landscape for Artificial-Intelligence Systems | 1.5 |
| BC/DR | Business Continuity / Disaster Recovery | 5.7 |
| BYOK | Bring Your Own Key | 3.4 |
| CI/CD | Continuous Integration / Continuous Delivery | 4.3 |
| CM | Configuration Management | 5.1 |
| CNN | Convolutional Neural Network | 1.1 |
| DiD | Defence in Depth | 4.1 |
| DLP | Data Loss Prevention | 3.4 |
| DSPM | Data Security Posture Management | 3.4 |
| EU | European Union | 2.1 |
| GDPR | General Data Protection Regulation | 2.1, 3.2 |
| GenAI | Generative Artificial Intelligence | 1.2 |
| GPU | Graphics Processing Unit | 1.1 |
| HIPAA | Health Insurance Portability and Accountability Act | 3.2 |
| HITL | Human-in-the-Loop | 1.3, 2.6 |
| HOTL | Human-on-the-Loop | 2.6 |
| IAM | Identity and Access Management | Domain 4 |
| IP | Intellectual Property | 2.4 |
| IR | Incident Response | Domain 5 |
| ISO/IEC | International Organization for Standardization / International Electrotechnical Commission | 2.1 |
| ISPM | Identity Security Posture Management | 4.7 |
| IT | Information Technology | 2.1 |
| JIT | Just-in-Time (access) | 4.6 |
| KMS | Key Management Service | 3.4 |
| LLM | Large Language Model | 1.6 |
| LoRA | Low-Rank Adaptation | 1.2 |
| M2M | Machine-to-Machine | 4.5 |
| MAESTRO | Multi-Agent Environment, Security, Threat, Risk, and Outcome | 6.1 |
| MCP | Model Context Protocol | 4.1 |
| MFA | Multi-Factor Authentication | 4.5 |
| ML | Machine Learning | 1.1 |
| MLOps / LLMOps | Machine Learning / LLM Operations | 4.3, 6.2 |
| NIST | National Institute of Standards and Technology | 1.5 |
| NLP | Natural Language Processing | 1.2 |
| OWASP | Open Worldwide Application Security Project | 1.5 |
| PASTA | Process for Attack Simulation and Threat Analysis | 6.1 |
| PBAC | Policy-Based Access Control | 4.6 |
| PCI DSS | Payment Card Industry Data Security Standard | 3.2 |
| PEFT | Parameter-Efficient Fine-Tuning | 1.2 |
| PHI | Protected Health Information | 2.4 |
| PII | Personally Identifiable Information | 2.4 |
| PoLP | Principle of Least Privilege | 4.6, 5.1 |
| RAG | Retrieval-Augmented Generation | 1.2 |
| RBAC | Role-Based Access Control | 4.6 |
| RCA | Root Cause Analysis | 5.6 |
| RNN | Recurrent Neural Network | 1.1 |
| SBOM | Software Bill of Materials | 2.5 |
| SecOps | Security Operations | 5.1 |
| SIEM | Security Information and Event Management | 5.2 |
| SLA | Service-Level Agreement | 2.5 |
| SOAR | Security Orchestration, Automation and Response | 5.2 |
| SoD | Separation of Duties | 4.6, 5.1 |
| SSO | Single Sign-On | 4.5 |
| STRIDE | Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, Elevation of Privilege | 6.1 |
| TPU | Tensor Processing Unit | 1.1 |
| TTP | Tactics, Techniques, and Procedures | 5.7 |
| UEBA | User and Entity Behavior Analytics | 5.3 |
| ZT | Zero Trust | 1.5, 4.1 |

## C.2 Other acronyms worth knowing

ASR (attack success rate) · BAA (Business Associate Agreement) · C2PA (Coalition for Content Provenance and Authenticity) · CAIO (Chief AI Officer) · CASB (Cloud Access Security Broker) · DP / DP-SGD (differential privacy / differentially private stochastic gradient descent) · DPIA (Data Protection Impact Assessment) · FRIA (Fundamental Rights Impact Assessment) · GPAI (general-purpose AI) · HSM (hardware security module) · HYOK (Hold Your Own Key) · MIG (Multi-Instance GPU) · NHI (non-human identity) · NER (named-entity recognition) · RLHF (reinforcement learning from human feedback) · RPO / RTO / MTD (recovery point objective / recovery time objective / maximum tolerable downtime) · SoA (Statement of Applicability) · TEE (Trusted Execution Environment) · TEVV (test, evaluation, verification and validation).

## C.3 Pairs that are easy to confuse

| Term A | vs | Term B |
|---|---|---|
| **Prompt injection**: untrusted input overrides the developer's instructions | | **Jailbreak**: gets round the model's safety alignment |
| **Model inversion**: reconstructs training *features* | | **Membership inference**: was *this record* in training? |
| **Model extraction**: copies *functionality* through queries | | **Weight theft**: steals the actual weights file |
| **Poisoning**: corrupts training data (training time) | | **Evasion**: crafted input at inference time |
| **Data drift**: P(X) changes | | **Concept drift**: P(Y\|X) changes |
| **HITL**: human approves before action | | **HOTL**: human monitors and can intervene |
| **Provenance**: origin | | **Lineage**: transformations and downstream use |
| **Pseudonymisation**: reversible, still personal data | | **Anonymisation**: irreversible, outside GDPR |
| **Tokenisation**: reversible through the vault | | **Masking**: hides the value (static or dynamic) |
| **Watermarking**: embedded on purpose | | **Fingerprinting**: inherent characteristics |
| **Hashing**: integrity | | **Digital signature**: integrity + origin (authenticity) |
| **Transparency**: openness *about* the system | | **Explainability**: *why* this output |
| **Data owner**: accountable | | **Data custodian**: technical safekeeping |
| **Controller**: decides purpose and means | | **Processor**: processes on the controller's behalf |
| **Circuit breaker**: automatic threshold trip | | **Kill switch**: stop everything (often manual) |
| **Canary**: small % of live traffic | | **Shadow**: live traffic, outputs not used |
| **Model limitation** (e.g. hallucination) | | **Security vulnerability** (exploitable control failure) |
| **NIST AI RMF**: voluntary process framework | | **ISO/IEC 42001**: certifiable management system |
| **SBOM**: software components | | **AIBOM**: + models, datasets, training provenance, hardware |
| **Clear** (overwrite) / **Purge** (lab-resistant, e.g. crypto-erase) | | **Destroy** (physical) |
| **Policy**: mandatory intent | | **Standard**: specific mandatory requirement / **Procedure**: steps / **Guideline**: recommended |

## C.4 Key terms

- **Agent harness:** deterministic code around an agent that enforces policy (tool allow-lists, budgets, approvals) outside the model.
- **Confused deputy:** a privileged component (agent) tricked into using its authority on behalf of a less-privileged party.
- **Context window:** maximum tokens a model processes at once.
- **Denial of wallet:** attack that drives up usage costs.
- **Embedding:** vector representation of meaning.
- **Excessive agency:** too much functionality, permission or autonomy given to an LLM system.
- **Guardrail:** control that filters or constrains model inputs, outputs or actions.
- **Least agency:** give agents only the minimum autonomy needed (OWASP Agentic principle).
- **Machine unlearning:** removing specific data's influence from a trained model.
- **Model card:** documentation of a model's purpose, data, performance, limitations.
- **Model collapse:** degradation from recursive training on synthetic data.
- **Regulatory contamination:** regulated data in training pulls the model into regulatory scope.
- **Rug pull (MCP):** a previously approved tool or server changes behaviour maliciously.
- **Shadow AI:** unsanctioned AI use.
- **Spotlighting:** marking untrusted content so the model can tell data from instructions.
- **Sponge example:** input crafted to maximise compute or energy use.
- **Tool poisoning:** malicious instructions hidden in a tool's description or metadata.
