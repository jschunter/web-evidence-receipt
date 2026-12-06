# web-evidence-receipt

**A small, open JSON format for third-party evidence of what a URL returned at a moment in time.**

A *web evidence receipt* is produced by a **witness**: a party that fetches a public URL itself, records the response, signs the record, and anchors a hash of it somewhere append-only and public (a blockchain, a transparency log, a TSA token). Anyone holding the receipt can later verify, offline and without trusting the witness, that the record is unchanged since the anchor and that the witness vouched for it.

The format is deliberately minimal: one manifest object, one hash, one signature, one anchor. It is implementation-neutral; the anchor section is extensible so different witnesses can anchor on different ledgers.

- **Spec:** [SPEC.md](SPEC.md)
- **Reference implementation:** [witnessd](https://witnessd.vip) emits receipts in this format (`"format": "witnessd-certificate-v1"` is a conforming profile). Example live receipt: https://witnessd.vip/api/certificate/ws_aa0670da7aede610de339dcd
- **Reference verifier:** [`verify.mjs`](verify.mjs) — Node 18+, no dependencies, no network calls.

## Why a format

Evidence is only useful if someone other than the issuer can check it. A shared format means:

- an arbitrator, auditor or counterparty needs one verifier for receipts from any witness;
- two independent witnesses can attest to the same URL and their receipts can be compared mechanically;
- agents can be taught once how to read, store and verify a receipt.

## Status

Draft v1, December 2026. Feedback and alternative implementations welcome via issues. MIT.

## Related work (and how this differs)

- **WebProof** (IETF individual draft `draft-reilly-webproof-01`, Sept 2026): a *first-party* provenance record a publisher issues about its own resource, anchored via OpenTimestamps and archived via DOI. Complementary: WebProof says "the author vouches for this"; a web evidence receipt says "an uninvolved third party saw this." Both use canonical JSON (RFC 8785 JCS; this spec's canonicalization is JCS-compatible for the value types used).
- **Inference-notary services** (e.g. x402 notary MCPs): sign content *the agent submits*. Useful for proving an agent's own output existed; they do not establish what a URL returned, because the submitter controls the bytes.
- **Signed-snapshot fetchers** (e.g. Arcaeon Verified Snapshot on Apify): a third party fetches and Ed25519-signs the capture, but time rests on the signer's clock and key. A receipt adds the anchor section so time is proven by an independent system, and keeps the archived body available to parties other than the requester.

The format is meant to let all of these coexist: a verifier that understands receipts can accept records from any conforming witness and compare two witnesses' records of the same URL.
