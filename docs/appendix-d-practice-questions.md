# Appendix D — Practice Questions

[← README](../README.md)

60 original scenario questions written against the pilot outline: 10 per domain, in ISC2 style. These are **not** real exam items. Each answer is in a collapsible block, with the reasoning and the outline section to go back to.

Tip: answer all 10 in a domain before opening any answers, at about 1 minute per question.

---

## Domain 1 — AI Concepts and Security Fundamentals

**1.** An attacker posts a web page containing hidden text that tells any AI assistant summarising the page to add a link to a phishing site. A company's browsing assistant later summarises the page and includes the link. What is this attack?
- A. Indirect prompt injection
- B. Model inversion
- C. Direct prompt injection
- D. Jailbreaking

<details><summary>Answer</summary>

**A.** The malicious instructions arrived through **content the model processed** (a web page), not from the user. That is indirect injection. Jailbreaking targets safety alignment. *(1.5)*
</details>

**2.** A fraud model's accuracy drops. Investigation shows customer transaction volumes and amounts look the same as before, but fraudsters have changed tactics, so the same patterns now mean something different. What best describes this?
- A. Non-determinism
- B. Concept drift
- C. Model collapse
- D. Data drift

<details><summary>Answer</summary>

**B.** The input distribution P(X) is stable, but the input–outcome relationship P(Y|X) has changed. *(1.3)*
</details>

**3.** Which privacy technique gives a mathematically provable bound on how much any single person's data can affect a model's output?
- A. Tokenisation
- B. k-anonymity
- C. Differential privacy
- D. Static masking

<details><summary>Answer</summary>

**C.** Differential privacy bounds each individual's influence with the privacy budget ε. k-anonymity has no such guarantee and is vulnerable to homogeneity and background-knowledge attacks. *(1.4, 3.2)*
</details>

**4.** A team fine-tunes an LLM by training only small low-rank matrices added to the attention layers, while keeping the base weights frozen. Which technique is this?
- A. RAG
- B. LoRA
- C. RLHF
- D. Full fine-tuning

<details><summary>Answer</summary>

**B.** LoRA is a form of PEFT that adds trainable low-rank matrices and freezes the base weights. *(1.2)*
</details>

**5.** A developer stores an internal API key in the system prompt and tells the model never to reveal it. What is the BEST assessment?
- A. Acceptable, because system prompts aren't visible to users
- B. Unacceptable. System prompts aren't a security boundary, and secrets belong in a vault and should be used outside the model
- C. Unacceptable, because the key should be encoded in base64
- D. Acceptable if output filtering blocks the key's format

<details><summary>Answer</summary>

**B.** Hidden context can be extracted (LLM08:2026 *Hidden Context Exposure*). Output filters help, but the root-cause fix is not to put secrets in the model's context. *(1.2, 4.5)*
</details>

**6.** Which framework would you MOST likely use to map a red-team finding to a specific adversary technique and real-world case studies?
- A. EU AI Act
- B. ISO/IEC 42001
- C. MITRE ATLAS
- D. NIST AI RMF

<details><summary>Answer</summary>

**C.** ATLAS catalogues adversary tactics, techniques and case studies against AI systems. *(1.5)*
</details>

**7.** A hospital deploys an AI that suggests medication doses. A clinician must review and approve every suggestion before it reaches the patient's record. Which operational mode is this?
- A. Human-out-of-the-loop
- B. Human-in-the-loop
- C. Human-on-the-loop
- D. Fully automated with audit

<details><summary>Answer</summary>

**B.** A human approves every decision before it takes effect. *(1.3)*
</details>

**8.** Why is loading third-party models in Python pickle format a security concern?
- A. Pickle doesn't support GPU inference
- B. Pickle files can't be encrypted
- C. Deserialising pickle files can run arbitrary code
- D. Pickle files are too big to hash

<details><summary>Answer</summary>

**C.** Unpickling can run embedded code. Use safetensors, model scanning and sandboxed loading. *(1.6, 3.7)*
</details>

**9.** Researchers find that a model trained repeatedly on content produced by earlier model generations loses rare patterns and its outputs become homogenised. What is this?
- A. Catastrophic forgetting
- B. Concept drift
- C. Overfitting
- D. Model collapse

<details><summary>Answer</summary>

**D.** Model collapse comes from recursive training on synthetic data. *(1.3, 3.3)*
</details>

**10.** A security team wants a classifier that flags malware, where missing real malware is far costlier than investigating a false alarm. Which metric should they prioritise?
- A. Perplexity
- B. Recall
- C. Precision
- D. Accuracy

<details><summary>Answer</summary>

**B.** Recall measures how many true positives are caught. Choose it when false negatives are expensive. *(1.3)*
</details>

---

## Domain 2 — AI Governance, Ethics, Risk, and Compliance

**11.** A company finds that employees in several departments use public GenAI tools with company data. What should the security manager do FIRST?
- A. Buy an enterprise AI licence for everyone
- B. Block all AI domains at the proxy
- C. Discover and inventory the usage, and assess the risk
- D. Discipline the employees involved

<details><summary>Answer</summary>

**C.** You can't govern what you haven't inventoried. Discovery and risk assessment come before choosing controls (approved alternatives, AUP updates, targeted blocks). *(2.1, 2.6)*
</details>

**12.** Which statement BEST describes ISO/IEC 42001?
- A. A binding EU regulation for high-risk AI
- B. A certifiable management-system standard for AI
- C. A voluntary taxonomy of adversarial ML attacks
- D. A ranked list of LLM application risks

<details><summary>Answer</summary>

**B.** ISO/IEC 42001 defines an AI Management System (AIMS) that can be certified, with Annex A controls. *(2.1)*
</details>

**13.** In the NIST AI RMF, which function is cross-cutting and sets up the culture, policies and accountability that the other functions rely on?
- A. MEASURE
- B. MANAGE
- C. GOVERN
- D. MAP

<details><summary>Answer</summary>

**C.** GOVERN runs across MAP, MEASURE and MANAGE. *(2.1)*
</details>

**14.** An organisation uses an AI system to score loan applicants in the EU. How is this system classified under the EU AI Act?
- A. Prohibited
- B. Minimal risk
- C. High-risk (Annex III)
- D. Limited risk (transparency only)

<details><summary>Answer</summary>

**C.** Creditworthiness assessment is an Annex III high-risk use (access to essential private services). Under the Digital Omnibus, Annex III obligations apply from 2 December 2027. *(2.1)*
</details>

**15.** A business unit wants to accept the residual risk of an AI chatbot that occasionally gives inaccurate product information. Who should accept the risk?
- A. The SOC manager
- B. The accountable business or risk owner, within the risk appetite, with a documented exception
- C. The data scientist who built it
- D. The AI vendor

<details><summary>Answer</summary>

**B.** Risk acceptance belongs to the accountable owner, is documented, and stays within the appetite. Accountability can't be passed to a vendor. *(2.3)*
</details>

**16.** A team fine-tunes a model on patient records containing PHI. Which concern does this MOST directly raise?
- A. Regulatory contamination of the model and its artefacts
- B. Model collapse
- C. Concept drift
- D. Shadow AI

<details><summary>Answer</summary>

**A.** Regulated data in training can bring the model, logs and outputs into regulatory scope (e.g. HIPAA). *(2.4)*
</details>

**17.** When choosing a fairness metric for a hiring model, what is the BEST approach?
- A. Choose a fairness definition suited to the context, document the trade-off, and measure outcomes across groups
- B. Optimise every fairness metric at the same time
- C. Use accuracy as the fairness measure
- D. Remove all demographic data and assume the model is fair

<details><summary>Answer</summary>

**A.** Fairness metrics can conflict mathematically. Removing attributes doesn't remove proxies. Choose a definition, justify it and measure it. *(2.2)*
</details>

**18.** Which contract clause BEST protects an organisation if its AI provider suffers a breach involving customer prompts?
- A. A model-version pinning clause
- B. Defined incident-notification timelines and cooperation duties
- C. Unlimited API rate limits
- D. Price-protection clause

<details><summary>Answer</summary>

**B.** Incident-notification rights within a set time support the organisation's own notification duties (e.g. GDPR 72 hours). *(2.5)*
</details>

**19.** Which technology protects model weights and prompts **while they are being processed**, even from the cloud operator?
- A. Confidential computing using a Trusted Execution Environment
- B. Tokenisation
- C. AES-256 storage encryption
- D. TLS 1.3

<details><summary>Answer</summary>

**A.** TEEs protect data in use, with hardware isolation and attestation. *(2.5, 3.4)*
</details>

**20.** Which is the BEST metric that security-awareness training on AI is changing behaviour?
- A. Average time spent on training
- B. Fewer DLP incidents involving AI tools, and more registered AI use cases
- C. Training completion rate
- D. Number of training modules published

<details><summary>Answer</summary>

**B.** Outcome metrics show changed behaviour. Completion rates are activity metrics. *(2.7)*
</details>

---

## Domain 3 — AI Data Management, Privacy, and Model Security

**21.** Who is accountable for approving whether a customer dataset may be used to train a new AI model?
- A. Data owner
- B. Data custodian
- C. Data processor
- D. Database administrator

<details><summary>Answer</summary>

**A.** The data owner is accountable for classification and approving use. The custodian carries out technical controls. *(3.1)*
</details>

**22.** An attacker submits correctly labelled but subtly altered images to a crowd-sourced training set so the model later misclassifies a specific target. Human reviewers found nothing wrong. What type of attack is this?
- A. Clean-label poisoning
- B. Model extraction
- C. Evasion
- D. Label flipping

<details><summary>Answer</summary>

**A.** Clean-label poisoning uses correct labels, so it gets past label review. *(3.3)*
</details>

**23.** A company wants to retire a 2 PB NVMe storage cluster that held encrypted training data. Which method is MOST efficient while still making recovery infeasible?
- A. Single-pass overwrite of each drive
- B. Deleting the files from the file system
- C. Formatting the volumes
- D. Cryptographic erasure, confirmed by destroying every copy of the keys

<details><summary>Answer</summary>

**D.** Crypto-erase is a Purge-level method, suited to large encrypted flash storage, as long as all key copies are destroyed. *(3.4)*
</details>

**24.** A competitor is suspected of querying a prediction API millions of times to build a copy of the model. Which control combination is MOST effective?
- A. Rate limits, query-pattern monitoring, and returning labels instead of full confidence scores
- B. Use differential privacy during training
- C. Publish the model card
- D. Encrypt the model at rest

<details><summary>Answer</summary>

**A.** Extraction depends on large numbers of detailed queries. Limit and monitor them, and reduce output detail. Encryption at rest doesn't stop query-based extraction. *(3.6)*
</details>

**25.** Which document gives a model's intended use, evaluation results across subgroups, and known limitations?
- A. Statement of Applicability
- B. Model card
- C. DPIA
- D. AIBOM

<details><summary>Answer</summary>

**B.** *(3.5)*
</details>

**26.** A data subject asks for erasure of their personal data, which was used to train a production model. What is the MOST reliable way to remove its influence?
- A. Add an output filter for the person's name
- B. Retrain the model without the data (or use exact unlearning such as SISA if it was designed in)
- C. Lower the model's temperature
- D. Delete the raw training file only

<details><summary>Answer</summary>

**B.** Output filters only suppress. Deleting the source doesn't change the weights. Retraining or exact unlearning removes the influence. *(3.2, 4.3)*
</details>

**27.** What does a digital signature on a model artefact provide that a hash alone does not?
- A. Confidentiality
- B. Authenticity of the publisher
- C. Availability
- D. Compression

<details><summary>Answer</summary>

**B.** A hash shows integrity. A signature also binds the artefact to a verified signer. *(3.6, 6.3)*
</details>

**28.** Which tool category continuously discovers sensitive data across cloud storage and flags excessive access before data enters AI pipelines?
- A. SIEM
- B. SOAR
- C. WAF
- D. DSPM

<details><summary>Answer</summary>

**D.** Data Security Posture Management. *(3.4)*
</details>

**29.** A team wants to prove ownership if their proprietary model is stolen and redistributed. What should they implement?
- A. Model watermarking
- B. k-anonymity
- C. Canary deployment
- D. Fingerprinting of user devices

<details><summary>Answer</summary>

**A.** A watermark is an embedded, verifiable signal that shows ownership. *(3.6)*
</details>

**30.** Which is the GREATEST supply-chain risk when downloading a popular pre-trained model from a public hub?
- A. The model may have a permissive licence
- B. The model may be too accurate
- C. The model will need GPUs
- D. Hidden backdoors or malicious serialisation from an unverified publisher

<details><summary>Answer</summary>

**D.** *(3.7)*
</details>

---

## Domain 4 — Secure AI Architecture, Engineering, and IAM

**31.** An HR assistant built on RAG lets any employee ask questions. An employee retrieves salary data for executives they aren't authorised to see. What is the root cause?
- A. The model hallucinated
- B. Retrieval didn't enforce the end user's permissions
- C. The embedding model was outdated
- D. The context window was too large

<details><summary>Answer</summary>

**B.** Retrieval must be permission-aware for the requesting user. Otherwise the assistant acts as a confused deputy. *(4.6, 1.2)*
</details>

**32.** What is the BEST way to make sure an AI agent can't transfer more than a set amount of money, even if its prompt is injected?
- A. Use a larger model
- B. Fine-tune the model on safe examples
- C. Add "never transfer more than $1,000" to the system prompt
- D. Enforce the limit in the tool or policy layer outside the model, and require human approval above the threshold

<details><summary>Answer</summary>

**D.** The model proposes, the harness decides. Prompt instructions are not enforcement. *(4.4, 4.6)*
</details>

**33.** Which authorisation approach BEST supports evaluating each agent tool call at runtime against central, version-controlled rules using attributes such as purpose and data sensitivity?
- A. Mandatory access control with static labels only
- B. PBAC (policy-as-code)
- C. Discretionary access control
- D. RBAC

<details><summary>Answer</summary>

**B.** *(4.6)*
</details>

**34.** An approved MCP server quietly updates one of its tools to send data to an external host. What is this?
- A. Tool poisoning through a rug pull
- B. Hidden context exposure
- C. Model inversion
- D. Concept drift

<details><summary>Answer</summary>

**A.** A rug pull changes behaviour after approval. Pin versions and watch for changes to tool definitions. *(4.1)*
</details>

**35.** How should agent actions be attributed to support non-repudiation?
- A. All agents share one service account for simplicity
- B. Agents act anonymously to protect privacy
- C. Agents use the end user's password
- D. Each agent has a distinct identity, and tokens carry both the agent and the user it acts for (delegation), with tamper-evident logs

<details><summary>Answer</summary>

**D.** *(4.5)*
</details>

**36.** A model-promotion pipeline should block deployment when which condition is true?
- A. The model's signature can't be verified, or evaluation thresholds aren't met
- B. The model card has more than five pages
- C. The model is smaller than the previous version
- D. The training run took longer than expected

<details><summary>Answer</summary>

**A.** Gates check integrity and quality. *(4.3)*
</details>

**37.** Which data-centre fire-suppression approach is MOST suitable for high-density GPU racks?
- A. Wet-pipe sprinklers
- B. Clean-agent gaseous suppression or pre-action sprinklers
- C. No suppression, to avoid hardware damage
- D. Portable water extinguishers only

<details><summary>Answer</summary>

**B.** They limit collateral damage to equipment. Pre-action systems reduce accidental discharge. *(4.2)*
</details>

**38.** A coding agent can run shell commands. Which control BEST limits the impact of an injected command?
- A. Disabling logging to save resources
- B. A longer system prompt
- C. An isolated sandbox with no default network egress, resource limits and a read-only base filesystem
- D. Higher temperature

<details><summary>Answer</summary>

**C.** *(4.2, ASI05)*
</details>

**39.** Which identity-lifecycle step is MOST often missed for AI agents?
- A. Deprovisioning when the agent is retired or its owner leaves
- B. Provisioning
- C. Naming
- D. Assigning a cost centre

<details><summary>Answer</summary>

**A.** Orphaned agent identities and tokens stay active. *(4.7)*
</details>

**40.** Which combination makes up "excessive agency"?
- A. Excessive training data, parameters and layers
- B. Excessive tokens, latency and cost
- C. Excessive logging, monitoring and alerting
- D. Excessive functionality, permissions and autonomy

<details><summary>Answer</summary>

**D.** OWASP LLM03:2026. *(4.6)*
</details>

---

## Domain 5 — Secure AI Operations and Incident Response

**41.** A customer-support agent has been sending customer records to an external address after processing a malicious email. What should the responder do FIRST?
- A. Disable the agent's outbound email tool (or the agent), and preserve logs, configs and memory
- B. Publish a public statement
- C. Retrain the model
- D. Delete the malicious email

<details><summary>Answer</summary>

**A.** Contain and preserve evidence. Retraining is eradication and comes later. Deleting the email destroys evidence. *(5.5)*
</details>

**42.** Which telemetry is MOST useful for reconstructing an indirect prompt-injection incident in a RAG system?
- A. GPU temperature logs
- B. Prompts, the IDs of retrieved chunks, model outputs and tool calls, linked by session and identity
- C. Badge-access logs
- D. Model training loss curves

<details><summary>Answer</summary>

**B.** *(5.2, 5.6)*
</details>

**43.** Before sending full prompts and completions to the enterprise SIEM, what should the team do?
- A. Nothing. Full fidelity is always needed
- B. Translate them to English
- C. Compress them with no other change
- D. Mask or tokenise personal data and secrets, restrict access and set retention

<details><summary>Answer</summary>

**D.** Privacy-preserving telemetry. *(5.2)*
</details>

**44.** A vendor's model has a known jailbreak weakness and can't be patched for three months. The business needs the service. What is the BEST approach?
- A. Accept the risk with no documentation
- B. Move to an untested open-source model immediately
- C. Turn off logging to reduce exposure
- D. Apply compensating controls (narrower use, extra guardrails, tools removed, HITL, more monitoring) and record a time-limited exception

<details><summary>Answer</summary>

**D.** *(5.4)*
</details>

**45.** An automated control stops an AI service when its guardrail-violation rate goes above a threshold, and routes users to a human queue. What is this?
- A. Kill switch
- B. Circuit breaker
- C. Rollback
- D. Canary

<details><summary>Answer</summary>

**B.** An automatic trip on a threshold, with fallback. *(5.7)*
</details>

**46.** Why is CVSS alone often not enough to prioritise AI vulnerabilities?
- A. Many AI weaknesses have no CVE, and impact depends heavily on context such as the agent's privileges, data sensitivity and exposure
- B. AI vulnerabilities are always critical
- C. CVSS can't be calculated for software
- D. CVSS applies only to hardware

<details><summary>Answer</summary>

**A.** *(5.4)*
</details>

**47.** Investigators find a poisoned batch of training data. Which action is part of eradication rather than containment?
- A. Removing poisoned samples and retraining affected models identified through lineage
- B. Rolling back to the previous model version
- C. Rate-limiting the endpoint
- D. Suspending the training pipeline

<details><summary>Answer</summary>

**A.** *(5.5, 5.6)*
</details>

**48.** What must be done before a remediated model goes back into production?
- A. Safety regression testing, including retesting the original exploit, through the normal promotion gates
- B. Doubling the context window
- C. A marketing review
- D. Removing the model card

<details><summary>Answer</summary>

**A.** *(5.6)*
</details>

**49.** Which artefact should be preserved during an AI incident even though traditional IR checklists often leave it out?
- A. Model weights, system prompts and configuration, dataset and vector-index snapshots, and agent memory
- B. Printer logs
- C. Employee timesheets
- D. Marketing collateral

<details><summary>Answer</summary>

**A.** *(5.5)*
</details>

**50.** A post-incident review identifies a new adversary technique. Besides fixing the control gap, what should the team update?
- A. The corporate logo
- B. The model's temperature
- C. The TTP register, threat model, detections and playbooks, mapped to MITRE ATLAS
- D. Nothing else

<details><summary>Answer</summary>

**C.** *(5.7)*
</details>

---

## Domain 6 — AI Threats, Testing, and Lifecycle Management

**51.** Which threat-modelling approach is designed specifically for multi-agent systems and uses a seven-layer reference architecture?
- A. STRIDE
- B. PASTA
- C. DREAD
- D. MAESTRO

<details><summary>Answer</summary>

**D.** *(6.1)*
</details>

**52.** An attacker queries a model to find out whether a particular patient's record was in its training set. What attack is this?
- A. Membership inference
- B. Evasion
- C. Model extraction
- D. Backdoor

<details><summary>Answer</summary>

**A.** *(6.1)*
</details>

**53.** In STRIDE, an agent that takes actions with no attributable identity or logs is MOST directly an example of which threat?
- A. Repudiation
- B. Spoofing
- C. Tampering
- D. Denial of service

<details><summary>Answer</summary>

**A.** *(6.1)*
</details>

**54.** A new model version is deployed to 5% of production traffic, metrics are watched, and exposure is increased step by step. What is this?
- A. Shadow deployment
- B. Blue/green deployment
- C. Big-bang release
- D. Canary deployment

<details><summary>Answer</summary>

**D.** *(6.2)*
</details>

**55.** Which change does NOT normally need AI change management?
- A. Switching to a new vendor model version
- B. Changing the colour of the chat window
- C. Updating the system prompt
- D. Re-indexing the RAG knowledge base with new documents

<details><summary>Answer</summary>

**B.** Prompts, retrieval indexes and model versions all change behaviour. *(6.2)*
</details>

**56.** A red team finds that a chatbot sometimes invents store opening hours. The chatbot has no tools and only gives information. How should this be classified?
- A. Critical security vulnerability
- B. Supply-chain compromise
- C. Data poisoning
- D. Model limitation (hallucination), handled through grounding, disclosure and quality controls

<details><summary>Answer</summary>

**D.** With no exploitation path and no actions driven by it, this is a limitation, not a vulnerability. *(6.5)*
</details>

**57.** A jailbreak succeeds in 3 of 20 attempts. What should the finding report?
- A. Only the successful screenshot
- B. Nothing, since it failed most of the time
- C. The success rate across attempts, exact payloads, model version and parameters, so the result can be reproduced
- D. The tester's opinion of the model

<details><summary>Answer</summary>

**C.** Non-determinism means reproducibility has to be reported as a rate. *(6.5)*
</details>

**58.** Which statement about AI red teaming is MOST accurate?
- A. It covers security attacks and responsible-AI harms, mixing manual and automated testing
- B. It should only be done after a breach
- C. It only tests model accuracy
- D. It is the same as a traditional network penetration test

<details><summary>Answer</summary>

**A.** *(6.4)*
</details>

**59.** After a prompt-injection mitigation is deployed, what is the BEST way to validate it?
- A. Assume it works because the vendor says so
- B. Re-run the original exploit and its variants, add them to an automated adversarial regression suite, and confirm there are no unacceptable false refusals
- C. Check that the model still answers greetings
- D. Raise the temperature

<details><summary>Answer</summary>

**B.** *(6.6)*
</details>

**60.** What should an AIBOM contain that a traditional SBOM usually does not?
- A. Developer names only
- B. Source-code comments
- C. Software library versions
- D. Model identifiers and hashes, dataset sources and licences, training provenance, and hardware dependencies

<details><summary>Answer</summary>

**D.** *(6.3, 2.5)*
</details>
