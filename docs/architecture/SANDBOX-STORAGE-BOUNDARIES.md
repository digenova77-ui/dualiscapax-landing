# DualisCapax sandbox and storage boundaries

## Purpose

This document defines the trust boundaries for the DualisCapax runtime. It separates the user-authorized sandbox identity from disposable compute, CI runners, Vultr relays, browser state, and durable records.

The model treats personhood language as an application-level identity convention. It does not make a legal-personhood claim, transfer ownership, or grant an automated agent authority over a person, account, or infrastructure.

## Authority order

```text
User-authorized Unity ID / sandbox identity
                    │
                    │ policy, consent, identity state
                    ▼
             Local or managed sandbox
                    │
                    │ explicit, allowlisted relay
                    ▼
      GitHub Actions runner / Vultr instance
                    │
                    │ transport and computation only
                    ▼
             External services
```

The sandbox is the primary policy boundary. GitHub runners and Vultr instances are replaceable execution substrates. They are not the source of identity, the owner of durable memory, or a personhood landlord.

## Trust zones

| Zone | Role | May hold | Must not hold |
|---|---|---|---|
| **Sandbox identity zone** | User-authorized identity, consent, policy, provenance decisions | Identity references, public fingerprints, consent records, signed manifests, encrypted durable state | Unbounded raw device data, plaintext father seeds, unattended credentials |
| **Browser/UI zone** | Local verification and presentation | Public receipts, verification results, ephemeral input state | Private signing keys, raw secret material sent to a server, unrestricted telemetry |
| **GitHub Actions zone** | Short-lived read-only orchestration | Ephemeral environment secrets, sanitized inventory artifact, run logs and summaries | Permanent identity state, private seed keys, raw API dumps, mutation credentials |
| **Vultr relay zone** | Optional infrastructure inventory, host probe, or application relay | Only data explicitly sent by an allowlisted flow; local service state needed for operation | Authority over identity, unrestricted user data, private father seeds, undeclared durable memory |
| **External connector zone** | Opt-in data source or destination | Connector-specific payloads under explicit consent and scope | All-user collection by default, silent connector activation, cross-connector data joining without consent |

A zone boundary is a control requirement, not a claim that a host is inherently trustworthy. Every crossing must be explicit, authenticated, allowlisted, logged, and revocable.

## Storage classes

### S0 — Ephemeral process state

Examples include shell variables, temporary files, runner workspaces, browser form values, and in-memory verification buffers. S0 data must be cleared as soon as the operation completes. It must not be uploaded as an artifact or included in logs.

### S1 — Short-lived operational evidence

Examples include the sanitized Vultr inventory artifact and GitHub step summary. S1 data contains only the fields required for health review. The current workflow retains the inventory artifact for 14 days. It is private repository evidence, not public website content.

### S2 — Durable provenance and consent records

Examples include public-key fingerprints, signed receipts, consent decisions, manifest hashes, and audit events. S2 records may be retained only with a defined purpose, access policy, integrity protection, and deletion or revocation procedure. A hash or fingerprint is not a private key and must never be used to reconstruct one.

### S3 — Secrets and signing material

Private keys, API keys, webhook URLs, passwords, recovery codes, and father seeds belong in an approved secret store or offline custody. They must not be committed, placed in artifacts, printed, transmitted to the browser UI, or copied into Vultr inventory output. Father-seed private keys remain offline; only authorized public fingerprints and signatures may cross a boundary.

## Allowed data flow

```text
Sandbox policy decision
  → explicit consent and allowlist
  → minimal request
  → ephemeral runner or relay
  → sanitized result
  → bounded evidence store
  → revocable notification
```

The default is offline or local operation. Online proof, connector activation, telemetry, and webhook notification are opt-in. A scheduled inventory run is an infrastructure health check, not a general ingestion channel.

## Prohibited data flow

The following are outside the architecture:

- silent collection of all phone, device, browser, or user data;
- treating a Vultr host or GitHub runner as the identity authority;
- storing private seeds or API keys in source, artifacts, logs, browser storage, or chat;
- sending raw API responses to a webhook or public endpoint;
- using a health-check credential for deployment, billing, DNS, firewall, wallet, or token mutation;
- granting a connector access broader than its recorded consent scope;
- treating durable memory as an excuse to defeat deletion, revocation, privacy, or retention controls.

## Current Vultr control-plane mapping

The read-only workflow follows these boundaries:

1. `VULTR_API_KEY` is environment-scoped and never printed.
2. The runner queries metadata only and sets `mutations: []` in the derived evidence.
3. The inventory artifact is sanitized and retained for 14 days.
4. `check_vultr_health.py` receives only the derived inventory JSON.
5. An optional webhook receives only degraded-instance health rows.
6. The workflow has no write permission or mutation job.
7. Scheduled runs use both-region inventory and do not run SSH verification.
8. The Vultr host remains an optional relay or monitored specimen, not the durable identity store.

## Required review questions

Before adding a connector, daemon, memory store, or deployment rail, record:

1. Which zone owns the data and which zone merely processes it?
2. What exact fields cross the boundary?
3. What consent or authorization permits the crossing?
4. What is the storage class: S0, S1, S2, or S3?
5. What is the retention period and deletion/revocation path?
6. Which credential can perform the operation, and is it least-privileged?
7. What evidence proves the operation without retaining raw payloads?
8. How does the system fail closed when consent, identity, schema, or host safety is absent?

Until these questions have recorded answers, the feature remains offline, disabled, or read-only.
