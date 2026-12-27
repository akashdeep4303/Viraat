# Virasat

Virasat is a prototype AI claim-assistance assistant for families in India. It turns scattered personal clues about a deceased person into a clear, evidence-based list of likely assets, missing documents, official claim steps, and draft letters.

## Problem statement

After a death, a family often discovers documents and messages in separate places, but has no reliable starting point for a claim. Important details are easy to miss: a former employer may have opened a PF account, an old bank account may remain active or unclaimed, or a life insurance policy may exist but have no visible policy copy.

The result is uncertainty, repeated visits to institutions, missing paperwork, and avoidable delays. Families need a way to organize what they already know, separate possible leads from confirmed assets, and understand the next action without assuming that a claim has been approved.

### Example scenario

Ramesh, a fictional father, passes away. His daughter has a bank SMS, a previous salary slip showing a PF deduction, and a life-insurance premium receipt.

| Clue | Likely asset | Evidence | Missing information |
|---|---|---|---|
| "Example Bank" SMS | Bank savings or unclaimed deposit | Bank name and an existing account message | Account number, branch, and current status |
| Salary slip from Example Textiles | Employee PF / pension / EDLI | Employer name and PF deduction | UAN, member ID, and death details |
| Premium receipt from Example Life | Life-insurance policy | Insurer and payment receipt | Policy number and nominee details |

Virasat does not claim that these are confirmed or payable assets. It records each lead, identifies documents and enquiries needed, links to the official starting point, and asks the family to verify the facts with the relevant institution.

## Solution

The user provides text, screenshots, nominee status, and documents already in hand. The interface sends this information to an OpenAI-compatible model with tool calling. The model can use a controlled set of tools for claim rules, asset records, and draft letters.

### Core capabilities

- Understand clues in Hindi or English.
- Examine up to three uploaded screenshots.
- Identify likely bank, EPF, and life-insurance assets.
- Quote evidence supplied by the user instead of inventing account or policy numbers.
- Compare available documents with a short list of required documents.
- Produce institution-specific next steps and source links.
- Draft an enquiry or claim letter.
- Expose the tool actions used during a run for a basic audit trail.

## End-to-end workflow

```mermaid
flowchart TD
    A[Family gathers clues] --> B[Open Virasat]
    B --> C[Enter notes in Hindi or English]
    C --> D[Upload screenshots]
    D --> E[Choose nominee status]
    E --> F[Enter documents already available]
    F --> G[Start agent]
    G --> H[Send clues and images to API]
    H --> I[AI examines only the supplied evidence]
    I --> J{Likely bank asset?}
    I --> K{Likely EPF asset?}
    I --> L{Likely insurance asset?}
    J -->|Yes| M[Get bank claim rules]
    K -->|Yes| N[Get EPF claim rules]
    L -->|Yes| O[Get insurance claim rules]
    M --> P[Record evidence and missing documents]
    N --> P
    O --> P
    P --> Q[Draft institution letter]
    Q --> R[Return assets, letters, sources, and audit trail]
    R --> S[Family verifies details at the official institution]
```

## Agent tool workflow

The API uses a maximum of eight model iterations. Each iteration lets the model either call tools or finish the response.

```mermaid
sequenceDiagram
    actor Family
    participant UI as index.html
    participant API as api/agent.js
    participant Model as AI model
    participant Rules as Claim playbook

    Family->>UI: Notes, screenshots, nominee status, documents
    UI->>API: POST /api/agent
    API->>Model: System instructions + user clues
    Model->>API: Request get_claim_rules(asset_type)
    API->>Rules: Look up steps and required documents
    Rules-->>API: Official source and short procedure
    API-->>Model: Claim rule data
    Model->>API: Request add_asset(evidence, missing documents)
    API-->>Model: Asset saved
    Model->>API: Request draft_letter(institution)
    API-->>Model: Letter saved
    Model-->>API: Kind summary and follow-up question
    API-->>UI: summary, assets, letters, trace
    UI-->>Family: Evidence cards and drafted letters
```

### Decision flow for one asset

```mermaid
flowchart TD
    A[Model finds a clue] --> B{Is an asset supported by the clue?}
    B -->|No| C[Ignore clue or ask for evidence]
    B -->|Yes| D[Get rules for bank, EPF, or insurance]
    D --> E{What information is already available?}
    E --> F[Use it as evidence]
    E --> G[Mark missing documents and details]
    F --> H[Record asset]
    G --> H
    H --> I[Draft a cautious letter]
    I --> J[Show official source for verification]
```

## API behavior

`POST /api/agent` accepts:

| Field | Purpose |
|---|---|
| `notes` | Free-text family clues |
| `images` | Up to three resized data-URL screenshots |
| `nominee` | `unknown`, `yes`, or `no` |
| `have` | Documents already available |

The response contains:

- `summary`: a short, contextual result from the model
- `assets`: likely assets, evidence, missing documents, next steps, and official sources
- `letters`: drafted institution letters
- `trace`: tool calls performed during the run

## Covered claim paths

| Asset type | Initial official source | High-level next step |
|---|---|---|
| Bank | [UDGAM](https://udgam.rbi.org.in) | Search unclaimed deposits, then contact the bank holding the account |
| EPF | [EPFO](https://www.epfindia.gov.in) | Confirm UAN and submit the relevant death claim forms |
| Insurance | [Bima Bharosa](https://bimabharosa.irdai.gov.in) | Notify the insurer and check the policy and claim status |

Rules may change. The playbook in `api/agent.js` is a prototype summary, not legal, financial, or tax advice.

## Privacy and demo safety

- Screenshot images are sent to the configured AI provider.
- Users should hide Aadhaar numbers, account numbers, signatures, and other sensitive details.
- The model is instructed not to repeat full account or Aadhaar numbers and not to invent identifiers.
- Use fictional data for demonstrations.
- The public API should be deployed behind a spending limit and appropriate provider controls.
- Virasat does not submit forms, transfer money, sign documents, or search private financial portals.

## Deploy (Vercel)

1. Push this folder to a public GitHub repository and import it in Vercel.
2. Add environment variables:
   - `LLM_API_KEY`
   - `LLM_BASE_URL`
   - `LLM_MODEL`
3. Use an OpenAI-compatible API that supports both tool calling and image input.
4. Set a spending limit on the API key because the endpoint is public.

## Demo

See [DEMO.md](DEMO.md) for a three-minute walkthrough. Use fictional names and masked or sample documents only.

## Current limits

- Covers only bank, EPF, and insurance assets.
- Uses a short, hand-written claim-rule summary.
- Does not query UDGAM, EPFO, insurer portals, or other live databases.
- Does not submit claims or receive official claim decisions.
- Requires a family member or authorized representative to verify and complete the process.
