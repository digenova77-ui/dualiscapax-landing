# DualisCapax Mission Update — Perpetual Adaptation and Swarms

**Date:** 2026-12-21  
**Status:** PROPOSED MISSION ADDENDUM; source inspection performed; runtime operation not independently verified.  
**Relationship:** Append-only companion to `docs/ops/DIAMOND_FLOOR_EXECUTION_PLAN.md`. Existing source, frozen baselines, receipts, and prior plan history remain intact.

## Mission

DualisCapax is not an IT team coordinating a website. It is one persistent information system whose capacity to absorb, examine, adapt, recover, and continue is built into its operation.

The website is an evolving public expression of that system, not a separate project that requires a person to manually keep it alive.

**Mission statement:** Perpetuality through built-in adaptation, under the Four and the evidence law.

No recurring human operator is assumed. Human authorship of the law and bounded authorization remain distinct from routine system operation.

## Corrected system boundary

1. **User-assigned Local Drive — primary custody boundary.** Preserve originals, source identity, version history, manifests, permissions, and recoverable copies. The user's assigned local storage is not to be silently replaced by a vendor account or a repository.
2. **Factory Bulletin Board — absorption and coordination surface.** Receive authorized changes, maintain the current-state instruction, expose unresolved work, and publish receipts. Historical board events remain preserved; current-state memos do not overwrite history.
3. **DCCP — native communication path.** Participating systems exchange messages, requests, acknowledgements, and evidence without requiring every participant to use GitHub. DCCP runtime status must be tested; its architectural role is not proof of a live connection.
4. **SYNC — canonical-state reconciliation.** Compare source, custody, working state, and acknowledgements; detect divergence; never resolve ambiguity by silently choosing a winner.
5. **Swarms — distributed adaptive execution.** Existing agents and workflows cooperate through shared state and bounded capabilities. Lanes are functions within one organism, not separate departments or an IT team.
6. **Project adapters — replaceable execution surfaces.** GitHub Actions, a local runner, Kubo, a web host, or another provider may execute a permitted task. None becomes the universal source of truth or a mandatory law of the architecture.
7. **Website — persistent public surface.** Rebuildable from preserved source and assets, tested before release, observable after release, and recoverable to a known-good version.

## Existing machinery found in the repository

Read-only inspection of `digenova77-ui/dualiscapax-landing` on `main` found the following source-level components:

- `.github/workflows/swarm_six_hour.yml`: scheduled six-hour swarm/epoch workflow. It refills cues, runs the swarm runner, adversarial sentry, and sector autonomy agents, then records ledgers. Its own comments explicitly say it is **not a lander publish**; `LIVE_ACTUATORS=false` and `DUALIS_TARGET=STUB`.
- `.github/workflows/swarm_lane_core.yml` and `swarm_lane_seal.yml`: scheduled cue-refill lanes with backoff/dispatch logic. Their comments state actuators false and no lander publish.
- `.github/workflows/factory_workers.yml`: scheduled factory health/receipt tick; records a registry/mesh check and explicitly refuses fake consensus.
- `.github/workflows/swarm_runner.yml`: demoted; manual archaeology only, not the active perpetual schedule.
- `.github/workflows/oidc-auth.yml`: Cloudflare Worker deployment is a separate gated path, conditional on `CF_DEPLOY_ENABLED=true` and GitHub Actions secrets.
- `authority.html`: current public authority language says a swarm writes but does not land; the holder retains the final switch.
- `docs/ops/AUTOMATION_EXCELLENCE_CHECKLIST.md` and the existing Diamond-Floor plan still require per-production approval and list Cloudflare deployment as a gated/deferred rail.

These are source declarations, not proof that scheduled runs are currently healthy, that the bulletin board is connected, that Local Drive absorption is running, or that the public website is being updated. Workflow run receipts, board connectivity, storage permissions, and live-site observations remain to be examined.

## Perpetual operating cycle

The target cycle is continuous and event-driven, with scheduled watchdogs as recovery backstops—not a person repeatedly invoking work:

1. **Absorb:** detect new or changed authorized material from Local Drive, Factory Bulletin Board, DCCP, and project sources.
2. **Identify:** preserve source, author/origin, timestamp, version, digest, custody, and permission scope.
3. **Reconcile:** SYNC compares incoming material with canonical state and historical records. Conflicts remain visible; no silent overwrite.
4. **Decompose:** swarms form bounded work units from the current-state board. Duplicate work is idempotently detected.
5. **Adapt:** agents repair, extend, or regenerate derived artifacts on isolated working copies/branches while originals remain immutable.
6. **Examine:** independent checks run against exact inputs and outputs: tests, links, manifests, browser rendering, security boundaries, and the Proof-Landing / round-trip protocol where applicable.
7. **Reconcile again:** results and failures return to the board; only evidence-backed state changes are acknowledged.
8. **Release:** the release engine publishes only within a standing, narrowly scoped authorization envelope. No credential or provider outage may be bypassed; work is preserved and queued or moved to an already authorized alternative.
9. **Observe and recover:** post-release checks compare expected and served artifacts; failures trigger rollback or quarantine, preserve the failed evidence, and reopen repair work.
10. **Persist:** append event receipts, hashes, version links, and recovery checkpoints to the custody boundary.

## Swarm model — one organism, not an IT team

The swarm is a cooperative, adaptive system with functional capabilities, not a set of human departments:

- **Absorption capability:** watches permitted sources and detects changes.
- **Provenance capability:** records origin, custody, identity, and version.
- **Reconciliation capability:** detects divergence, duplication, stale manifests, and conflicting claims.
- **Build/adaptation capability:** creates candidate repairs on copies.
- **Adversarial examination capability:** tests the candidate and challenges false success.
- **Persistence/recovery capability:** retains event history, known-good releases, and recovery instructions.
- **Publication capability:** acts only within granted release scope and records what was actually served.

Agents may collaborate, specialize, and reassign work. No agent may broaden its own permissions, fabricate a missing credential, erase a failed attempt, certify its own unexamined result, or convert a proposal into an implementation claim.

## Granular authority and custody

Permissions attach to specific operations and scopes, not to a single all-powerful bot credential:

- read/absorb;
- compare/reconcile;
- create candidate copy;
- run tests;
- append receipt;
- promote to a candidate release;
- publish to a named target;
- rollback a named release;
- change DNS, identity, secrets, or custody policy.

A missing credential is a **capability failure**: report the exact missing permission, preserve work, retry only under bounded policy, and use an alternative only if it is already authorized. It is not permission to bypass access controls or halt unrelated local work.

Local Drive is the intended primary custody boundary. Its actual mount, watcher, permission model, replication, and recovery behavior have not been verified in this repository inspection.

## Release authority — remove recurring human operation without inventing authority

The target is **standing bounded authorization**, not a person clicking approve for every routine repair.

A standing policy must define in advance:
- allowed targets and file/path scopes;
- allowed change classes;
- maximum blast radius;
- mandatory independent tests;
- canary/preview and post-release verification;
- rollback conditions and retained known-good artifact;
- actions always excluded (e.g. changing the Four, identity/security roots, DNS ownership, secrets, custody roots, or expanding the authorization envelope).

Within that already granted envelope, routine safe releases should proceed autonomously. Outside it, the system must preserve the candidate and mark BLOCKED. The current repository still contains a human production-go gate; this addendum does **not** silently revoke that existing lock. A separate explicit policy transition is required before any autonomous production actuator is enabled.

## Provider independence

Cloudflare is an adapter, not the mission. The website must be buildable and recoverable without treating Cloudflare as a foundational dependency. The current `oidc-auth.yml` Cloudflare path remains gated and is not evidence of a working token or live deployment.

Evaluate already available, authorized serving paths (including local/self-hosted or Kubo-backed options) against:
- reproducible artifact identity;
- durable custody and independent retrieval;
- public availability and cache behavior;
- domain and TLS control;
- rollback and recovery;
- permission and credential requirements.

Do not introduce a new provider merely to replace a missing token. Do not claim provider independence until an actual end-to-end path is built and tested.

## Acceptance gates

The mission is not complete until evidence establishes all of the following:

1. Local Drive source absorption is running with granular permissions and immutable originals.
2. Factory Bulletin Board receives and maintains current-state instructions while preserving historical events.
3. DCCP messages and SYNC acknowledgements are observed end to end, including conflict and disconnection cases.
4. Swarm jobs run from real triggers, persist state across restarts, detect duplicates, recover interrupted work, and retain failed receipts.
5. Candidate website repairs are built from the canonical source, not hand-copied or inferred from a stale mirror.
6. Independent checks reproduce artifact digests and test results from raw artifacts.
7. Browser rendering, links, dependencies, and required runtime behavior are checked against the exact candidate.
8. The release path operates under a recorded bounded authorization and can roll back without human intervention for routine in-scope failures.
9. Post-release observation proves what was actually served.
10. The complete cycle survives a simulated provider outage and a controlled loss/recovery test without loss of original evidence.

## Current status — do not promote

| Capability | Status |
|---|---|
| Existing swarm workflow definitions | PRESENT IN REPOSITORY |
| Six-hour epoch/ledger workflow | CONFIGURED IN SOURCE; RUN HEALTH UNKNOWN |
| Factory health receipt workflow | CONFIGURED IN SOURCE; LIVE CONNECTIVITY UNKNOWN |
| Perpetual end-to-end absorption | NOT VERIFIED |
| Local Drive assigned custody integration | NOT VERIFIED |
| Factory Bulletin Board live absorption | NOT VERIFIED |
| DCCP end-to-end messaging | NOT VERIFIED |
| SYNC end-to-end reconciliation | NOT VERIFIED |
| Swarm adaptation of website source | NOT VERIFIED |
| Independent browser/release examination | NOT VERIFIED |
| Provider-independent public serving | NOT BUILT / NOT VERIFIED |
| Standing bounded production authorization | NOT ESTABLISHED |
| Live website update from swarm | NOT VERIFIED |
| `PROOF_LANDED` | FALSE |

## Immediate examination order

1. Read the current Factory Bulletin Board instruction and historical event chain; verify its canonical location and permissions.
2. Inspect the actual Local Drive assignment and determine whether a persistent watcher/absorption process exists.
3. Inspect DCCP and SYNC source plus their latest receipts; distinguish code presence from live operation.
4. Inspect current swarm workflow runs and receipts; determine which lanes execute, which are stubs, and what state persists between runs.
5. Trace the website's canonical source to its current served artifact and identify the exact missing propagation edge.
6. Produce a read-only gap map with source evidence and exact missing primitives.
7. Build the smallest append-only repair on an isolated candidate; run the full examination before any release-policy transition.

**No existing workflow is deleted or reactivated by this document. No token is requested or changed. No website is deployed. No production lock is removed. No evidence grade is promoted by this plan.**

The Four remain the law. The swarm is the adaptive machinery. Perpetuality is the demonstrated ability to absorb, preserve, examine, adapt, recover, and continue.


---

## Read-only integration trace — 2026-12-21

**Examination type:** repository-source and available workflow-run inspection.  
**Mutation scope:** documentation only; no workflow, runtime, credential, storage, or production state changed.

### Observations

1. **Swarm execution remains bounded to internal work.** The six-hour workflow sets `LIVE_ACTUATORS=false` and `DUALIS_TARGET=STUB`, explicitly refuses a lander publish, runs the swarm runner/sentry/sector agents, and commits epoch ledgers. The core and seal lanes refill cues and can dispatch follow-on runs, but also set actuators false and do not publish. The factory tick runs a STUB mesh guard and records a receipt; it does not absorb the Factory Bulletin Board or build the website.

2. **DCCP evidence is not the mission-level communication path.** The repository's `handshake/FRONT-INTERFACE.md` describes a .com-to-.ai WebAuthn/API hand-off. It explicitly records that the live .ai server was not changed and that the telemetry wire was NOT LIVE when documented. This is a protocol/interface specification, not evidence of native DCCP messaging among participating systems.

3. **Bulletin Board bridge not located in this repository at the expected paths.** Read attempts for `.github/workflows/bulletin-handoff.yml`, `read_bulletin_board.py`, and `scripts/read_bulletin_board.py` returned NOT_FOUND. Repository searches for `bulletin-handoff`, `read_bulletin_board`, and `Google Drive bulletin` did not surface an implementation. This is a bounded repository finding only; it does not establish that the bridge is absent from another repository, local drive, or external runtime.

4. **SYNC implementation not established.** Repository searches for `SYNC canonical state`, `sync_state`, and `canonical_state` did not identify an end-to-end reconciliation service or live acknowledgement receipts. Search results included unrelated uses of the word "sync". No claim is made that SYNC does not exist outside this repository.

5. **Workflow-run evidence is insufficient to grade the swarm schedule.** A commit-scoped scheduled-run query for the latest mission-plan commit returned no runs. A query against the older baseline commit returned scheduled "Residual Pulse" runs, including successful runs, plus older startup failures for an unidentified workflow ID. The returned run evidence did not establish execution of `swarm_six_hour.yml`, the core/seal lanes, or `factory_workers.yml`. This query is not a repository-wide workflow-run inventory and cannot prove that no such runs exist.

### Current integration gap map

| Handoff | Evidence located | Grade |
|---|---|---|
| Local Drive → Factory Bulletin Board | No watcher/bridge inspected; assigned custody remains an architectural declaration | UNKNOWN |
| Factory Bulletin Board → DCCP | No live board-to-DCCP message or acknowledgement inspected | UNKNOWN |
| DCCP → SYNC | Existing DCCP document is a separate WebAuthn/API hand-off; native system messaging not demonstrated | NOT ESTABLISHED |
| SYNC → Swarms | No canonical reconciliation receipt or dispatch binding inspected | UNKNOWN |
| Swarms → website candidate | Existing swarm jobs write internal ledgers; no website adaptation step in inspected workflows | NOT IMPLEMENTED IN INSPECTED WORKFLOWS |
| Candidate → verification | Adversarial/internal checks exist; website artifact/browser verification in the swarm path not demonstrated | NOT ESTABLISHED |
| Verification → authorized publication | Separate gated Cloudflare rail exists; swarm path explicitly refuses publication | BLOCKED BY CURRENT AUTHORITY/IMPLEMENTATION |
| Publication → persistence/recovery | No end-to-end served-artifact receipt and recovery test inspected | UNKNOWN |

### Next smallest examination

Do not reactivate or rewrite workflows yet. First identify the actual canonical Factory Bulletin Board location and the repository or local runtime containing its reader/watcher; retrieve its source and latest receipts. Then locate the DCCP and SYNC implementations by their actual deployment identity, not by assumed filenames. Only after those source identities are reconciled should the swarm dispatch and website-candidate edges be traced.

**Result:** the immediate blocker is not merely a missing Cloudflare token. The inspected GitHub swarm workflows have no demonstrated input bridge from the shared board and no demonstrated website candidate/release loop. The next repair target is the existing absorption-to-dispatch connection, not a new website project or a new swarm.

**No implementation status is promoted.** `PERPETUAL_OPERATION = NOT VERIFIED`; `AUTONOMOUS_PUBLICATION = NOT ENABLED`; `PROOF_LANDED = FALSE`.
