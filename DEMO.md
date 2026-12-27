# Virasat demo script

Use only fictional names and masked documents.

## 3-minute walkthrough

| Time | Presenter action | What to say |
|---|---|---|
| 0:00 | Open the page | "After a death, a family may have bank messages, salary slips, and insurance receipts, but no clear path to see what can be claimed." |
| 0:20 | Introduce the problem | "Virasat acts as an organizing assistant. It does not guess an account balance or submit a claim." |
| 0:35 | Enter the made-up sample | "Ramesh is a fictional person. His daughter has a bank SMS, a PF deduction on a salary slip, and an insurance premium receipt." |
| 1:00 | Upload sample screenshots | "The screenshots are only supporting evidence. Sensitive numbers should be hidden." |
| 1:15 | Select nominee "unknown" and add the death certificate | "The nominee status is important because it changes the institution's likely follow-up." |
| 1:30 | Start the agent | "The agent checks only the bank, EPF, and insurance paths available in this prototype." |
| 2:00 | Point to the asset cards | "Each card separates evidence from missing documents and gives an official starting point." |
| 2:20 | Open a draft letter | "The letter is a draft for the family to verify and complete, not an application sent by Virasat." |
| 2:35 | Open "What the agent did" | "The trace shows which rules and tools were used, making the process easier to inspect." |
| 2:50 | State the limitations | "It currently has no live portal search and should never replace confirmation from the bank, EPFO, or insurer." |

## Sample case

Use this made-up input:

```text
My late father Ramesh (made-up) had a savings account at Example Bank.
His salary slip from Example Textiles shows a PF deduction.
I found a premium receipt from Example Life Insurance.
```

Select:

- Nominee registered: `unknown`
- Documents already available: `Death certificate`

## Example flow

```mermaid
flowchart LR
    A[Example Bank SMS] --> D[Likely bank asset]
    B[Example Textiles salary slip] --> E[Likely EPF asset]
    C[Example Life receipt] --> F[Likely insurance asset]
    D --> G[Request bank evidence and claim path]
    E --> H[Request UAN and EPF forms]
    F --> I[Request policy number and insurer form]
    G --> J[Draft letters]
    H --> J
    I --> J
```

## Key talking points

- The product works from evidence provided by the family rather than guessing hidden financial records.
- It turns a confusing collection of clues into categories, checklists, and draft communication.
- It provides traceable actions using `get_claim_rules`, `add_asset`, and `draft_letter`.
- It is an assistant, not a claims service: a family or authorized representative must verify and complete every claim.
