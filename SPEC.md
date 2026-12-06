# Web Evidence Receipt — Specification, draft v1

## 1. Terms

- **Witness**: the party that performs the fetch and issues the receipt.
- **Receipt**: the JSON document defined here.
- **Manifest**: the witnessed facts about one HTTP fetch.
- **Anchor**: an independently checkable proof that the manifest's hash existed at or before a point in time.

## 2. Document

A receipt is a JSON object with these top-level members:

| Member | Type | Required | Meaning |
|---|---|---|---|
| `format` | string | yes | Identifier of the profile, e.g. `"witnessd-certificate-v1"`. Verifiers MUST reject unknown formats they cannot interpret. |
| `manifest` | object | yes | See §3. |
| `leaf_hash` | hex string (64) | yes | `SHA-256(canonical_json(manifest))`, see §4. |
| `signature_ed25519_b64` | base64 string | yes | Ed25519 signature over the raw 32 bytes of `leaf_hash`, by the key in `manifest.witness`. |
| `anchor` | object or null | yes | See §5. `null` means not yet anchored; verifiers MUST treat an unanchored receipt as proving nothing about time. |

Additional members MAY be present (e.g. `verify_hint`); verifiers MUST ignore members they do not understand.

## 3. Manifest

| Member | Type | Required | Meaning |
|---|---|---|---|
| `v` | integer | yes | Manifest version, `1`. |
| `id` | string | yes | Witness-assigned identifier of this snapshot, unique within the witness. |
| `url` | string | yes | The URL requested. |
| `final_url` | string | yes | The URL that produced the recorded response after redirects. |
| `redirects` | array of strings | yes | Intermediate URLs, in order; empty if none. |
| `fetched_at` | RFC 3339 UTC timestamp | yes | When the witness completed the fetch, by the witness's clock. |
| `status` | integer | yes | HTTP status code received. |
| `headers` | object | yes | Response headers as received, lower-cased names. Witnesses MAY omit hop-by-hop headers and MUST NOT add headers. |
| `content_type` | string or null | yes | Media type of the body. |
| `body_sha256` | hex string (64) | yes | SHA-256 of the exact response body bytes. |
| `body_bytes` | integer | yes | Length of the body in bytes. |
| `tls` | object or null | yes | TLS details of the connection if recorded (`{ "issuer", "subject", "valid_from", "valid_to", "fingerprint_sha256" }`), else `null`. |
| `witness` | object | yes | `{ "service": <URL>, "pubkey_spki_b64": <base64 SPKI DER>, "alg": "ed25519", "leaf": "sha256(canonical-json(manifest))" }` |

The body itself is **not** part of the receipt. Receipts are designed to be publishable without republishing content; the witness MAY offer the body to authorised parties, and a holder of the body can verify it against `body_sha256`.

## 4. Canonical JSON

`canonical_json(x)` is the UTF-8 serialization with:

- object members sorted by key (byte order of the UTF-16 code units, i.e. JavaScript default sort of the key strings);
- no whitespace;
- strings and numbers serialized as by ECMAScript `JSON.stringify` (this matches RFC 8785 JCS for the value types a manifest contains);
- arrays in their given order.

This is the serialization produced by the reference `canon()` function in `verify.mjs`. Witnesses MUST compute `leaf_hash` from exactly this serialization of `manifest`.

## 5. Anchor

| Member | Type | Required | Meaning |
|---|---|---|---|
| `chain` | string | yes | Anchor system identifier, e.g. `"base"`, `"ethereum"`, `"bitcoin"`, `"rfc3161"`, `"sigstore-rekor"`. |
| `merkle_root` | hex string (64) | yes | Root that was anchored. |
| `leaf_index` | integer | yes | Position of this leaf in the batch. |
| `proof` | array of `{ "hash": hex, "side": "left" \| "right" }` | yes | Sibling hashes from leaf to root. Empty when the batch has one leaf (root = leaf). |
| `count` | integer | no | Number of leaves in the batch. |
| `batch_id` | any | no | Witness-local batch reference. |
| `anchored_at` | RFC 3339 UTC | no | When the anchor was published, as observed by the witness. The authoritative time is the anchor system's own (block timestamp, TSA time). |
| `tx_hash` | string | for ledger anchors | Transaction containing the root. |
| `calldata_format` | string | for ledger anchors | How the root appears in the transaction data. The witnessd profile uses `0x77746e7331<merkle_root>`: the ASCII tag `wtns1` followed by the 32-byte root. |
| `token` | base64 | for RFC 3161 anchors | The timestamp token over `merkle_root`. |

Merkle fold: starting with `h = leaf_hash`, for each proof step `h = SHA-256(side == "left" ? step.hash ‖ h : h ‖ step.hash)` (byte concatenation of the raw 32-byte values). The result MUST equal `merkle_root`.

## 6. Verification procedure

A verifier with a receipt and network access to the anchor system (but **not** to the witness) performs:

1. Parse; check `format` is understood.
2. Compute `SHA-256(canonical_json(manifest))`; it MUST equal `leaf_hash`.
3. Verify `signature_ed25519_b64` over the 32 raw bytes of `leaf_hash` with `manifest.witness.pubkey_spki_b64`.
4. If `anchor` is `null`, stop: integrity and origin are established, time is not.
5. Fold `leaf_hash` through `anchor.proof`; it MUST equal `anchor.merkle_root`.
6. Check the anchor against its system: for a ledger, fetch transaction `tx_hash` and confirm its input data matches `calldata_format` with `merkle_root` substituted; take the block timestamp as the proven upper bound on when the manifest existed.
7. Optionally, if the body is available, check `SHA-256(body) == manifest.body_sha256`.

A receipt that passes 1–6 proves: *the witness identified by that public key vouched for this manifest, and the manifest existed unchanged no later than the anchor's time.*

## 7. What a receipt does not claim

A receipt does not assert that the content is accurate, that other clients received the same response, or that the witness's clock (`fetched_at`) is correct beyond the bound given by the anchor. Legal weight is a matter for the jurisdiction and the parties; the format makes no legal claim.

## 8. Profiles

A profile fixes `format`, the anchor `chain`, the calldata or token format, and the witness identity. Registered profiles:

| `format` | Witness | Anchor |
|---|---|---|
| `witnessd-certificate-v1` | https://witnessd.vip | Base, `0x77746e7331<root>`, hourly batches |

To register a profile, open a pull request adding a row and a link to a live example receipt.
