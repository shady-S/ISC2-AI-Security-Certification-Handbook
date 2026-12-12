# 00 — Exam Strategy

[← Back to README](../README.md)

## 1. What kind of exam this is

The pilot follows the same design rules as other ISC2 exams. Expect:

- **Scenario stems.** A short situation, then a question. The question usually turns on one qualifier: **BEST**, **FIRST**, **MOST**, **PRIMARY**, **LEAST**, **NEXT**.
- **Several defensible answers.** Two or three options are often true statements. Your job is to choose the one that answers *this* question, at *this* point in the process, for *this* role.
- **Breadth over depth.** The outline covers ~40 sections. You need a working definition, the right control, and the right *order of operations* for each. You do not need to write code or remember formulas, except where a concept depends on one (ε in differential privacy, for example).
- **Linear delivery.** No flagging, no going back. Answer, commit, move on.

## 2. The "manager mindset" for AI

ISC2 writes from the view of a security professional who advises the business, not one who works alone at a keyboard. In AI scenarios that usually means:

| When the question asks… | Lean towards… | Over… |
|---|---|---|
| What to do **first** | Understand scope: inventory, classify, assess risk, check policy | Buying or deploying a tool |
| The **best** control | A preventive control at the root cause, matched to the risk | A detective control that only flags the problem afterwards |
| Who decides | The accountable **owner** (model owner, data owner, risk owner), with governance sign-off | The security team acting on its own |
| An incident | **Contain** first (rollback, rate-limit, disable the tool, isolate). Preserve evidence. Then eradicate | Retraining straight away, or deleting artefacts |
| A new AI use case | Risk-tier it, check the legal basis and data rights, put it in the inventory, decide the level of human oversight | Banning AI outright, or approving it because "the vendor is reputable" |
| Agents | **Least agency**: scoped tools, short-lived credentials, human approval for high-impact actions | More model "alignment" or a longer system prompt |
| Prompt injection | Treat all model input as untrusted. Constrain what the model *can do* (privileges, output handling) | Relying on input filters or system-prompt wording alone |
| Ethics | Human safety and life first, then legal duty, then the organisation | Cost savings |

The **ISC2 Code of Ethics** canons, in order of precedence:

1. Protect society, the common good, necessary public trust and confidence, and the infrastructure.
2. Act honorably, honestly, justly, responsibly, and legally.
3. Provide diligent and competent service to principals.
4. Advance and protect the profession.

## 3. Reading a question

1. **Read the last sentence first.** Find the qualifier (FIRST/BEST/MOST) and whose view the question takes.
2. **Place it in the lifecycle.** Design, data, training, deployment, operation, incident, retirement. The right answer nearly always fits that stage.
3. **Name the asset at risk.** Training data, model weights, the prompt or context, tools and agents, outputs, or availability and cost.
4. **Cross out the absolutes and the out-of-scope answers.** "Always", "never", "eliminates", "guarantees" are rarely right. No control *eliminates* prompt injection or hallucination.
5. **Of what's left, choose the most comprehensive or root-cause answer**, unless the question asks for an immediate action.

## 4. Pacing

180 minutes for 160 items is **about 67 seconds per item**. If you plan a 10–15 minute break, budget about 1 minute per item.

| Checkpoint | Item | Latest elapsed time (165 working minutes ÷ 160 items ≈ 62 s each, leaving 15 min for breaks) |
|---|---|---|
| ¼ | 40 | 0:41 |
| ½ | 80 | 1:22 |
| ¾ | 120 | 2:04 |
| End | 160 | 2:45 (+ 15 min break buffer = 3:00) |

- With no going back, **don't spend more than ~2 minutes on any one item.** Make your best choice and move on.
- Pilot items are still being validated, and ISC2 may drop weak items when it sets the passing standard. A question that seems strange may not end up counting. Don't let it unsettle you.

## 5. Where people lose marks (from the outline's emphasis)

- Confusing **prompt injection** (untrusted input overrides the developer's instructions) with **jailbreaking** (getting round the model's safety training).
- Confusing **model inversion** (reconstructing training *features*), **membership inference** (was *this record* used in training?) and **model extraction** (copying the model's *functionality*).
- Confusing **data drift** (inputs change) with **concept drift** (the relationship between inputs and outputs changes).
- Confusing **HITL** (a human approves each decision) with **HOTL** (a human monitors and can intervene).
- Treating a **model limitation** (hallucination, non-determinism) as a **security vulnerability**, or the other way round. See 6.5.
- Using the old **OWASP LLM Top 10 (2025)** numbering. This handbook uses the 2026 edition and shows both.
- Treating **pseudonymised** data as anonymous. Under GDPR it is still personal data.
- Picking **retraining** as the first incident step. Containment and evidence preservation come first.
- Forgetting that **ISO/IEC 42001** is a *certifiable management-system* standard, while the **NIST AI RMF** is *voluntary guidance*, and the **EU AI Act** is *binding law*.
