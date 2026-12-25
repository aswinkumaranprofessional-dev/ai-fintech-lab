# ai-fintech-lab

A product manager's lab notebook on applying AI to financial operations: hypotheses, small experiments, and honest write-ups of what worked and what didn't.

> **Scope note.** Everything here uses synthetic data and public information. These are learning experiments, not production systems, and they do not reflect any employer's products or data.

## Objective

Build a grounded point of view on where AI agents and LLMs add real value in payments, lending and risk, and where they should not be trusted without controls.

## How this lab works

1. Write a hypothesis and a success criterion **before** building.
2. Build the smallest prototype that can test it (often with AI-assisted development).
3. Record the result, including negative results, in `experiments/`.
4. Promote experiments that show promise into their own repositories.

## Repository map

```
ai-fintech-lab/
├── README.md
├── docs/
│   ├── research-agenda.md        # Questions I'm investigating and why
│   └── evaluation-framework.md   # How I judge whether an AI workflow is good enough
└── experiments/
    ├── _template.md              # Experiment write-up template
    └── index.md                  # Log of experiments and their status
```

## Related repositories

| Repository | Relationship |
|---|---|
| [ai-payment-reconciliation](https://github.com/aswinkumaranprofessional-dev/ai-payment-reconciliation) | Promoted from the reconciliation question in the research agenda |
| [ai-lending-underwriting](https://github.com/aswinkumaranprofessional-dev/ai-lending-underwriting) | Promoted from the explainable-underwriting question |
| [agentic-fintech-workflows](https://github.com/aswinkumaranprofessional-dev/agentic-fintech-workflows) | Promoted from the agent-guardrails question |

## Author

Aswin Kumaran Rajalingam, Product Manager. [LinkedIn](https://www.linkedin.com/in/aswin-kumaran-rajalingam/)
