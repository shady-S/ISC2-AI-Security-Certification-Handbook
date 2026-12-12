# Domain 3 — AI Data Management, Privacy, and Model Security (19%)

[← Domain 2](domain-2-governance-ethics-risk-compliance.md) · [README](../README.md) · [Domain 4 →](domain-4-architecture-engineering-iam.md)

Joint-heaviest domain. Two halves: **data** (governance, privacy, training-data integrity, crypto) and **models** (lifecycle governance, CIA of the model, supply chain). [Appendix B](appendix-b-attack-control-matrix.md) maps each attack to its controls.

---

## 3.1 AI Data Governance, Lineage and Accountability

### Data ownership roles
| Role | Responsibility |
|---|---|
| **Information / data owner** | Senior business person **accountable** for the data. Classifies it, approves access and use (including use for AI training) |
| **Data steward** | Day-to-day quality, metadata, definitions, policy compliance |
| **Data custodian** | Technical safekeeping: storage, backup, access controls, encryption (often IT) |
| **Data controller** (GDPR) | Decides the **purposes and means** of processing personal data |
| **Data processor** (GDPR) | Processes personal data **on behalf of** the controller (e.g. an AI API vendor) |
| **Data subject** | The individual the data is about |

### Data sovereignty and cross-border residency
- **Sovereignty:** data is subject to the laws of the country where it sits, or whose provider holds it. **Residency:** where data is physically stored. **Localisation:** a legal requirement to keep data in-country.
- GDPR Chapter V transfers: adequacy decisions, Standard Contractual Clauses (SCCs) plus transfer impact assessments, Binding Corporate Rules.
- AI-specific: the **inference region** (prompts may be processed in another region), vendor logs and abuse-monitoring copies, global model endpoints, fine-tuning jobs running abroad. Choose regional endpoints and get contractual commitments.

### Classification, tagging and sensitive-data impact assessments
- Classify **before** data enters AI pipelines. Tag datasets, documents and vector-store chunks with sensitivity labels so **retrieval and access controls** can enforce them.
- Run a sensitive-data impact assessment or DPIA when personal or regulated data is used for training, fine-tuning or RAG.

### Provenance, lineage and sourcing (real vs synthetic)
- **Provenance:** *where data came from* (source, collection method, licence, consent).
- **Lineage:** *what happened to it since*: transformations, joins, which models were trained on which dataset versions.
- Label **real vs synthetic** data, and record the generator and its version. This protects against model collapse and contamination.
- Tools: data catalogues, ML metadata stores, dataset versioning (e.g. DVC, lakeFS), signed manifests.

### Chain-of-custody controls
A record of **who held or changed the data and when**, from collection to deletion. Hashes and signatures at each handover, immutable logs, access logging. It is needed for forensic evidence (5.5) and audits (2.6).

### AI data lifecycle
Collection → validation → transformation → (labelling) → storage → training/use → **retention → archiving → deletion**. Each stage needs an owner, controls and a record.

---

## 3.2 Data Privacy and Compliance Controls

### Privacy by Design
Cavoukian's 7 principles: proactive not reactive · privacy as the **default** · privacy embedded into the design · full functionality (positive-sum) · end-to-end security · visibility and transparency · respect for user privacy. GDPR Art. 25 makes **data protection by design and by default** a legal duty.

Core data-protection principles (GDPR Art. 5) to apply to AI: **lawfulness, fairness, transparency · purpose limitation · data minimisation · accuracy · storage limitation · integrity and confidentiality · accountability.**

### Data protection techniques
| Technique | Key point |
|---|---|
| **Tokenisation** | A random token replaces the value. Reversible through the vault. Takes systems out of PCI scope |
| **Anonymisation** | Irreversible. Truly anonymous data is outside GDPR. Hard to achieve with rich data |
| **Differential privacy** | Calibrated noise. Privacy budget **ε (lower = stronger privacy)**. **DP-SGD** clips per-example gradients and adds noise during training, limiting memorisation and membership inference. See NIST SP 800-226 |
| **Masking** | Hides values (static or dynamic) |
| **Noise injection** | Adds random perturbation to data or outputs. Differential privacy is the formal, provable version |
| Also know | **Federated learning** (train where the data sits; share only updates — which can still leak), **homomorphic encryption** (compute on encrypted data), **secure multi-party computation** |

### Global privacy regulations
| Law | Scope | AI-relevant points |
|---|---|---|
| **GDPR** | Personal data of people in the EU | Lawful basis, DPIA (Art. 35), **Art. 22** right not to be subject to solely automated decisions with legal or similarly significant effects, **Art. 13–15** right to meaningful information about the logic involved, **right to erasure (Art. 17)**, breach notification to the regulator within **72 hours**, fines up to **€20M / 4%** |
| **HIPAA** | PHI held by US covered entities and business associates | Privacy, Security and Breach Notification Rules. **Business Associate Agreement** needed with AI vendors that handle PHI. De-identification by **Safe Harbor** (remove 18 identifiers) or **Expert Determination** |
| **PCI DSS** (v4.0.x) | Cardholder data | Don't let PAN or sensitive authentication data reach prompts, logs, training data or vector stores. Tokenise. Keep AI out of the cardholder data environment (CDE) where possible |
| Also | India **DPDP Act 2023**, CCPA/CPRA, sector rules | Consent, notice, purpose, rights |

### AI-specific privacy challenges
- **Unintended bias** from proxies, which brings fairness and privacy together (e.g. inferring protected attributes).
- **Right to erasure:** data memorised in the weights can't simply be deleted. Options: retraining, **machine unlearning**, output suppression, documented limits. Design for it up front (data minimisation, DP, keeping personal data out of training).
- **Memorisation and regurgitation** of training data. **Membership inference.** **Inference of sensitive attributes.**
- Prompts and outputs are personal data too: log, retain and mask them accordingly (5.2).
- Transparency: explaining automated decisions (Art. 22, Art. 13–15).

---

## 3.3 Securing AI Training Data and Datasets

### Training data integrity
Hash and sign datasets. Immutable storage for approved versions. Access control on write. Validate schema and statistics on every ingest. Reproducible training (the same data version gives the same model).

### Poisoning, backdoors and extraction
| Attack | What happens | Mitigation |
|---|---|---|
| **Availability (indiscriminate) poisoning** | Degrades overall accuracy | Data validation, outlier/anomaly detection, robust training, holdout evaluation |
| **Targeted poisoning** | Causes specific misclassifications | Provenance, data sanitisation, influence analysis |
| **Backdoor / trojan** | A hidden **trigger** produces attacker-chosen behaviour; otherwise the model behaves normally | Trusted sources, trigger scanning, fine-pruning, red-team tests for triggers, provenance of pre-trained models |
| **Clean-label poisoning** | Poisoned samples carry *correct* labels, so they pass human review | Statistical and influence-based detection, provenance |
| **Web-scale poisoning** (split-view, front-running) | An attacker buys expired domains that hosted dataset URLs, or edits sources (e.g. wiki pages) just before a snapshot | Verify content **hashes** recorded at curation time. Time-diverse snapshots |
| **Training-data extraction** | The attacker gets the model to output memorised training data | Deduplication, DP training, output filters, removing secrets and PII from training data |

Also in scope: **RAG/knowledge-base poisoning** and **fine-tuning poisoning** (fine-tuning attacks are now part of OWASP LLM05:2026 *Data and Model Poisoning*).

### Unauthorised label modification and malicious datasets
- Label flipping by insiders or compromised annotators → restrict and log labelling access, use **multiple annotators with agreement checks**, audit samples, keep separation of duties between labelling and approval.
- Third-party or public datasets: verify the source and hashes, scan for malicious content (including **pickle-based dataset loaders** that can run code), quarantine before use.

### Dataset tampering and versioning
Version every dataset (and the retrieval index), record hashes, keep them **immutable**, and link each model version to the exact dataset versions it was trained on (lineage). This enables rollback, forensics and reproducibility.

### Recursive training and synthetic-data trustworthiness
- Training on model outputs, including scraped web content that is now partly AI-generated, risks **model collapse** and amplified bias or errors.
- Controls: label and track synthetic data, cap its proportion, validate it against real distributions, keep anchor datasets of human-generated data, and check synthetic data for memorised real records (privacy).

---

## 3.4 Cryptographic and Data Protection Solutions

### Data Security Posture Management (DSPM)
Tools that **discover and classify sensitive data across cloud stores**, map who and what can access it, and flag risky exposure (e.g. PII in a training bucket open to too many roles, shadow copies of datasets). In AI programmes, DSPM finds the data that is about to go into AI pipelines.

### DLP and semantic filtering on AI inputs and outputs
- Traditional DLP uses regexes and fingerprints (card numbers, IDs). **Semantic DLP** uses ML or NLP to catch *meaning*: source code, confidential strategy, paraphrased PII.
- Apply it to **prompts** (stop sensitive data going *to* the model or vendor) and **outputs** (stop leakage *from* the model or RAG). Also to file uploads and tool calls.

### Encryption for data in each state
| State | Controls |
|---|---|
| **At rest** | AES-256 on storage, datasets, model weights, vector DBs, backups. Customer-managed keys |
| **In transit** | TLS 1.2+/1.3, mTLS between services, agents and tools |
| **In use** | **Confidential computing / TEEs** (2.5), homomorphic encryption, secure multi-party computation |

### Key management lifecycle
Generation → distribution → storage → use → **rotation** → revocation → destruction.
- **KMS:** managed key service. **HSM:** tamper-resistant hardware root of trust.
- **BYOK (Bring Your Own Key):** you generate the key and import it into the provider's KMS. **HYOK / external key management:** the key never leaves your control.
- **Secrets management** (vaults) for API keys, model-provider tokens and agent credentials. **Never in prompts, code or notebooks.** Rotate automatically.
- Envelope encryption: data keys encrypted by key-encryption keys.

### Purpose-based and restricted data access controls
- Grant access by **purpose** as well as role. "Can this dataset be used *for training model X*?" is a different question from "can this user read it?"
- **Agentic AI data catalogues:** a governed catalogue that agents query, which exposes only datasets tagged as approved for that agent's purpose, with policy enforced at query time.
- Row- and column-level security, attribute-based policies (4.6).

### Media sanitisation on high-density AI storage
- NIST SP 800-88 categories: **Clear** (logical overwrite), **Purge** (makes recovery infeasible even with lab techniques, e.g. crypto erase, block erase), **Destroy** (physical: shredding, disintegration, incineration).
- **Cryptographic erasure:** destroy the encryption keys so the encrypted data is unreadable. Fast and effective for huge SSD/NVMe arrays and cloud storage, **as long as the data was always encrypted** and every key copy is destroyed.
- **Micro-shredding / disintegration:** physical destruction to very small particle sizes. High-density flash stores lots of data per chip, so fragments must be small enough.
- Plan for GPU-server local NVMe drives, data-lake storage and backups when hardware is retired.

---

## 3.5 AI Model Lifecycle and Security Governance

### Model governance
- **Ownership:** a named model owner for every model.
- **Risk classification:** tie each model to its use-case risk tier (2.3).
- **Approval workflows:** risk-proportionate gates (security review, bias evaluation, legal), with **separation of duties** between developer and approver.

### Model documentation and approved registries
- **Model cards** (Mitchell et al., 2019): intended use and out-of-scope uses, training-data summary, evaluation metrics including results by subgroup, limitations, ethical considerations, version and owner. Pair with **datasheets for datasets**.
- **Approved model registry:** the single source of truth for models allowed in production (versions, hashes or signatures, approval status, lineage). Deployment pipelines **only pull from the registry**. Unregistered models are blocked.

### Deployment pipeline security
Validation (tests, evals, security scans) → **packaging** (container plus signed model artefact) → **serving** (hardened inference endpoint) → **credential management** (pipeline identities with least privilege, short-lived tokens, no long-lived keys in CI). See 4.3.

### Input/output sanitisation, updates and rollback
- Sanitise inputs and validate or encode outputs before downstream use (OWASP LLM10:2026 *Improper Output Handling*: XSS, SQL injection, command injection, SSRF and terminal-escape sinks).
- Plan updates (vendor model version pinning, change notes) and keep a **tested rollback** to the last known-good model, prompts and index.

### Security lifecycle monitoring
Model drift, **bias tracking** (fairness metrics over time), anomaly detection on inputs, outputs and usage, guardrail trigger rates, extraction-like query patterns (5.2, 5.3).

### Privacy-preserving audit trails for AI data events
Log who accessed which data for which model and purpose, plus training runs and data deletions. **Mask or pseudonymise** personal data inside the logs, protect log integrity (append-only, hashing), and limit retention.

---

## 3.6 Model Confidentiality, Integrity and Availability

### Confidentiality (weights, algorithms, IP)
Weights are high-value IP and can encode training data. Controls: encryption at rest, strict access to registries and buckets, confidential computing for hosted inference, no download path from production, insider-threat monitoring, DLP for weight files, legal protection (trade secret).

### Model extraction prevention
Extraction (model stealing) = rebuilding a working copy of a model through many queries, or **distillation** of a proprietary LLM's outputs.
- Rate limiting and quotas per identity. **Query-pattern anomaly detection.**
- Return **labels instead of full probability scores**, round or perturb confidence values.
- Authentication on all endpoints. Terms of service. **Watermarking** of outputs or the model so theft can be proven.

### Watermarking and fingerprinting
- **Model watermarking:** deliberately embedding a secret, verifiable signal (e.g. a trigger set the model reacts to in a known way, or a statistical signature in generated text) so **ownership can be proven** or outputs identified.
- **Fingerprinting:** identifying a model from its *inherent* characteristics or behaviour, without embedding anything. Used to detect stolen or derived models.
- **Output watermarking** for GenAI content links to synthetic-content labelling (2.6). Watermarks can be weakened by paraphrasing or fine-tuning, so they are evidence, not a guarantee.

### Integrity (signing, hashing, version control)
Hash every artefact. **Sign** models (e.g. OpenSSF model signing using Sigstore) and **verify the signature at load time**. Version control for code, prompts, configs, datasets and models. Restrict write access to registries.

### Availability (rate limiting, quotas, graceful degradation)
- Per-user, per-key and per-tenant **rate limits** and **token quotas**. Max input and output tokens. Timeouts. Limits on agent loops and recursion depth.
- **Graceful degradation:** fall back to a smaller model, cached answers, a rules-based flow, or a human queue when the model is overloaded or unsafe. **Fail closed** for high-risk actions.
- Capacity planning and autoscaling **with cost ceilings** (to limit denial-of-wallet).

---

## 3.7 AI Data and Model Supply Chain Risks

### Supply chain risk assessments for third-party, open and public datasets
Licence and terms · provenance and collection method · known poisoning or quality issues · presence of PII or copyrighted content · maintenance and integrity (hashes) · fitness for purpose and bias.

### Provenance and authenticity verification for third-party vendors
Verify publisher identity (verified organisations on model hubs), **signatures and hashes**, attestations (e.g. SLSA-style build provenance), AIBOMs, and certification or assessment reports (6.3).

### Risks of foundation and pre-trained models
- **Hidden backdoors** or poisoned behaviour inherited downstream.
- **Unsafe serialisation:** pickle-based formats (`.pkl`, older PyTorch `.bin/.pt`) can run code on load → use **safetensors**, scan models, load in sandboxes.
- **Typosquatting and namespace hijacking** on model hubs (look-alike names, re-registered deleted organisation names).
- **Unknown training data:** licence, copyright, bias and PII exposure you can't audit.
- **Vendor changes:** silent model updates causing behavioural drift. Deprecation.
- Concentration risk: many downstream apps depend on a few models.

---

## Exam traps — Domain 3

- **Owner = accountable. Custodian = technical safekeeping. Steward = quality and metadata.**
- **Controller decides purposes and means. Processor acts on instructions.**
- **Crypto-erase only works if the data was always encrypted** and every key copy is destroyed.
- **Return labels, not probabilities,** to make extraction and inversion harder.
- **Clean-label poisoning gets past human label review.**
- **Watermarking** = embedded on purpose. **Fingerprinting** = inherent characteristics.
- **Pickle = code execution risk** → safetensors, and verify signatures.
- **Lineage** = what happened to the data. **Provenance** = where it came from.
- Machine unlearning is **approximate**. Retraining without the data is the most reliable option, but expensive.

## Recall checklist
- [ ] Explain each type of poisoning and its best mitigation
- [ ] Explain how DP-SGD reduces membership-inference risk
- [ ] Give GDPR Art. 17 vs Art. 22 and why each is hard for AI
- [ ] Explain Clear vs Purge vs Destroy, and when crypto-erase is appropriate
- [ ] List what a model card contains
- [ ] Give three controls each for model confidentiality, integrity and availability
- [ ] Explain BYOK vs HYOK
- [ ] List five pre-trained model supply-chain risks
