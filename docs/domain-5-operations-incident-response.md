# Domain 5 — Secure AI Operations and Incident Response (19%)

[← Domain 4](domain-4-architecture-engineering-iam.md) · [README](../README.md) · [Domain 6 →](domain-6-threats-testing-lifecycle.md)

Joint-heaviest domain. If you know SOC and IR work, the structure will be familiar. What's new is **what to log for AI, AI-specific triage categories, AI containment actions (rollback, kill switch, tool disablement), and evidence such as weights and dataset snapshots.**

Incident lifecycle reference: **NIST SP 800-61 Rev. 3** (April 2025) aligns IR with the CSF 2.0 functions. The classic phases are still useful: *Preparation → Detection & Analysis → Containment, Eradication & Recovery → Post-Incident Activity.*

---

## 5.1 AI SecOps Foundations and Operational Readiness

### Core principles in AI operations
- **Least privilege** for operators, pipelines and agents. Production model access is restricted and logged.
- **Separation of duties:** the person who deploys a model is not the one who approves it. The person who changes guardrail config is not the one who reviews it. Break-glass access is monitored.

### AI operational roles
| Role | Owns |
|---|---|
| **Model owner** | Model performance, risk acceptance, go/no-go and rollback decisions |
| **Data owner** | Data used for training and RAG, access approval, quality |
| **MLOps / LLMOps engineer** | Pipelines, deployment, monitoring infrastructure |
| **AI security / SecOps** | Detection, triage, response, guardrail tuning |
| **Data scientist** | Model analysis, retraining, root-cause analysis of model behaviour |
| **Legal / privacy / compliance** | Notification duties, regulatory reporting |

### Release requirements
Production readiness criteria agreed before go-live, e.g.:
- **Human-override baselines:** a working override or stop mechanism, the expected override rate, and who may use it.
- **Reject-rate thresholds:** acceptable guardrail block or refusal rate. Too high = poor usability; a sudden change = drift or attack.
- Evaluation scores, red-team sign-off, monitoring and alerting in place, rollback tested, runbooks written.

### Playbooks, runbooks and tabletop exercises
- **Playbook:** decision-level response for a scenario (who, when, which escalation). **Runbook:** step-by-step technical procedure (e.g. "roll back model in registry X").
- AI scenarios to prepare: **data poisoning discovered**, **model tampering / unsigned model in production**, prompt-injection data exfiltration, rogue agent action, model theft, vendor model compromise or outage, deepfake fraud.
- **Tabletop exercises** test these with SecOps, MLOps, data science, legal and communications together.

### Configuration management and drift tracking
Treat prompts, system instructions, guardrail rules, retrieval settings, tool grants and model versions as **configuration items** under version control and change management. Watch for **automated model updates** (vendor auto-upgrades, scheduled retraining) and **configuration drift** away from the approved baseline. Alert on unapproved changes.

---

## 5.2 Monitoring, Logging and AI Security Telemetry

### AI telemetry data
| Telemetry | Why |
|---|---|
| **Prompts** (user, system version, retrieved context IDs) | Detect injection and jailbreak attempts, reconstruct incidents |
| **Completions / outputs** | Detect leakage, harmful output, exfiltration links |
| **Embeddings / retrieval events** (which chunks for which user) | Detect unauthorised retrieval and poisoning |
| **Tool calls** (tool, parameters, result, identity, approval) | Detect agent misuse and excessive agency |
| **API traffic** (identity, rate, tokens, latency, errors) | Detect extraction, DoS, key compromise |
| Guardrail decisions, model version, config hash | Correlate behaviour with changes |

### Event correlation across SIEM, SOAR and threat intel
Send AI telemetry to the **SIEM** with consistent identity fields (user, agent, session) so it can be correlated with IdP, EDR, network and DLP events. **SOAR** automates response (e.g. revoke an API key, disable a tool, raise the rate limit). Bring in AI **threat intelligence** (new jailbreak techniques, malicious MCP servers, poisoned models on hubs, ATLAS case studies).

### Log integrity and evidence documentation
Append-only or WORM storage, hashing and chaining, time synchronisation, access control on logs, retention per policy and legal-hold capability. Logs may become **evidence**, so preserve chain of custody (5.5).

### Privacy-preserving telemetry masking
Prompts and outputs often contain personal and sensitive data. **Mask, tokenise or redact** PII and secrets before storage or SIEM forwarding. Restrict who can see raw prompts. Set retention limits. Weigh investigation needs against privacy law (data minimisation).

### Real-time monitoring
Behaviour (refusal and guardrail rates, toxicity), **performance drift** (accuracy, latency), cost and token spikes, **agent actions** (unusual tools, sequences, destinations, volume), retrieval of sensitive documents, outbound URLs in outputs.

---

## 5.3 Detecting Runtime Threats, Misuse and Compromises

### Runtime threat detection points
- **Inputs and prompts:** injection or jailbreak classifiers, encoding tricks, repeated near-duplicate probing.
- **Retrieval chains:** documents containing instruction-like text, retrieval of documents above the user's clearance, newly added documents that suddenly dominate results (poisoning).
- **Outputs:** secrets or PII, markdown images or links carrying data, policy violations.
- **Resource consumption:** token spikes, long-running agent loops, high-cost queries (denial of wallet, sponge inputs).

### AI access and agency misuse
Unauthorised or unknown identities calling models · **over-privileged agents** using permissions they've never used before · agents acting outside business hours or their normal scope · human users using AI to get round access controls.

### Secret exposure and tool-execution anomalies
Secrets appearing in prompts, outputs or logs · tools called with unusual parameters (new recipients, large transfers, shell commands, unusual egress) · tool errors suggesting probing · new or changed MCP servers or tool descriptions (rug pull).

### AI asset and lifecycle integrity
Monitor integrity of **data, knowledge bases, models and deployment pipelines**: hash and signature verification failures, unexpected registry changes, unapproved model versions in production, changes to vector indexes outside the ingestion pipeline, CI/CD anomalies.

### AI-driven security operations
- **UEBA:** ML baselines of user and entity (including agent) behaviour to flag anomalies.
- **Automated alert triage:** LLMs summarise, enrich, de-duplicate and prioritise alerts.
- **Threat hunting:** AI-assisted hypothesis generation, natural-language queries over logs.
- Caveats: adversaries can **evade or poison** security models. LLM verdicts can be wrong or injected (e.g. malicious content inside an alert payload). Keep a human in the loop for consequential response actions, and give SOC agents least privilege.

---

## 5.4 Managing AI Vulnerabilities and Asset Posture

### Model vulnerability and exposure registers
A register of known weaknesses per model and AI system: jailbreak susceptibility, known prompt-injection paths, bias findings, framework CVEs, exposed endpoints, with owner, severity, status and compensating controls. Model behaviour issues often **have no CVE**, so you need your own register. Public sources such as the AI Vulnerability Database (AVID) and ATLAS case studies feed it.

### Context and consequence prioritisation
Generic CVSS scores don't capture AI context well. Prioritise by **exposure** (internet-facing?), **data sensitivity**, **agency and autonomy** (can it act?), **blast radius**, **exploitability** (public technique?), and **business impact**. The same jailbreak matters far more in an agent with payment tools than in an internal FAQ bot.

### Patch management for AI pipelines, dependencies and open-source components
Patch ML frameworks, inference servers, GPU drivers, orchestration libraries, vector DBs and MCP servers. **Updating a model is a change too**: re-evaluate before promoting. Pin versions. Watch advisories. SCA plus AIBOM to know what you run.

### Compensating controls for legacy models
When a vulnerable model can't be patched or retrained quickly: **strict usage restrictions** (internal only, read-only, smaller user group), extra guardrails, removed tools, HITL, stronger monitoring, rate limits, network isolation, and a **documented exception** with an expiry date and a plan to retire or replace it.

### Continuous security reviews and posture metrics
Metrics: % of models in the inventory with an owner and model card · % of models signed and in the approved registry · open high-severity AI findings and their age · time to remediate · guardrail coverage · red-team coverage · number of shadow-AI detections · % of agents with least-privilege review completed.

---

## 5.5 Responding to and Containing AI Security Incidents

### AI-specific triage taxonomy
| Category | Typical indicators |
|---|---|
| **Prompt injection** (direct/indirect) | Instruction-like content in inputs or retrieved docs. The model performs unintended actions |
| **Jailbreaking** | Harmful or prohibited outputs. Known jailbreak patterns |
| **Data poisoning** | Sudden behaviour change after a data or index update. Trigger-specific misbehaviour |
| **Model theft / extraction** | High-volume systematic queries. Weights accessed or exfiltrated |
| **Sensitive data disclosure** | PII, secrets or system prompts in outputs |
| **Agent misuse / rogue agent** | Unauthorised tool calls, privilege use, lateral movement |
| **Supply-chain compromise** | Malicious model, dataset, library or MCP server |
| **Availability / cost attack** | Token or compute spikes, denial of wallet |

Classify **severity** by data affected, actions taken, number of users, regulatory impact.

### Multi-disciplinary escalation paths
AI incidents need **SecOps + MLOps + data science + legal + privacy/compliance** (plus communications and the business owner, and the vendor if the model is third-party). Define in advance who is paged, who can authorise a rollback or shutdown, and who decides on **regulatory notification** (e.g. GDPR 72 hours; serious-incident reporting for high-risk AI under the EU AI Act).

### AI-specific containment actions
- **Model rollback** to the last known-good version (and prompt, config and index).
- **Endpoint isolation:** take the endpoint offline or restrict it to internal users.
- **Rate limiting / blocking** of offending identities, keys or IPs.
- **Disable specific tools** or reduce agent permissions. Revoke tokens.
- **Quarantine** poisoned documents or index segments. Freeze ingestion.
- Turn on stricter guardrail modes.
- Choose containment that **stops the harm without destroying evidence**.

### Pipeline suspension and agent termination
- **Suspend** training, fine-tuning and ingestion pipelines to stop poisoned data spreading or a compromised model being promoted.
- **Terminate agents** (kill switch): stop running loops, cancel queued tasks, revoke credentials, and snapshot state and memory **before** termination where possible.

### Preserving investigative artefacts
Capture **before** you change anything: **model states and weights** (with hashes), **configurations** (system prompts, guardrail rules, tool grants), **dataset and vector-index snapshots**, prompts, outputs and tool-call logs, agent memory, pipeline logs, container images. Hash everything. Keep chain of custody and legal hold.

---

## 5.6 Investigating, Eradicating and Forensics on AI Incidents

### Attack kill-chain reconstruction
Rebuild the sequence, e.g. for **data poisoning**: source compromise → ingestion → training run → model promotion → triggered behaviour. Or for **untrusted tool output**: attacker plants content → agent retrieves it → injected instruction → tool call → exfiltration. Map each step to **MITRE ATLAS** tactics and techniques.

### Root cause analysis, forensics and timeline
Correlate prompts, retrieval, tool and identity logs with a synchronised timeline. Compare model versions (diff evaluation results, check backdoor triggers). Diff datasets and indexes against signed baselines. Find the **root cause** (e.g. missing permission-aware retrieval, an unsigned model accepted by the pipeline), not just the symptom.

### Threat actor attribution
Use infrastructure indicators, TTP overlap with known actors (ATLAS case studies, threat intel), and the timing and objectives (financial, espionage, hacktivism, insider). Attribution is often low-confidence. Don't let it delay containment.

### Threat eradication
- **Data sanitisation:** remove poisoned samples or documents. Rebuild indexes from clean, verified sources.
- **Model retraining** from clean data (or **unlearning**). Retrain fine-tunes and adapters derived from tainted data (use lineage).
- **Patch vulnerabilities:** fix the trust-boundary flaw (permission-aware retrieval, output encoding, tool scoping), update libraries, rotate exposed secrets.
- Remove malicious models, packages and MCP servers. Close persistence (poisoned agent memory).

### Safety regression testing before production reintroduction
Before bringing the system back: re-run evaluation suites, **red-team tests specific to the incident** (does the exploit still work?), bias and safety benchmarks, and verify signatures. Approval goes through the normal gates (4.3), with the model owner's sign-off.

---

## 5.7 Recovery, Business Continuity and Post-Incident Reviews

### Recovery strategies
- **Trusted model rollback** to a signed, known-good version.
- **Clean checkpoint restoration** from training checkpoints before the compromise.
- **Vector-store recovery:** restore from a verified snapshot, or re-embed from verified source documents.
- Rotate credentials. Re-enable tools step by step. Increase monitoring after recovery.

### AI circuit breakers and kill switches
- **Circuit breaker:** **automatic** trip when thresholds are crossed (error rate, guardrail violations, spend, abnormal action volume) → stop calls, fall back, or route to humans.
- **Kill switch:** a **manual** (or automated) way to stop a model or agent completely, kept independent of the AI system itself. The EU AI Act's human-oversight requirements include the ability to stop a high-risk system.
- Test both regularly.

### BC/DR plans and critical AI dependency mapping
- Map dependencies: model providers, GPU capacity, vector DBs, embedding models, MCP servers, data pipelines, identity providers.
- Set **RTO / RPO / MTD** for AI services. Plan for **provider outages or deprecation** (secondary provider or model, self-hosted fallback, manual process).
- Back up models, configs, prompts, indexes and datasets, and **test restores**.

### Post-incident reviews and lessons learned
Blameless review: timeline, root cause, what worked and what didn't, control gaps, and action items with owners. Update threat models, guardrails, playbooks, training and risk register. **Update the TTP register** (internal tracking of observed adversary techniques, mapped to ATLAS) and share intel where appropriate.

### Secure decommissioning and remediation
- **Model termination:** remove from serving and the registry, revoke all identities and credentials, delete or archive weights per policy, remove agent memory.
- **Machine unlearning** where the model must remain but specific data must go.
- Sanitise storage (crypto-erase, NIST SP 800-88), including caches, logs, vector stores and vendor-held copies (get deletion attestations).
- Update the inventory and AIBOM. Keep records required for audit or legal hold.

---

## Exam traps — Domain 5

- **Contain and preserve evidence before you eradicate.** Retraining is eradication, not the first step.
- Snapshot **weights, configs, datasets, indexes and agent memory before** termination or rollback.
- **Circuit breaker = automatic** threshold trip. **Kill switch = stop everything**, often manual.
- Prompts and outputs are **personal data** too → mask in telemetry.
- AI behaviour flaws usually **have no CVE** → keep your own model vulnerability register.
- Prioritise by **context and consequence** (agency, data, exposure), not CVSS alone.
- AI incidents need **legal and privacy** in the escalation path from the start.
- Before reintroducing a model, run **safety regression testing**.

## Recall checklist
- [ ] List six types of AI telemetry and the threat each helps detect
- [ ] Write a one-page playbook for indirect prompt injection with data exfiltration
- [ ] List five AI-specific containment actions
- [ ] List the artefacts to preserve in an AI incident
- [ ] Explain the eradication steps for data poisoning
- [ ] Give the difference between a circuit breaker and a kill switch
- [ ] Map an AI service's critical dependencies and give a fallback for each
- [ ] Describe secure decommissioning of a model and agent
