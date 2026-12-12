# Domain 4 — Secure AI Architecture, Engineering, and IAM (18%)

[← Domain 3](domain-3-data-privacy-model-security.md) · [README](../README.md) · [Domain 5 →](domain-5-operations-incident-response.md)

Classic security architecture and IAM, applied to RAG, agents, MCP/A2A and ML pipelines. The newest material is **non-human identity** and **agent authorisation**: preventing excessive agency.

---

## 4.1 AI Architecture and Secure Design Principles

### AI-specific security strategies
| Principle | Applied to AI |
|---|---|
| **Zero Trust** | Authenticate and authorise every call (user → app → model → tool → data). Treat all model input and output as untrusted. No implicit trust between agents |
| **Defence in depth** | Input guardrails + model alignment + output validation + least-privilege tools + monitoring + HITL. **No single layer stops prompt injection** |
| **Privacy by design** | Minimise data in prompts, RAG and logs. Redact before sending to the model. Regional processing |
| **Secure defaults** | Tools disabled until needed. No network egress from sandboxes. Logging on. Conservative output rendering (no auto-loading images or links) |
| Also | Least privilege, separation of duties, fail safe/closed, complete mediation, economy of mechanism |

### AI threat modelling across architectural components
Model every trust boundary. Typical components and threats:

| Component | Key threats |
|---|---|
| User interface / API | Direct prompt injection, jailbreaks, abuse, denial of wallet |
| Orchestrator / agent loop | Goal hijack, tool misuse, infinite loops, excessive agency |
| **RAG retrieval** | Indirect injection through documents, retrieval of unauthorised data, poisoning |
| **Vector database** | Cross-tenant leakage, embedding inversion, tampering, weak auth |
| **Inference endpoint** | Extraction, inversion, membership inference, DoS, weight theft |
| Tools / plugins / MCP servers | Tool poisoning, over-broad scopes, injection through tool output, supply chain |
| Memory | Persistent poisoning across sessions |
| Output sinks (browser, shell, SQL, email) | XSS, command/SQL injection, data exfiltration through links or images |
| Training / fine-tuning pipeline | Poisoning, backdoors, credential theft |

Methods: STRIDE, PASTA, **MAESTRO** for agents (6.1). Map threats to MITRE ATLAS techniques.

### Architectural trade-offs
- **Latency vs explainability vs cost.** More guardrail layers and explanation steps add latency and cost. Bigger models cost more and are harder to explain. Self-hosting gives control at a higher operating cost.
- Accuracy vs privacy (DP noise). Capability vs safety (tool access). Context length vs injection surface.
- Document the decision, the reasoning, and who accepted the residual risk.

### Build vs buy (hosted vs self-managed)
| | Hosted API / SaaS model | Self-managed (open weights) |
|---|---|---|
| Control over data | Contract-based. Data leaves your boundary | Full |
| Security responsibility | Shared. Provider secures the model and infrastructure | You secure everything |
| Speed and capability | Fast. Frontier models | Slower. Needs MLOps skills and GPUs |
| Supply-chain risk | Vendor and sub-processors. Silent model updates | Model provenance, serialisation, backdoors |
| Compliance | Depends on vendor attestations and residency | Easier to localise, harder to evidence |

### Secure integration of tools, APIs and plugins (MCP, A2A)
- **Model Context Protocol (MCP)**, introduced by Anthropic in November 2024: an open protocol connecting AI apps (**hosts/clients**) to **servers** that expose **tools, resources and prompts**. Risks: **tool poisoning** (malicious instructions in tool descriptions), **rug pulls** (a server changes a tool's behaviour after it has been approved), malicious or typosquatted servers, **over-scoped tokens**, **confused deputy** and **token passthrough**, injection through tool results, local servers with broad filesystem or shell access.
  Controls: allow-list vetted servers, pin and verify versions, review tool descriptions, **OAuth-based authorisation with audience-bound, least-privilege tokens** (the MCP spec's authorisation model is based on OAuth 2.1), never pass user tokens straight through, sandbox local servers, require user confirmation for sensitive tools, log every tool call.
- **Agent-to-Agent (A2A)** protocol, introduced by Google in April 2025 and now a Linux Foundation project: agents discover each other through **Agent Cards** and exchange tasks and messages over HTTP/JSON-RPC. Risks: agent impersonation, spoofed or tampered messages, over-delegation, cascading failures (OWASP **ASI07** *Insecure Inter-Agent Communication*, **ASI08** *Cascading Failures*).
  Controls: mutual authentication (mTLS, signed tokens), signed Agent Cards, authorisation per delegated task, message integrity, a trust registry, rate and depth limits on delegation.
- General API security still applies: authentication, input validation, rate limiting, schema validation, OWASP API Top 10.

---

## 4.2 Secure AI Infrastructure and Platforms

### Hardening cloud, on-prem and hybrid AI deployments
CIS benchmarks for hosts and Kubernetes · minimal base images · patched GPU drivers and CUDA/ML frameworks · private endpoints, no public model or notebook endpoints · locked-down notebooks (Jupyter is a common way in) · IMDSv2 and metadata-service protection · secrets in vaults · logging enabled · infrastructure-as-code with policy checks.

### Isolation and sandboxing for training and inference
- **Separate accounts or projects and networks** for training, fine-tuning, evaluation and production inference.
- **Sandboxed code execution** for agents (containers with seccomp/AppArmor, gVisor, microVMs, ephemeral environments, **no default egress**, read-only filesystems, resource limits).
- Per-tenant isolation of models, adapters, caches (e.g. **KV-cache and prompt-cache isolation**) and vector namespaces.

### Availability controls against resource exhaustion
Rate limiting, **compute throttling**, token quotas, max context and output size, loop and recursion limits for agents, request timeouts, autoscaling **with budget caps**, queueing and load shedding, and cost anomaly alerts. Threats include **sponge examples** (inputs crafted to maximise compute) and **denial of wallet**.

### Isolated accelerator capacity
- **Dedicated GPUs or hosts** for sensitive workloads, or **hardware partitioning** (e.g. NVIDIA Multi-Instance GPU, MIG) instead of time-sliced sharing.
- Clear GPU memory between jobs. **Reserved capacity** so critical AI services can't be starved by other workloads (an availability concern).
- Confidential-computing-capable GPUs for protecting data in use.

### Physical and environmental security
CISSP fundamentals, sized for AI's **very high rack power density**:
- **Power:** redundant feeds, UPS, generators, PDUs sized for GPU racks.
- **Cooling:** high heat loads → hot/cold aisle containment, often **liquid or direct-to-chip cooling**. Monitor temperature and humidity.
- **Rack security:** locked cabinets, cages, tamper detection, CCTV, access logs, mantraps, visitor escort.
- **Fire suppression:** detection (smoke/VESDA), **clean-agent gaseous** systems (e.g. FM-200/HFC-227ea, the fluoroketone FK-5-1-12 — 3M stopped making its Novec 1230 brand by the end of 2025, though other makers supply the same agent — or inert gases such as IG-541) or **pre-action** sprinklers to limit water damage.
- Siting, flood and seismic risk, supply-chain security of the hardware.

---

## 4.3 Secure Data and Model Deployment Pipelines (MLOps/LLMOps)

### Secure CI/CD and model deployment
- Source control with branch protection and signed commits for code, **prompts, configs and evaluation suites**.
- **Pipeline identity:** workload identity federation (OIDC), short-lived credentials, least privilege per stage, no long-lived secrets in CI.
- Reproducible builds. **Signed artefacts** (container images and model files). SBOM and AIBOM generated per build. Dependency and SCA scanning. **Model scanning** (e.g. unsafe pickle opcodes).
- **Containerisation:** minimal images, non-root, image signing, admission control that only admits signed images and models from the approved registry.

### Integrity and confidentiality for data ingestion and transformation
Authenticated sources, TLS, schema and statistical validation, hashing at ingest, quarantine zones, access control on transformation jobs, encryption, DLP and PII scanning before data enters training sets.

### Lineage tracking for fine-tuning
Record: base model and hash → fine-tuning dataset version(s) → hyperparameters → adapter or weights output → evaluation results → approver. This lets you answer "which models are affected?" when a dataset turns out to be poisoned or contains data that must be erased.

### Validation checkpoints and pipeline gating
Automated **gates** that block promotion unless criteria are met: unit tests · data validation · **evaluation thresholds** (accuracy, bias metrics, safety and jailbreak benchmarks, groundedness) · security scans · signature verification · **human sign-off** for high-risk models. Promotion path: dev → staging → canary → production (6.2).

### Data unlearning capabilities
- **Machine unlearning:** removing the influence of specific training data from a trained model without retraining from scratch. **Exact** methods (e.g. **SISA**: train on sharded data so only the affected shard is retrained) or **approximate** methods (gradient-based forgetting).
- Why it matters: right to erasure, removing poisoned or copyrighted data, incident eradication (5.6, 5.7).
- Design for it: keep lineage, shard the data, keep RAG data out of the weights (RAG content is easy to delete), avoid putting personal data into training.

---

## 4.4 AI Guardrails and Controls

### Input/output handling
- **Prompt sanitisation:** normalise encodings, strip hidden or invisible characters, length limits, injection classifiers.
- **Content filtering:** toxicity, denied topics, PII and secrets, malicious URLs.
- **Context boundary validation:** clearly separate system instructions, user input and **untrusted retrieved or tool content** (spotlighting, delimiters, structured messages). Check that retrieved content comes from authorised sources for this user. Never let untrusted content set tool parameters without validation.
- **Output handling:** treat model output as **untrusted user input** for every downstream sink → context-aware encoding, parameterised queries, no `eval`, URL and markdown allow-lists, schema validation.

### Architectural guardrails for autonomous behaviour (harness, orchestration)
- An **agent harness** is the deterministic code around the model that **enforces policy outside the model**: tool allow-lists, parameter validation, step and budget limits, approval gates, sandboxing, kill switch.
- **Orchestration controls:** planner/executor separation, policy engines that evaluate each proposed action, a "dual-LLM" or quarantine pattern (a privileged model never sees untrusted content; a quarantined model processes it without tool access).
- Principle: **the model proposes, the harness decides.** Security decisions must not depend on the model following instructions.

### Functional, performance and load testing
Functional (does it do the task, including refusing out-of-scope requests) · performance (latency, throughput, tokens per second) · **load** (expected peak, rate-limit behaviour, cost under load).

### Stress testing and exception handling validation
Push the system beyond its limits: oversized inputs, malformed tool responses, provider timeouts, rate-limit errors, adversarial prompts at volume. Check that it **fails safely** (fails closed on high-risk actions, degrades gracefully, raises clear errors without leaking stack traces, prompts or secrets) and that exceptions are logged.

---

## 4.5 AI Identification and Authentication Strategies

### Human vs non-human identities
**Non-human identities (NHIs):** service accounts, workloads, API keys, CI/CD pipelines, **AI agents**, tools and MCP servers. They now far outnumber human identities. Every agent should have **its own distinct identity**, not a shared service account and not the user's raw credentials.

### Identity architectures for non-repudiation and verified accountability
- Every action must trace back to **both the agent identity and the human (or system) on whose behalf it acted**: a delegation chain.
- Use **OAuth 2.0 Token Exchange (RFC 8693)** or on-behalf-of flows so tokens carry the actor and subject. Signed requests. Tamper-evident audit logs. Unique, non-shared credentials.
- Non-repudiation needs strong authentication, integrity-protected logs, and signatures where it matters legally.

### M2M authentication and API tokens
OAuth 2.0 **client credentials**, **mTLS**, workload identity (e.g. SPIFFE/SPIRE, cloud workload identity federation), signed JWTs with short expiry and audience restriction, scoped API keys (rotated and vaulted), **proof-of-possession** tokens to stop replay.

### Federation, MFA and SSO
- Users of AI apps: **SSO** (SAML/OIDC) through the enterprise IdP, **MFA** (phishing-resistant FIDO2 for admins and high-risk tools), conditional access.
- Federation lets an agent working across organisations present trusted, scoped identities. Avoid static long-lived keys.

### Secrets and key management for AI platforms
Provider API keys, vector DB credentials, tool tokens and signing keys go in **vaults** with automated rotation. **Never place secrets in prompts or context** (they can leak through injection or Hidden Context Exposure). Scan code and notebooks for secrets. Agents receive just-in-time, scoped, short-lived credentials from a broker.

---

## 4.6 AI Authorisation and Access Controls

### Least privilege and separation of duties across models and agents
- Each agent gets **only the tools and data scopes its task needs**: read-only by default, write only where justified.
- **Separation of duties:** the agent (or person) that proposes a high-impact action is not the one that approves it. Separate the model builder from the model approver, and the data labeller from the dataset approver.

### Authorisation methods and JIT access
| Model | Decision based on | AI use |
|---|---|---|
| **RBAC** | Role | Coarse access to AI platforms and registries |
| **ABAC** | Attributes of subject, resource, action, environment | Purpose, data sensitivity, agent risk tier, time, location |
| **PBAC** | Central **policies** (policy-as-code, e.g. OPA/Rego, Cedar) evaluated at runtime | Per-tool-call decisions for agents. Consistent enforcement across services |
| **JIT** | Access granted only for the duration of a task, then revoked | Short-lived elevated tool scopes, with approval |

**Retrieval must enforce the *end user's* permissions**, not the agent's broader service permissions. Otherwise the agent becomes a **confused deputy**.

### Execution boundaries and API scope limits
Allow-listed tools and endpoints · narrow OAuth scopes · parameter constraints (e.g. maximum transfer amount, approved recipients only) · sandbox boundaries · egress allow-lists · per-session budgets (tokens, calls, cost) · time-boxed sessions.

### Preventing excessive agency, over-delegation and lateral movement
**Excessive agency** (OWASP **LLM03:2026**, previously LLM06:2025) comes from **excessive functionality** (more tools than needed), **excessive permissions** (tools with broad rights) and **excessive autonomy** (no human check on high-impact actions).
Controls:
- Minimise tools. Use narrow, purpose-built tools instead of "run any shell command".
- Least-privilege tokens scoped **to the user's context**.
- **Human approval** for irreversible or high-impact actions.
- Limits on **delegation depth** and re-delegation in multi-agent systems. Agents must not pass their own credentials on.
- Segment networks and identities so a compromised agent can't **move laterally**. Monitor for unusual tool sequences (5.3).
- Related agentic risks: **ASI02** *Tool Misuse & Exploitation*, **ASI03** *Identity & Privilege Abuse*.

---

## 4.7 Identity Lifecycle and Auditing

### AI identity inventories
A register of all human and **non-human** identities that touch AI: agents, service accounts, API keys, MCP servers and tool credentials, with **owner**, purpose, privileges, credential type, creation date and expiry. Orphaned agent identities are a common gap.

### Provisioning and deprovisioning
Joiner-Mover-Leaver for agents as well as people: provision through an approved workflow with an owner. Re-scope when the agent's purpose changes. **Deprovision** (revoke tokens and keys, remove tool grants, delete memory where needed) when the agent is retired or its owner leaves. Deprovisioning is the step most often forgotten.

### Periodic access reviews and ISPM
- Owners regularly **recertify** agent and tool permissions (match the frequency to the risk). Remove unused privileges.
- **Identity Security Posture Management (ISPM):** continuous discovery of identity misconfigurations: over-privileged NHIs, stale keys, MFA gaps, shadow admin rights, long-lived tokens.

### Auditing AI resource use
**Token accounting** (usage per user, agent and app for cost allocation and abuse detection) · rate-limit hits · **session time-outs** · tool-call counts · spend against budget. Use them as evidence that controls are working, and to spot compromised keys (sudden spikes).

---

## Exam traps — Domain 4

- **The model proposes, the harness decides.** Enforce security outside the model.
- Retrieval must use the **end user's** permissions → prevents confused-deputy data leaks.
- **Excessive agency = functionality + permissions + autonomy.** It is LLM03 in the 2026 list (LLM06 in 2025).
- Every agent needs its **own identity**. No shared keys. **No secrets in prompts.**
- **PBAC / policy-as-code** fits per-action agent authorisation. RBAC alone is too coarse.
- Output must be encoded **for its sink**. LLM output is untrusted input.
- **MCP risks:** tool poisoning, rug pull, token passthrough. **A2A risks:** impersonation, message spoofing, cascading failures.
- Physical: **clean-agent gas or pre-action** suppression protects expensive hardware better than wet-pipe sprinklers.
- **Deprovisioning agents** is the identity-lifecycle step people forget.

## Recall checklist
- [ ] Threat-model a RAG + agent architecture with at least eight components
- [ ] Explain MCP's host/client/server roles and five MCP-specific risks
- [ ] Explain token exchange / on-behalf-of and why it supports non-repudiation
- [ ] Compare RBAC, ABAC, PBAC and JIT, with an agent example for each
- [ ] List the pipeline gates a model passes before production
- [ ] Explain SISA and why unlearning matters
- [ ] Give the three causes of excessive agency and a control for each
- [ ] Describe ISPM and token accounting
