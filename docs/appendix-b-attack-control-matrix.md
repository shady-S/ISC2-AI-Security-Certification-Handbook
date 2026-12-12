# Appendix B — Attack ↔ Control Matrix

[← README](../README.md)

For each attack: where it happens, how to **prevent**, **detect** and **respond** to it, and the framework tags. Column abbreviations: **LLM** = OWASP LLM Top 10 2026 · **ASI** = OWASP Agentic Top 10 · Outline = handbook section.

| Attack | Lifecycle stage | Prevent | Detect | Respond | Tags | Outline |
|---|---|---|---|---|---|---|
| **Direct prompt injection** | Inference | Least-privilege tools, harness-enforced policy, input classifiers, no secrets in context | Injection classifiers, anomalous tool calls, refusal-rate changes | Block identity, tighten guardrails, review tool scopes | LLM01, ATLAS AML.T0051 | 1.5, 4.4 |
| **Indirect prompt injection** | Inference (via RAG, web, email, tool output) | Treat retrieved/tool content as untrusted, spotlighting, quarantine-LLM pattern, approval for sensitive actions, output URL allow-lists | Instruction-like text in retrieved docs, unusual egress, tool calls after retrieval | Quarantine the source, purge from index, roll back memory | LLM01, ASI01, ASI06 | 1.2, 4.4, 5.3 |
| **Jailbreak** | Inference | Safety alignment, input/output content filters, rate limits on probing | Jailbreak classifiers, harmful-output detectors, repeated near-duplicate prompts | Block, update filters, add to regression suite | LLM01, AI 100-2 "direct prompting" | 1.5, 6.4 |
| **Sensitive information disclosure** | Inference | Data minimisation, permission-aware retrieval, DLP on outputs, DP training, no secrets in prompts | Output PII and secret scanners, DLP alerts | Contain endpoint, assess notification duty, rotate secrets | LLM02, LLM08 | 3.2, 3.4 |
| **Hidden context / system prompt exposure** | Inference | Keep secrets and authorisation logic out of prompts. Assume prompts will leak | Output matching on system-prompt fragments | Rotate exposed values, redesign | LLM08 (prev. System Prompt Leakage) | 1.2, 4.5 |
| **Excessive agency** | Design / runtime | Minimal tools, narrow scopes, user-context tokens, HITL for high-impact actions | Unused-privilege use, unusual tool sequences | Revoke tokens, disable tool, kill switch | LLM03, ASI02, ASI03 | 4.6 |
| **Improper output handling** | Integration | Encode for the sink, parameterised queries, no `eval`, schema validation, sanitise markdown and ANSI | WAF/app logs, unusual downstream errors | Patch sink, invalidate sessions | LLM10 | 3.5, 4.4 |
| **Training data poisoning** | Data / training | Provenance, hashing, validation, outlier detection, labeller controls, trusted sources | Performance shifts after data updates, eval regressions, data drift alerts | Suspend pipeline, identify tainted data via lineage, sanitise, retrain or unlearn | LLM05, AI 100-2 poisoning | 3.3, 5.6 |
| **Backdoor / trojan** | Training / supply chain | Trusted, signed models, trigger scanning, fine-pruning, red-team for triggers | Trigger-specific misbehaviour, anomaly detection | Replace model from a clean source, retrain | LLM04, LLM05 | 3.3, 3.7 |
| **RAG / knowledge-base poisoning** | Data ops | Controlled ingestion, source allow-lists, signing, review of new docs | New docs dominating retrieval, instruction-like content | Quarantine docs, rebuild index from verified snapshot | LLM09, ASI06 | 1.2, 5.7 |
| **Memory poisoning** | Runtime (persistent) | Memory provenance, validation, segmentation per user, expiry | Behaviour persisting across sessions | Wipe or restore memory, investigate source | ASI06 | 1.2 |
| **Evasion (adversarial examples)** | Inference | Adversarial training, input transformations, ensembles, certified robustness | Confidence anomalies, input-distribution checks | Retrain with adversarial data | AI 100-2 evasion | 1.5, 6.6 |
| **Model extraction / stealing** | Inference | Auth, rate limits, quotas, labels instead of probabilities, watermarking, ToS | Query-pattern analytics (high volume, systematic coverage) | Block keys, legal action using watermark evidence | LLM06 (volume), ATLAS exfiltration | 3.6 |
| **Model inversion** | Inference | Limit output detail, DP, access control | Repeated targeted queries | Restrict outputs, review exposure | AI 100-2 privacy | 1.5, 3.6 |
| **Membership inference** | Inference | DP-SGD, regularisation, limit confidence scores | Probing patterns | Assess privacy breach and notification | AI 100-2 privacy | 3.2 |
| **Embedding inversion** | Data store | Treat embeddings as sensitive: encryption, access control, tenant isolation | Unusual vector-store access | Rotate access, assess exposure | LLM09 | 1.2 |
| **Model weight theft / tampering** | Storage / serving | Encryption, strict IAM, confidential computing, signing and verification at load | Registry and bucket access anomalies, signature failures | Revoke access, rotate keys, roll back to signed version | ATLAS exfiltration / impact | 3.6 |
| **Malicious model file (pickle RCE)** | Supply chain | safetensors, model scanning, sandboxed loading, verified publishers | Scanner alerts, unexpected process or network activity on load | Remove artefact, incident response on the host | LLM04, ASI04 | 3.7 |
| **Malicious / rug-pull MCP server** | Supply chain / runtime | Allow-list, version pinning, description review, scoped OAuth, sandboxing | Tool-definition change alerts, anomalous tool behaviour | Disable server, revoke tokens | ASI04, ASI02 | 4.1 |
| **Agent impersonation / spoofed A2A messages** | Runtime | mTLS, signed Agent Cards and messages, trust registry | Identity mismatches, unexpected peers | Block peer, revoke credentials | ASI07 | 4.1 |
| **Cascading failure** | Multi-agent runtime | Circuit breakers, isolation, validation between agents, depth limits | Error and volume spikes across agents | Trip breakers, isolate, roll back | ASI08 | 5.7 |
| **Unexpected code execution** | Agent runtime | Sandboxes, no egress, read-only FS, approval for execution | EDR/container alerts, egress attempts | Kill sandbox, investigate | ASI05 | 4.2 |
| **Human-agent trust exploitation** | Approval workflows | Show provenance and risk in approval prompts, independent verification, approver training | Approvals of anomalous actions | Reverse actions, retrain approvers | ASI09 | 2.6 |
| **Rogue agent** | Runtime | Least agency, attestation, behavioural baselines | UEBA on agent behaviour | Kill switch, revoke identity | ASI10 | 5.5 |
| **Token / compute exhaustion (denial of wallet)** | Runtime | Rate limits, quotas, max tokens, timeouts, loop limits, budget caps | Cost and token anomaly alerts | Throttle, block, circuit breaker | LLM06 | 3.6, 4.2 |
| **Misinformation / hallucination driving action** | Runtime | Grounding, verification, HITL on consequential actions, disclosure | Groundedness checks, user reports | Correct output, add validation control | LLM07 | 1.3, 6.5 |
| **Deepfake / synthetic media fraud** | Social engineering | Out-of-band verification for payments, C2PA, awareness training | Deepfake detection, process anomalies | Freeze transactions, report | — | 2.6, 2.7 |
| **Shadow AI data leakage** | Governance | AUP, approved tools, DLP to AI domains, CASB | CASB/proxy logs, DLP alerts | Bring into inventory, contain data | — | 2.6 |
