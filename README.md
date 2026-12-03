# Explain This Payment: a Qnect IQ concept prototype

A clickable concept prototype by Jeremy Harrison showing how a contextual AI layer could help a revenue accountant answer an owner's question: "Why did my payment change?"

**Live demo:** https://jwharrison77.github.io/qnectIQ-prototype-v1.0/

## The app

- **Home:** a ranked "needs your attention" queue that starts the walkthrough.
- **Wells:** monthly volumes, events, and ask-about-this-well answers with sources.
- **Owners:** owner list. Margaret Ellison opens the full walkthrough below. Avery Minerals shows a multi-well entity with contacts scoped to certain leases, caller verification, a roll-up explanation by well, and a bank-change safeguard.
- **Leases:** an obligation radar (lease clauses checked against production and the drilling schedule), plus context health (how well each lease's records are linked) and gaps to fix.
- **Revenue:** month-close exceptions with drafted explanations, plus a suspense and escheat clock showing which balances become reportable to the state and when.
- **Reports:** AI usage and value, with credits shown next to tasks resolved and time saved.
- **Approvals:** the supervisor's inbox.

## The owner walkthrough

1. **Ask:** question asked from the owner record, pre-filled when a payment changes sharply.
2. **Trace:** the payment change broken into drivers (volume, price, decimal interest, deductions) that sum to the cent, each linked to its source record in Land, Production, Accounting or Contracts.
3. **Explain:** a cited answer split into Confirmed, Needs review and No access.
4. **Act:** a drafted owner reply (confirmed facts only by default) sent for approval, plus a review task for the Land team.
5. **Approvals:** the supervisor approves, edits or sends back the reply.

Each screen includes a "Why it's designed this way" note naming the UX principle behind each choice.

## Notes

- All operators, owners, wells and figures are fictional.
- This is an independent concept, not a Quorum Software product, and it is not affiliated with or endorsed by Quorum Software.
- Single self-contained HTML file; no build step.
