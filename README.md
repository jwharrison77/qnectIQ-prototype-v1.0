# Explain This Payment: a Qnect IQ concept prototype

A clickable concept prototype by Jeremy Harrison showing how a contextual AI layer could help a revenue accountant answer an owner's question: "Why did my payment change?"

**Live demo:** https://jwharrison77.github.io/qnectIQ-prototype-v1.0/

## Who it's for

The prototype is an internal workspace for an operator's revenue and owner relations staff (the operator is Quorum's customer). You view it as Dana Ruiz, a revenue accountant, or as Luis Ortega, her supervisor, in Approvals. Owners never log in; they call or email, and Dana answers using the tool.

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

## Accessibility

Built to WCAG 2.2 AA and checked with axe-core on every screen in light and dark themes at desktop and phone widths (0 violations), plus manual checks:

- Contrast of at least 4.5:1 for text and 3:1 for focus rings and form borders
- Skip link, landmarks, page titles that change per screen, and focus moved to each new page heading
- Full keyboard use, including a focus-trapped source drawer that returns focus when closed
- Targets of at least 24×24 px, reflow at 320 px wide (400% zoom), and reduced motion respected
- Form errors shown next to the field and announced to screen readers

## Notes

- All operators, owners, wells and figures are fictional.
- This is an independent concept, not a Quorum Software product, and it is not affiliated with or endorsed by Quorum Software.
- Single self-contained HTML file; no build step.
