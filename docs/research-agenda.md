# Research agenda

Each question below is a hypothesis I want to test, not a conclusion.

## Q1. Reconciliation: can an LLM help investigate exceptions that rules can't match?

**Why it matters.** Rule-based matching handles the bulk of transactions, but the remaining exceptions (amount mismatches, timing differences, missing references) are investigated by hand. That is slow and depends on individual experience.

**Hypothesis.** Deterministic matching should stay the first pass. An LLM layer can add value only on the leftover exceptions, by summarising evidence and proposing a likely cause for a human to confirm.

**Test.** Compare exception-resolution time and accuracy with and without AI-drafted investigation notes, on synthetic data with known injected faults.

**Becomes:** [ai-payment-reconciliation](https://github.com/aswinkumaranprofessional-dev/ai-payment-reconciliation)

## Q2. Underwriting: can AI-assisted assessment stay explainable?

**Why it matters.** A credit or merchant-risk decision must be explainable to the applicant, to compliance and to auditors. A black-box score is a weak fit.

**Hypothesis.** A transparent, rules-and-scorecard core with an LLM restricted to extracting and summarising evidence is more defensible than an end-to-end model. The final decision stays with a human.

**Test.** For each decision, check whether every contributing factor can be traced to a named input and a named rule.

**Becomes:** [ai-lending-underwriting](https://github.com/aswinkumaranprofessional-dev/ai-lending-underwriting)

## Q3. Agents: what controls make autonomous financial operations safe?

**Why it matters.** Agents that can call tools can also take wrong actions. In finance, the cost of an unreviewed wrong action is high and sometimes irreversible.

**Hypothesis.** Separating read-only tools from state-changing tools, with approval gates and full audit logs on the latter, covers most of the risk in early deployments.

**Test.** Run scripted agent scenarios, including adversarial inputs, and check that no state-changing action completes without approval.

**Becomes:** [agentic-fintech-workflows](https://github.com/aswinkumaranprofessional-dev/agentic-fintech-workflows)

## Q4. Collections: where could AI help in digital loan collection journeys?

**Status:** Not started. Candidate ideas are message personalisation, repayment-reminder timing and payment-failure recovery. Each needs a clear definition of what AI adds beyond rules, and attention to customer-treatment and consent rules, before any build.

## Q5. Product discovery: how reliable is LLM-assisted analysis of user feedback?

**Status:** Not started. Test how consistently an LLM clusters and summarises feedback compared with a manual pass.
