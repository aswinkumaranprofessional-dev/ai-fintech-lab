# Evaluation framework

A working checklist for deciding whether an AI-assisted financial workflow is good enough to go further. It applies to every experiment in this lab.

| Dimension | Question | Evidence needed |
|---|---|---|
| **Correctness** | How often is the output right, measured against known ground truth? | Precision and recall on labelled synthetic cases |
| **Explainability** | Can every output be traced to inputs and rules a reviewer can read? | Per-decision evidence trail |
| **Control** | Can the system take an irreversible action without human approval? | Tool inventory split into read-only and state-changing |
| **Auditability** | Can every action be reconstructed later? | Append-only log with inputs, outputs, actor |
| **Failure behaviour** | What happens on missing data, ambiguous input, or adversarial input? | Scripted failure scenarios |
| **Cost and latency** | Is it cheaper and faster than the manual process once review time is counted? | Time-per-case comparison |
| **Compliance fit** | Which regulatory and data-protection obligations apply, and does the design respect them? | Review with a compliance owner before any real-data use |

## Rules of thumb

- Deterministic logic first. AI only where rules run out.
- AI proposes, a human disposes, for anything that moves money or decides credit.
- A result without a baseline is an anecdote. Always compare with the non-AI approach.
- Publish negative results.
