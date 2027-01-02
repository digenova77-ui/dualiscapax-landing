# Relay gateway payload allowlisting and minimal transport protocol

## 1. Purpose

This protocol defines how a relay gateway verifies that a request is authorized, minimal, correctly addressed, fresh, and safe to forward. The relay is a transport substrate. It does not become an identity authority, expand consent, retain raw payloads, or choose a new destination.

The protocol applies to GitHub Actions bridges, Vultr relay services, browser proof bridges, connector adapters, and any future transport between the sandbox and an external service.

## 2. Roles

| Role | Responsibility | Authority limit |
|---|---|---|
| **Sandbox policy issuer** | Creates the signed request envelope and records consent/scope | May authorize only the declared operation and fields |
| **Relay gateway** | Validates, forwards, minimizes, and returns a bounded response | May not broaden fields, destination, retention, or mutation capability |
| **Destination adapter** | Calls the named external API using its own least-privilege credential | May not accept undeclared operations or return raw upstream data |
| **Evidence sink** | Stores a bounded receipt or health result | May not store the raw request, secret, or unrestricted response |

A valid transport request does not prove legal identity or personhood. It proves only that an authorized sandbox policy issued a request matching the configured protocol.

## 3. Request envelope

Every request must be an authenticated envelope with a fixed schema version:

```json
{
  "schema": "dualis.relay-request/1",
  "request_id": "uuid",
  "issued_at": "2027-01-02T00:00:00Z",
  "expires_at": "2027-01-02T00:05:00Z",
  "audience": "vultr-inventory",
  "operation": "inventory",
  "consent_ref": "consent:hash-or-id",
  "scope": "both",
  "fields": ["instances.id", "instances.region", "instances.status"],
  "data_class": "S1",
  "nonce": "base64url-random",
  "proof": {
    "algorithm": "Ed25519",
    "key_fingerprint": "sha256:...",
    "signature": "base64url-signature"
  },
  "payload": {}
}
```

### Required envelope checks

The relay must reject the request unless all checks pass:

1. `schema` is an explicitly supported version.
2. `request_id` is a valid unique identifier and has not been seen before.
3. `issued_at` and `expires_at` are valid, bounded, and within the configured clock-skew window.
4. `expires_at` does not exceed the maximum lifetime for the operation.
5. `audience` exactly matches the configured relay and destination binding.
6. `operation` is in the relay's static operation allowlist.
7. `consent_ref` resolves to an active consent record with the required scope.
8. `fields` are a subset of the operation's field allowlist.
9. `data_class` is permitted for that destination and operation.
10. `nonce` has sufficient entropy and has not been replayed.
11. The Ed25519 signature verifies against the approved public key fingerprint.
12. The signature covers the canonical envelope, including the destination, operation, scope, fields, expiry, nonce, and payload hash.
13. The payload validates against the operation's strict schema with unknown fields rejected.
14. The request contains no private key, API key, password, seed, bearer token, or raw credential field.

A single failed check produces a rejection; the relay must not partially forward the request.

## 4. Operation and field allowlists

Allowlist entries are configuration, not user-provided data. Each operation has a fixed definition:

```json
{
  "operation": "inventory",
  "audience": "vultr-inventory",
  "allowed_scopes": ["both", "toronto", "new_jersey", "ip"],
  "allowed_fields": [
    "instances.id",
    "instances.label",
    "instances.main_ip",
    "instances.region",
    "instances.status",
    "instances.power_status",
    "instances.server_status"
  ],
  "forbidden_fields": [
    "account.balance",
    "api_key",
    "ssh_private_key",
    "wallet.*",
    "token.*"
  ],
  "max_response_bytes": 65536,
  "retention": "14d",
  "mutations": false
}
```

The relay must compare the request against this static definition. It must not infer permission from a field name, UI label, natural-language instruction, or upstream API capability.

## 5. Minimal transport rules

### Request minimization

- Send only fields needed for the declared operation.
- Send the operation and scope as structured values, never as free-form commands.
- Use one destination per request; no fan-out unless separately authorized for each destination.
- Do not forward browser cookies, Authorization headers from another service, filesystem paths, environment dumps, or arbitrary headers.
- Do not accept a payload that contains an embedded URL, callback, shell command, SQL fragment, or executable code.

### Destination binding

The relay resolves `audience` to a configured destination identifier. The request cannot supply or override the destination URL. Redirects are disabled or restricted to an explicit allowlist. DNS resolution, IP range, TLS certificate, and endpoint path are checked according to the adapter's policy.

### Credential handling

Destination credentials are injected only inside the destination adapter. They are never placed in the request envelope, response, artifact, webhook payload, or log. A relay credential may authorize one operation and one destination only.

### Response minimization

The adapter maps upstream data into a strict response schema. It must discard all fields not declared in the response allowlist before the response reaches the sandbox or evidence sink. Raw upstream responses remain in neither the relay log nor the artifact.

Example bounded response:

```json
{
  "schema": "dualis.relay-response/1",
  "request_id": "uuid",
  "audience": "vultr-inventory",
  "readOnly": true,
  "result": {
    "instances": [
      {
        "id": "instance-id",
        "region": "tor",
        "status": "active",
        "power_status": "running",
        "server_status": "running"
      }
    ]
  },
  "receipt": {
    "response_hash": "sha256:...",
    "completed_at": "2027-01-02T00:00:02Z"
  }
}
```

## 6. Verification sequence

```text
Receive envelope
   ↓
Check size, schema, and content type
   ↓
Check audience, operation, scope, expiry, nonce, and replay cache
   ↓
Verify consent and Ed25519 signature
   ↓
Validate exact request fields and payload schema
   ↓
Resolve fixed destination adapter
   ↓
Inject adapter credential inside the boundary
   ↓
Call upstream with timeout and no mutation capability
   ↓
Map response to strict allowlist
   ↓
Hash bounded response and create receipt
   ↓
Return minimal response
   ↓
Delete transient material and emit bounded audit event
```

No later stage may execute after an earlier validation failure.

## 7. Replay, timeout, and resource controls

- Maintain a bounded replay cache keyed by `(key_fingerprint, nonce, request_id)` until request expiry plus clock skew.
- Enforce maximum envelope bytes, payload bytes, response bytes, execution time, and redirect count.
- Use idempotency keys for every upstream operation. Inventory and health operations must be read-only and safe to retry.
- Retry only transient transport failures, never authorization failures, schema failures, signature failures, or policy denials.
- Rate-limit by approved identity fingerprint and destination.
- Cancel downstream work when the request expires or the caller disconnects.
- Do not queue a request beyond its expiry window.

## 8. Audit and retention

The relay may record a bounded audit event containing:

- request ID;
- schema version;
- key fingerprint, not private material;
- audience and operation;
- consent reference;
- scope;
- decision: accepted or rejected;
- rejection class, without secret-bearing payloads;
- response hash;
- timestamps and latency;
- adapter version.

It must not record the raw request, raw response, API headers, credentials, browser identifiers, unrestricted user data, or full payloads. Audit events use the declared storage class and retention policy. S0 material is cleared after completion; S1 evidence follows its explicit retention; S2 receipts require a purpose and revocation path; S3 material remains outside the relay log.

## 9. Fail-closed rules

Reject and do not retry when:

- the sandbox identity or signature is unknown;
- consent is absent, expired, revoked, or too broad for the operation;
- the audience, destination, operation, scope, or field set is not exact;
- a field or payload is unknown, malformed, oversized, or secret-bearing;
- the nonce or request ID is replayed;
- the upstream endpoint changes outside its allowlist;
- the adapter would need mutation authority for a read-only operation;
- response minimization or schema validation fails;
- retention, deletion, or evidence policy cannot be applied.

The only safe default on ambiguity is no forward, no retry, and no data expansion.

## 10. Verification test matrix

| Test | Expected result |
|---|---|
| Valid signed request with exact fields | Forward and return bounded response |
| Unknown field added to payload | Reject before forwarding |
| Expired request | Reject; no retry |
| Replayed nonce or request ID | Reject; no forwarding |
| Wrong audience or destination | Reject; no DNS/redirect fallback |
| Revoked consent reference | Reject; no forwarding |
| Signature over altered scope | Reject |
| API key placed in payload | Reject and redact rejection details |
| Upstream response contains extra fields | Strip extras before response/artifact |
| Upstream returns redirect | Reject unless destination is explicitly allowlisted |
| Timeout | Return bounded transport error; no raw upstream data |
| Relay restart | Sandbox identity and S2 receipts remain recoverable elsewhere |
| Relay compromise or health failure | Stop crossings, revoke credentials, quarantine bounded state |

## 11. Review gate

A relay implementation is not ready for online use until the operation definition, request/response schemas, key custody, consent record, destination binding, replay cache, retention policy, and negative test results are recorded. Until then, the path remains offline, disabled, or read-only.
