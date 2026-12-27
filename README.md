# DualisCapax

Live site: https://dualiscapax.com — Law-first front door, doors, HUD,
newsroom, library, film. Production deploys by declared Bullseye promotion
with checker receipts; this repo is source history, not the deploy rail.
Every claim graded. Proof not landed. No flow.

## Enforcement contract

- **One authority:** Trinity decides whether a governed action is permitted.
- **Identity-bound:** authorization must bind the exact principal, action, request ID, and input digest.
- **Atomic idempotency:** claim the request only after a matching Trinity allow.
- **Fail closed:** missing bindings, errors, timeouts, and mismatches deny execution.
- **Proof required:** receipts and live deployment evidence must be verified before claiming success.
- **No paper routes:** a workflow that only prints status or refers to absent files is not an operational integration.

**Intelligence may propose. Computation may execute. Trinity alone authorizes.**

Autonomy is reliable operation within defined authority boundaries.

---

*Operational capabilities are established only by current implementation evidence and reproducible tests.*
