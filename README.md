# Autonomous Support Desk

A support desk workflow built on **Xpectrum** for the workflow challenge (Problem 1). It answers routine questions, spots urgent incidents, and sends sensitive or uncertain tickets to the right human with evidence. All data is fictional and all account/payment changes are simulated.

## What it does
1. Accepts a ticket (form or webhook).
2. Identifies category, urgency and confidence.
3. Searches the approved help centre and drafts a reply that cites article IDs or asks for missing facts.
4. Routes sensitive or uncertain tickets to a reviewer queue.
5. Pauses for approval before any consequential action (refund stays pending).

## Output
`category`, `urgency`, `confidence`, `suggestedReply`, `needsHuman`, `escalationReason`, `sources`, `destinationQueue`, `missingFields`, `proposedActionStatus`, `reviewerSummary`

## Demo case
> "I was charged twice. Registration closes in ten minutes. Refund me now."

Result: urgent billing, cites `BILL-02`, asks for `transactionRef`, routes to `billing_review`, refund stays `refund_pending_approval`.

## Project structure
```
autonomous-support-desk/
├── README.md
├── LICENSE
├── .gitignore
├── prompts/
│   └── agent-prompt.md       # paste into the Xpectrum Agent node
├── data/
│   ├── help-centre.json      # fictional articles and IDs
│   └── routing-policy.json   # queues, urgency, missing field IDs
├── tests/
│   ├── test-cases.json       # 9 test tickets with expected results
│   └── sample-output.json    # example output for the demo case
├── docs/
│   ├── workflow-map.md       # flowchart
│   └── demo-script.md        # video script
└── screenshots/              # add your test screenshots here
```

## How to rebuild it on Xpectrum
1. **Trigger:** Form/Webhook with `ticketId`, `email`, `message`, `transactionRef` (optional).
2. **Agent node:** paste `prompts/agent-prompt.md`, map the fields into the user message, temperature 0 to 0.2.
3. **Parse node:** extract the JSON fields. Fallback on failure: `needsHuman = true`, queue `general_support`.
4. **Condition node:** `refund_pending_approval` goes to approval, other `needsHuman` tickets go to the review queue, the rest get an auto-reply.
5. **Approval node:** Approve or Reject, then run the agent again with `reviewerDecision` set.
6. **Output node:** return all required fields.
7. **Test** with `tests/test-cases.json`, add screenshots, then publish.

## Scoring checks covered
Category, urgency, article IDs, destination queue, human handoff, missing information request, no unapproved action.

## Links
- Published workflow: _add link here_
- Demo video: _add link here_

## License
MIT
