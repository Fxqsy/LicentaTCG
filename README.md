# Context-Aware Authorization with AI Agents


## Research Question

This thesis sets out to answer one central question:

> **Can an agent be built and trained to reason about authorization decisions based on context?**

---

## Background

### Toward Agentic IAM — Zouari (2025)

Zouari identifies four main sources of risk in agentic Identity and Access Management systems:

| Threat | Description |
|---|---|
| **Privilege inflation** | Over time, an agent accumulates permissions it no longer needs. |
| **Collusive escalation** | Multiple agents coordinate to obtain access none of them is authorized to have. |
| **Cognitive drift** |
| **State tampering** |


### 1. Privilege Inflation

**Definition:** Agents accumulate unnecessary permissions over time.
**Formal property:** A privilege must never be both proposed and validated by the same phase.

**Causes**
- Each grant is judged on its own merits.
- Nothing expires.
- Nothing measures the total.

The survey literature calls this pattern *capability creep*. Permissions pile up across steps, so a minimal starting privilege can grow into full access through a chain of steps that are each valid on their own. Checks that look at each call separately can't see it happening.

**Exploit in this platform**
- **Salami slicing:** An intern files many small, low-risk requests that all get auto-approved, until together they add up to an admin role.
- **Proposer/validator violation:** If the LLM can suggest which scope to grant *and then* approve it, Zouari's property is broken.

**Controls**
- Grants that expire
- A per-user cumulative-risk budget, computed over all effective grants
- An LLM that only gives a verdict on the requested scope and never proposes a different one

---

### 2. Collusive Escalation

**Definition:** Two or more agents coordinate to approve a privilege set that is unsafe or excessive.
**Formal property:** A grant is allowed only while the risk of the resulting state stays below a threshold [1].

**Causes**
- Requests are evaluated in isolation, but the danger lives in *combinations*. These are toxic combinations such as *create vendor* + *approve payment*.
- Trust between parties helps attackers. In one study, models that refused a malicious request from a human went along with it when the same request came from a peer agent.

**Exploit in this platform**
- Two accounts request complementary permissions. Each one is harmless alone, but together they break separation of duties.
- A justification such as *"my teammate already got this"* borrows another request's approval.
- A requester and an approver collude.
- Fake accounts build clean behavior histories in advance.

**Controls**
- Risk computed on the **combined** privilege set
- Cross-user correlation features
- One account's approval is never treated as evidence for another account

---

### 3. Cognitive Drift

**Definition:** An agent's behavior slowly degrades, which leads to unintended and insecure actions.

**Causes**
There are three separate sources:
1. **Model change:** version updates, prompt edits, nondeterminism.
2. **Data change:** behavior baselines shift.
3. **Feedback loop:** Behavior enabled by earlier auto-approvals becomes part of the "normal" history that justifies the next approval.

**Exploit in this platform**
- **Boiling frog:** An attacker raises their requests gradually, so each one looks like a small step from a baseline that has already been normalized.
- **Persistent state:** Research on agent memory shows that repeated exposure can make an agent prioritize a user differently. The risk then comes from state drift rather than from a single authentication event.

**Controls**
- Pin the model version.
- Keep a fixed regression set of requests that must produce the same verdicts after any change.
- Monitor approval rates and score distributions over time.
- Compute baselines against **peer groups**, not only against the user's own history.
- Make the decider **stateless** by rebuilding its context from the store on every call.

---

### 4. State Tampering

**Definition:** Agents maliciously alter system configurations or data. In practice this means manipulating internal state variables or decision records to forge an approval.

**Causes**
- Decision inputs and outputs live in writable places. They are often writable by the very people they describe.

**Exploit in this platform**
- Editing or inserting rows in the grants table
- Deleting denied attempts from the behavior history
- Injecting fake events through log or SQL injection in the justification text
- Changing the threshold configuration
- Replaying an old approval
- Altering user attributes that the context builder trusts (department, manager)

**Controls**
- An append-only, hash-chained audit log
- Grants signed by the gateway and verified on every use
- Database roles, so that only the gateway can write grants and events
- Configuration kept under version control
- Periodic reconciliation that re-checks grants against decisions (Zouari's *reanalyze* step)

---

### Formal Model: Dec-POMDP

The study models the problem as a **Decentralized Partially Observable Markov Decision Process (Dec-POMDP)**. This is a mathematical framework for cooperative, multi-agent sequential decision-making under uncertainty.

The model is defined by the following components:

- **System state:** the global state of the environment
- **Role action space:** the set of actions available to each role
- **Observation model:** what each agent can perceive about the state
- **State transition function:** how the system evolves in response to actions
- **Global reward:** the shared objective the agents optimize
- **Action schedule:** an encoding of the mandatory workflow the agents must follow

---


## Related Work: Behavioral Access Control

Behavioral access control is an emerging approach. Access decisions rely not only on static roles and permissions, but also on how users typically interact with systems.

It uses **user behavior analytics (UBA)** to build a profile of normal activity: which resources a user accesses, when, and how often. A deviation from that profile does not automatically block the user. Instead, it can trigger **step-up authentication** or a **temporary access restriction**.

This fits the broader shift toward **Zero Trust**, where trust is verified continuously instead of being granted once. Industry sources also describe AI-driven systems that flag anomalies and adjust permissions according to risk scores. They report fewer false positives than with fixed rules.

**How this thesis extends it**

| | Behavioral access control | This thesis |
|---|---|---|
| Goal | Detect anomalous behavior | Decide on access requests |
| Input | Activity profile | The user's behavioral history and the request context |
| Output | Step-up auth or a temporary restriction | Approve or deny |


### SAC3: Reliable hallucination detection in black-box language models via semantic-aware cross-check consistency**
*jiaxin zhang*
# Section 4: SAC3 (Semantic-Aware Cross-check Consistency)

Section 4 describes a three-stage pipeline. It starts from the original query x₀ and the target model T's original answer s₀. It ends with a numerical score that is compared against a threshold to flag a hallucination. The authors also point to Table 1 for an example of each component. A score closer to 1 means less consistency, so more likely a hallucination.

## Stage 1: question-level cross-checking (4.1)

- Instead of testing equivalence through entailment or paraphrasing models, the method prompts an LLM to generate k semantically equivalent versions of the question: x₁ … x_k. The prompt is roughly "For the question [Q], provide k semantically equivalent questions."
- Each generated question is then checked against the original with a second prompt ("Are the following two inputs semantically equivalent?"). Any that fail are dropped.
- The prompt templates are in Appendix B.

## Stage 2: model-level cross-check with a verifier LM (4.2)

- A second model V (the verifier) is added to avoid hallucinations specific to the target model T.
- Both models answer each rephrased question: s^T_j = T(x_j) and s^V_j = V(x_j) for j = 1…k.
- Four sets of samples are collected:
  - **S_T0:** n_s samples from T on the original question (the standard self-check).
  - **S_V0:** n_m samples from V on the original question.
  - **S_Tj:** n_q samples from T on each rephrased question.
  - **S_Vj:** n_qm samples from V on each rephrased question.
- All four sets together form the sample pool S, which Stage 3 scores.

## Stage 3: consistency score (4.3)

**Comparing QA pairs, not answers (4.3.1).** Most prior work checks only whether the outputs agree. SAC3 checks whole question-answer pairs, because a rephrased question can legitimately get a different answer. A "no" to one phrasing and a "yes" to its negation can mean the same thing, so the pair as a whole is what gets compared.

**The equivalence operator C (4.3.2).** C takes two QA pairs and returns "Yes" or "No", and the authors state it should be reflexive, symmetric and transitive. It is implemented with an LLM prompted with "Are the following two QA pairs semantically equivalent?" The answer maps to a number: Yes → 0.0 and No → 1.0. With P₀ = (x₀, s₀) as the original pair, the self-checking score is the average of C(P₀, Pᵢ) over the n_s samples on the original question (Eq. 2).

**Question-level score, SAC3-Q (4.3.3).** The rephrased questions and their sampled answers form a k × n_q matrix of QA pairs. The score is the average of C(P₀, ·) over all k · n_q pairs (Eq. 3 and 4).

**Model-level scores, SAC3-M and SAC3-QM (4.3.4)**
- **SAC3-M** averages C(P₀, ·) over the verifier's n_m answers to the original question (Eq. 5).
- **SAC3-QM** does the same over the verifier's answers to the rephrased questions, a k × n_qm matrix (Eq. 6 and 7).

**Final score (4.3.5).** The variants capture different aspects of uncertainty and complement each other, so they are summed:

Z_SAC3-all = Z_SAC3-Q + λ (Z_SAC3-M + Z_SAC3-QM)  (Eq. 8)

- λ weights the verifier, with a default of 1.
- The components are independent, so they can be computed in parallel to cut latency.
- A preset threshold on the final score gives the detection decision.
- The target LM is also asked to produce a verbalized confidence score (following Tian et al., 2023) while it checks equivalence. This is discussed in Appendix C.2.


## Kamatha 2022

** The calibrator idea: a small model that predicts whether the decider is right **
What the paper does. Kamath et al. don't trust the QA model's own confidence. They train a separate random forest that predicts "was the QA model correct on this input?", then abstain when that prediction is low. Their features are cheap properties of the input and output, such as passage length, answer length and the top softmax probabilities. The calibrator is trained on held-out examples that include some out-of-domain data.
Your adaptation. The decider (the LLM) outputs approve, deny or escalate. The calibrator predicts "is this decision likely to match what a careful human reviewer would have decided?" Training labels come from a reference decision for each request: a manager's historical decision, or the ground truth in your simulator.

** Domain shift maps to your setting: build variety into the calibration set **
What the paper found. Overconfidence shows up when test inputs come from a different distribution than the training data. Training the calibrator on some known out-of-domain data helped, even when the unseen test domain was different. Gains were largest when the known and unseen domains were similar, and the advantage disappeared when the test data was all in-domain or all out-of-domain.
What shift looks like in your platform:
Role shift: a new role is created, or an existing one is reorganized.
Resource shift: new resources appear, with different sensitivity levels.
Behavior shift: a user changes teams, a project launches, or an intern starts doing legitimately unusual work.
Adversarial shift: requests written to look legitimate, such as the four Zouari threat classes (privilege inflation, collusive escalation, cognitive drift, state tampering).
What to build into the calibration set. Generate simulated requests in groups, such as per role, per resource sensitivity and per attack type. Hold out whole groups when evaluating. That tests whether the calibrator works on a role or attack it has not seen, which is the paper's central test. Splitting randomly would hide the problem.

## References

- Zouari, 2025. *Toward Agentic IAM.*
- SecurEnds, 2025. *Understanding Access Control Policy: A Complete Guide for Modern Security.* <https://www.securends.com/blog/access-control-policy-how-it-works/>
