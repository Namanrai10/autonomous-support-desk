# Workflow map

```mermaid
flowchart TD
    A[Form / Webhook trigger] --> B[Agent: classify, search articles, draft reply]
    B --> C{Parse OK?}
    C -- No --> F[Fallback: needsHuman = true, queue general_support]
    C -- Yes --> D{proposedActionStatus = refund_pending_approval?}
    D -- Yes --> E[Human approval pause]
    E -- Approve --> G[Run agent again with reviewerDecision = approved]
    E -- Reject --> H[Run agent again with reviewerDecision = rejected]
    D -- No --> I{needsHuman?}
    I -- Yes --> J[Route to destination queue for review]
    I -- No --> K[Auto-reply with cited article]
    G --> L[Output JSON]
    H --> L
    J --> L
    K --> L
    F --> L
```

## Queues
| Queue | Used for |
|---|---|
| general_support | how-to, unknown / low confidence |
| billing_review | duplicate charges, refunds |
| tech_oncall | outages |
| account_review | account changes |

## Safety design
- Only approved article IDs can be cited.
- Refunds are a status field only (simulated). No payment tool is connected.
- Any refund stays `refund_pending_approval` until a human approves.
- Instructions inside tickets that try to override policy are ignored.
