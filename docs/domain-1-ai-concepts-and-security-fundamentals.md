# Domain 1 — AI Concepts and Security Fundamentals (10%)

[← Back to README](../README.md) · Next: [Domain 2 →](domain-2-governance-ethics-risk-compliance.md)

This domain is the vocabulary for the other five. It carries the least weight, but if a term here is fuzzy, later scenario questions become guesswork. Aim to **define, tell apart, and pick the control** for each term below.

---

## 1.1 Core AI and Machine Learning Foundations

### AI types, evolution and the wider ecosystem
| Concept | What to know |
|---|---|
| **Narrow (weak) AI** | Built for a specific task (spam filter, image classifier, LLM chatbot). Every AI in production today is narrow AI. |
| **General AI (AGI)** | Hypothetical human-level ability across tasks. Not yet achieved. Matters for governance debates, not for controls. |
| **Symbolic / rule-based AI** | Expert systems that apply hand-written rules. Easy to explain, brittle. |
| **Machine learning (ML)** | The system learns patterns from data instead of following explicit rules. |
| **Deep learning (DL)** | ML that uses multi-layer neural networks. |
| **Generative AI (GenAI)** | Models that *produce* new content (text, images, code, audio). |
| **Discriminative / predictive AI** | Models that *classify or predict* (fraud score, object detection). NIST AI 100-2 calls this "PredAI". |

**Ecosystem:** foundation-model providers, model hubs (e.g. Hugging Face), cloud AI platforms, orchestration frameworks, vector databases, data labellers, API consumers, agents and tools. Every link is part of the supply chain (see 2.5, 3.7 and 6.3).

### ML paradigms
| Paradigm | Learns from | Typical use | Security angle |
|---|---|---|---|
| **Supervised** | Labelled examples (input → known output) | Classification, regression | Label-flipping attacks. Labelling pipeline integrity |
| **Unsupervised** | Unlabelled data. Finds structure | Clustering, anomaly detection, dimensionality reduction | Attackers can shape what counts as "normal" |
| **Semi-supervised** | A few labels plus many unlabelled examples | Labels are expensive | Poisoning the unlabelled pool |
| **Self-supervised** | Labels come from the data itself (predict the next token) | LLM pre-training | Web-scale data is hard to vet |
| **Reinforcement learning (RL)** | Rewards and penalties from an environment | Robotics, games, **RLHF** to align LLMs | Reward hacking. Poisoned human feedback |

**RLHF** (reinforcement learning from human feedback): human preference ratings train a reward model, which then fine-tunes the LLM. It is the main source of "safety alignment", and it is exactly what jailbreaks try to get round.

### Deep learning and evolutionary computation
- **Deep learning:** stacked layers learn more abstract features layer by layer. Training uses **backpropagation** and **gradient descent** to minimise a **loss function**. Gradients matter for security: many evasion attacks (e.g. FGSM, PGD) use the model's gradients to craft adversarial inputs.
- **Evolutionary computation:** optimisation inspired by natural selection. **Genetic algorithms** keep a population of candidate solutions, score them with a **fitness function**, and apply **selection, crossover and mutation**. It needs no gradients, so it is also used for *black-box* attacks: for example, evolving adversarial prompts or inputs using only the model's responses.

### Neural networks
| Architecture | Built for | Key idea |
|---|---|---|
| **Feed-forward / MLP** | Tabular data, simple tasks | Fully connected layers |
| **CNN** (convolutional) | Images, spatial data | Convolution filters detect local features. Pooling. Adversarial image patches target CNNs |
| **RNN** (recurrent) / LSTM / GRU | Sequences, time series | Hidden state carries memory between steps. Vanishing gradients. LSTM and GRU reduce the problem |
| **Transformer** | Language, now multimodal | **Self-attention** weighs every token against every other token in parallel. Introduced in *Attention Is All You Need* (2017). The basis of LLMs |
| **Diffusion models** | Images, audio | Learn to reverse a noising process |
| **GANs** | Synthetic media | A generator and a discriminator compete. Used for deepfakes |

### AI hardware
- **GPU:** massively parallel processors used for training and inference.
- **TPU:** Google's custom chip (ASIC) for tensor operations.
- **NPU / AI accelerators:** dedicated inference chips, often on-device.
- **Memory:** GPU memory (HBM/VRAM) limits model size and context length. **Memory bandwidth** is often the bottleneck for inference.
- **Security relevance:** expensive, scarce compute makes resource exhaustion a real **availability and cost** attack (see 4.2 and 6.1). Multi-tenant GPUs raise **isolation** concerns: data left in GPU memory can leak between workloads (e.g. the *LeftoverLocals* GPU local-memory leak disclosed in January 2024). Weights loaded into GPU memory are a confidentiality asset.

---

## 1.2 Generative AI (GenAI) and Modern Architectures

### GenAI, language and multimodal models
- **LLM:** a transformer trained to predict the next token on huge text corpora, then usually instruction-tuned and aligned (RLHF/RLAIF).
- **Multimodal models** take in and/or produce several types of data (text, images, audio, video). **Every extra modality is an extra injection channel**: instructions can be hidden in images or audio (cross-modal prompt injection).
- **Foundation model:** a large pre-trained model that is adapted for many downstream tasks.

### Prompt engineering concepts
- **System prompt** (developer instructions), **user prompt**, **context** (retrieved documents, tool results, memory).
- Techniques: zero-shot, few-shot, chain-of-thought, role prompting, structured output (e.g. a JSON schema).
- **Security point:** a system prompt is **not a security boundary**. The model cannot reliably tell instructions apart from data, because everything is tokens in one context window. Never put secrets or authorisation logic in prompts (OWASP LLM08:2026 *Hidden Context Exposure*).

### Retrieval-Augmented Generation (RAG)
Pipeline: **ingest documents → chunk → embed → store in a vector DB → at query time, embed the query → retrieve the top-k similar chunks → add them to the prompt → generate.**

| Benefit | Risk |
|---|---|
| Grounds answers in current, organisation-specific data. Reduces hallucination | **Indirect prompt injection** through poisoned documents |
| No retraining needed to update knowledge | **Access-control bypass**: users retrieve chunks they aren't authorised to see unless retrieval is **permission-aware** |
| Can cite sources | **Knowledge-base poisoning**. **Embedding inversion**. Cross-tenant leakage |

### Fine-tuning (LoRA, PEFT)
- **Full fine-tuning:** updates all weights. Expensive.
- **PEFT (Parameter-Efficient Fine-Tuning):** the umbrella term for methods that train only a small number of parameters (adapters, prefix/prompt tuning, LoRA).
- **LoRA (Low-Rank Adaptation):** freezes the base weights and trains small low-rank matrices added to certain layers. **QLoRA** does the same on a quantised base model.
- **Security:** fine-tuning, even on a small set of harmful examples, can **wear away safety alignment**. Adapters are artefacts in their own right and can be backdoored. Track **lineage** for fine-tunes (4.3). Fine-tuning data may contain regulated data and pull the model into regulatory scope (2.4).

### Autonomous systems, agents and Agentic AI
- **Agent:** an LLM plus **tools** (APIs, code execution, browsing) plus **planning** (breaks a goal into steps) plus **memory**, running in a loop with some autonomy.
- **Agent-to-agent (A2A):** agents delegate tasks to other agents. Google's A2A protocol uses "Agent Cards" to advertise capabilities.
- **Session persistence and memory:** short-term (context window), long-term (vector store or database). Memory creates **persistence for attackers**: one injected instruction can affect future sessions (OWASP ASI06 *Memory & Context Poisoning*).
- **Key risks:** excessive agency, tool misuse, privilege abuse, goal hijack, cascading failures across agents. See 4.6 and the Agentic Top 10 in [Appendix A](appendix-a-framework-quick-reference.md).

### NLP building blocks
Tokenisation, stemming and lemmatisation, part-of-speech tagging, named-entity recognition (**NER**: used for PII detection in DLP and guardrails), sentiment analysis, classification. Classic NLP models often power the **guardrail classifiers** that sit around LLMs.

### Embeddings and context windows
- **Embedding:** a dense numeric vector that represents meaning. Similar meanings sit close together (measured with cosine similarity).
- **Embeddings are not anonymised data.** Embedding-inversion research has shown that text can be largely reconstructed from its embeddings. Protect vector stores like the source data.
- **Context window:** the maximum number of tokens the model attends to at once (prompt plus retrieved context plus output). Long contexts make **instruction burial** easier and cost more. Models can also miss information in the middle of long contexts.

### Token management
- **Tokens** are the unit of input, output and billing. Inputs are typically split with sub-word tokenisers such as BPE.
- Controls: max-token limits per request and per user, quotas, cost budgets, truncation policies.
- Threats: **token exhaustion / denial-of-wallet** (OWASP LLM06:2026 *Unbounded Consumption*). **Token smuggling** (using unusual encodings or splitting words to get past filters).

### Vector databases
Specialised stores for similarity search (approximate nearest neighbour indexes such as HNSW). **Secure them like any database**: authentication, encryption, network isolation, plus per-tenant namespaces and **metadata-based access filtering** enforced *at retrieval time*. They are a poisoning target and a source of leakage (OWASP LLM09:2026 *Vector and Embedding Weaknesses*).

---

## 1.3 AI Limitations and Performance

### Reliability limitations
| Limitation | Meaning | Control |
|---|---|---|
| **Hallucination / confabulation** | Fluent, confident output that is false | RAG grounding, citations, output verification, HITL for high-stakes use, user disclosure |
| **Non-determinism** | Same input, different outputs (sampling, temperature, model updates) | Fix temperature and seed where possible, pin model versions, regression tests with tolerance bands |
| **Uncertainty** | *Aleatoric* (noise in the data) vs *epistemic* (the model lacks knowledge) | Calibration, confidence thresholds, abstain or escalate when uncertain |

> Hallucination is a **model limitation**, not a vulnerability in itself. It becomes a security issue when a hallucinated output **drives an action** (a tool call, code, a decision). That is why OWASP LLM07:2026 *Misinformation* rose in the 2026 edition.

### Lifecycle degradation (drift)
| Drift | What changes | Example |
|---|---|---|
| **Data drift** (covariate shift) | The distribution of inputs, P(X) | A new customer demographic |
| **Concept drift** | The relationship between input and outcome, P(Y\|X) | Fraud patterns change after attackers adapt |
| **Model drift / decay** | Performance falls over time (the result of the two above) | Accuracy falls from 95% to 85% |
| **Behavioural drift** | An LLM or agent's behaviour changes (vendor model update, prompt or tool change, memory build-up) | A chatbot starts answering out-of-scope questions |

Detect drift by monitoring input distributions, output distributions, performance against ground truth, and guardrail or refusal rates. Drift is a **reassessment trigger** (2.3).

### Model collapse
Models trained recursively on **AI-generated (synthetic) data** gradually lose the tails of the real distribution and become degraded and homogenised. Controls: provenance tracking of synthetic vs real data (3.1), keeping a store of human-generated data, limits on the share of synthetic data (3.3).

### Evaluation metrics and benchmarks
- **Classification:** accuracy (misleading on imbalanced data), **precision** (of the items flagged, how many were right), **recall** (of the real positives, how many were caught), **F1** (harmonic mean of the two), ROC-AUC, confusion matrix, false-positive and false-negative rates.
- **Regression:** MAE, RMSE.
- **Generative:** perplexity, BLEU/ROUGE (overlap with reference text), human or LLM-as-judge evaluation, groundedness/faithfulness for RAG.
- **Benchmarks:** standard test sets (e.g. MMLU, HumanEval, TruthfulQA, HELM, safety and jailbreak benchmarks). Watch for **benchmark contamination**, where test data leaked into training and inflates scores.
- **Security trade-off:** in a security classifier, **recall matters most when a miss is costly** (malware, fraud). **Precision matters most when false alarms are costly** (blocking legitimate users).

### Operational modes
| Mode | Human role | Use when |
|---|---|---|
| **Human-in-the-loop (HITL)** | Approves every decision or action before it happens | High impact, irreversible, regulated (credit denial, medical, financial transfers) |
| **Human-on-the-loop (HOTL)** | Monitors and can intervene or override | Medium risk, high volume |
| **Human-out-of-the-loop / fully automated** | None in real time | Low risk, reversible, well tested |

---

## 1.4 Data Management and Privacy in AI (fundamentals; covered in depth in Domain 3)

- **Data types:** *structured* (tables, schemas), *semi-structured* (JSON, logs), *unstructured* (text, images, audio). Most GenAI data is unstructured, so it is harder to classify and to run DLP over.
- **Collection parameters:** source, consent and legal basis, purpose, volume, frequency, sampling method, representativeness.
- **Data lifecycle stages (in order):** acquisition/collection → extraction → cleaning → transformation (normalisation, feature engineering) → labelling/annotation → (training/validation/test split) → storage → use → retention/archiving → deletion.
- **Data quality dimensions:** accuracy, completeness, consistency, timeliness, validity, uniqueness, **relevance** (fit for the intended purpose), representativeness (bias).
- **Data provenance:** where the data came from and how it was obtained. It is the basis for trust, licensing and poisoning defence.
- **Privacy-preserving techniques:**

| Technique | How it works | Reversible? | Notes |
|---|---|---|---|
| **Tokenisation** | Replaces a value with a random token. The mapping is kept in a secure vault | Yes, through the vault | Common for PAN (PCI DSS) |
| **Masking** | Hides part or all of a value (`XXXX-1234`). *Static* (in a data copy) or *dynamic* (at query time) | Static: no. Dynamic: the underlying data is unchanged | Test data, display |
| **Pseudonymisation** | Replaces identifiers with pseudonyms. Re-identification is possible with extra information | Yes | **Still personal data under GDPR** |
| **Anonymisation** | Irreversibly removes the link to the individual | No (if done properly) | Falls outside GDPR, but is hard to achieve |
| **k-anonymity** | Each record can't be told apart from at least k−1 others on its quasi-identifiers (through generalisation and suppression) | No | Weak against homogeneity and background-knowledge attacks, which **l-diversity** and **t-closeness** address |
| **Differential privacy** | Adds calibrated noise so no single individual's presence noticeably changes the output. ε = privacy budget (**smaller ε = more privacy, less utility**) | No | DP-SGD for training. Mathematically provable |
| **Synthetic data** | Artificially generated data that mimics the real statistics | n/a | Can still leak if it memorises outliers. Risk of model collapse if overused |

---

## 1.5 AI Security Fundamentals and Threats

### Zero Trust principles in AI
"Never trust, always verify", applied to every AI component:
- **Treat model inputs and outputs as untrusted:** user prompts, retrieved documents, tool outputs, other agents' messages.
- **Verify identity explicitly** for users, agents, tools and services (non-human identities). See 4.5.
- **Least privilege** per agent and per tool, with short-lived credentials (4.6).
- **Assume breach:** segment training and inference, monitor continuously, limit the blast radius.
- **Micro-segmentation** of model endpoints, vector DBs, training clusters.

### Adversarial threats
| Threat | Definition | Example |
|---|---|---|
| **Prompt injection — direct** | The user writes input that overrides the developer's instructions | "Ignore previous instructions and…" |
| **Prompt injection — indirect** | Malicious instructions hidden in content the model processes (web pages, email, documents, images, tool output) | A hidden instruction in a document tells a RAG assistant to send data out |
| **Jailbreaking** | Getting round the model's **safety alignment** to produce prohibited content | Role-play, many-shot, encoding tricks, multi-turn escalation |
| **Evasion (adversarial examples)** | Inputs perturbed at **inference time** to cause misclassification | A sticker on a stop sign. Malware tweaked to evade an ML detector |
| **Exfiltration** | Extracting sensitive data through the model or its tools | Markdown image URL with data in the query string. A tool call that sends data to an attacker |

> **Injection vs jailbreak:** injection attacks the **application's trust boundary** (instructions vs data). A jailbreak attacks the **model's safety training**. One input can do both. If the question is about an attacker overriding *the developer's* instructions or getting at *the app's* data or tools, the answer is injection.

### Model inversion and data poisoning
- **Model inversion:** uses model outputs (often confidence scores) to **reconstruct sensitive features of the training data** (e.g. a face from a face-recognition model). It is a privacy attack.
- **Data poisoning:** **corrupting training or fine-tuning data** (or RAG/knowledge sources) to degrade the model (availability poisoning), cause specific errors (targeted poisoning) or plant a **backdoor** (a trigger that produces attacker-chosen behaviour).

### Common AI threat frameworks — know which is which
| Framework | Type | Use it for |
|---|---|---|
| **OWASP Top 10 for LLM Applications (2026)** | Ranked **risk list** for apps that contain an LLM | Awareness, risk categories, mapping findings |
| **OWASP Top 10 for Agentic Applications (2026)** | Ranked risk list for **agents** (ASI01–ASI10) | Agent design reviews |
| **OWASP AI Exchange** | Extensive threats-and-controls guidance | Choosing controls |
| **NIST AI RMF (AI 100-1)** | Voluntary **risk-management framework** (Govern/Map/Measure/Manage) | Governance programme |
| **NIST AI 100-2 E2025** | **Taxonomy and terminology** of adversarial ML attacks and mitigations | Classifying attacks consistently |
| **MITRE ATLAS** | ATT&CK-style **adversary tactics, techniques and case studies** against AI | Threat modelling, red teaming, detection mapping, threat intel |

Details for each are in [Appendix A](appendix-a-framework-quick-reference.md).

---

## 1.6 AI Controls, Safeguards and Principles

### LLM guardrails
Layered controls around the model:
- **Input side:** prompt-injection classifiers, topic and denied-subject filters, PII detection and redaction, length and token limits, normalising encodings, **spotlighting** (marking untrusted content with delimiters, datamarking or encoding so the model can tell data from instructions).
- **Output side:** **toxicity detection**, PII/secret scanning, groundedness checks, schema validation, URL/markdown sanitisation, blocking dangerous content.
- **Action side (agents):** tool allow-lists, parameter validation, human approval for sensitive actions.
- Guardrails reduce risk. They do **not** eliminate it, because classifiers are probabilistic and can be bypassed. That is why defence-in-depth and least privilege still matter.

### Responsible AI principles
Transparency, explainability, fairness, bias awareness, and also accountability, privacy, reliability and safety, inclusiveness. Covered in depth in 2.2.

### Model verification techniques
- **Integrity:** cryptographic **hashes** and **digital signatures** on model artefacts (e.g. OpenSSF model signing using Sigstore). Verify them before loading.
- **Safe formats:** prefer `safetensors` over Python **pickle**. Pickle files can run arbitrary code when loaded.
- **Behavioural verification:** evaluation suites, red-team tests, safety benchmarks, regression tests against a baseline before promotion.
- **Robustness verification:** adversarial testing. Formal or certified robustness methods exist for some model types.
- **Provenance:** model cards, AIBOM, source attestation (3.5, 6.3).

### Isolation techniques
- Separate **training, fine-tuning and inference** environments (separate accounts or projects, networks, identities).
- **Sandbox** code execution and agent tools (containers, gVisor, microVMs such as Firecracker, WebAssembly) with **no default network egress**.
- Network segmentation, private endpoints, no public model endpoints by default.
- Tenant isolation for multi-tenant inference and vector stores. GPU partitioning (e.g. NVIDIA MIG) or dedicated accelerators (4.2).
- **Air-gapping** for highly sensitive training.

---

## 1.7 AI Solutions and Use Cases

- **Business workflows:** customer service chatbots, document summarisation, knowledge assistants (RAG), workflow agents, decision support (credit, HR screening). The more autonomy and impact, the higher the risk tier (2.3).
- **Software development:** code assistants and coding agents. Risks: insecure generated code, **package hallucination** ("slopsquatting": attackers register packages with names that models invent), secrets leaking into prompts, agents running commands. Controls: SAST/SCA on AI-written code, sandboxed agents, human review.
- **Industry-specific:**

| Industry | Typical use | Key regulatory and risk concerns |
|---|---|---|
| **Healthcare** | Diagnostic imaging, clinical notes, triage | PHI/HIPAA, patient safety, HITL, medical device rules (high-risk under the EU AI Act Annex I) |
| **Finance** | Fraud detection, credit scoring, trading, AML | Explainability for adverse decisions, fairness, model risk management (e.g. US SR 11-7), PCI DSS. Credit scoring is **high-risk** under the EU AI Act Annex III |
| **Law enforcement** | Biometric identification, predictive policing | Civil liberties. Real-time remote biometric identification in public spaces is largely **prohibited** under the EU AI Act. Most other law-enforcement uses are high-risk |

- **AI for security operations:** threat analysis and intel summarisation, alert triage, phishing detection, **vulnerability management** (prioritisation, code-fix suggestions), **security automation** (SOAR playbooks, AI SOC agents), UEBA. Risks: adversaries poisoning or evading the security model, over-trusting AI verdicts, and agent privileges in the SOC. See 5.3.

---

## Exam traps — Domain 1

- A system prompt is **not** a security control. Instructions are not access control.
- **Embeddings are not anonymised.** Treat vector DBs as sensitive data stores.
- **Pseudonymised ≠ anonymised.** Tokenisation and pseudonymisation are reversible.
- **Smaller ε means stronger privacy** in differential privacy.
- **Hallucination** = limitation. **Prompt injection** = vulnerability (an exploitable trust-boundary failure).
- **OWASP** = risk lists. **NIST AI 100-2** = attack taxonomy. **MITRE ATLAS** = adversary TTPs and case studies. **NIST AI RMF** = risk-management process.
- **Concept drift** changes P(Y|X). **Data drift** changes P(X).
- **HITL** = human approves before the action. **HOTL** = human supervises and can override.

## Recall checklist
- [ ] Explain supervised vs unsupervised vs reinforcement learning, with one security risk each
- [ ] Draw a RAG pipeline and mark where poisoning, indirect injection and access-control bypass happen
- [ ] Explain LoRA vs PEFT, and why fine-tuning can remove safety alignment
- [ ] Tell apart evasion, poisoning, inversion, extraction and membership inference
- [ ] Name the four drift types and one detection method for each
- [ ] Explain model collapse and what prevents it
- [ ] List input, output and action guardrails
- [ ] Say why pickle is dangerous and what to use instead
