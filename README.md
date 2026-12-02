# algovoi-journey-ref

[![PyPI](https://img.shields.io/pypi/v/algovoi-journey-ref)](https://pypi.org/project/algovoi-journey-ref/) [![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](./LICENSE)

Content-addressed journey references for the AlgoVoi substrate: bind a whole
multi-agent task (its hops, the delegations between them, and a closed outcome)
into one reference that recomputes from its own bytes.

```
journey_ref = "sha256:" + SHA-256(JCS(RFC 8785)({ delegations, hops, journey_outcome }))
```

`hops` and `delegations` are ordered lists of `"sha256:"`-prefixed refs;
`journey_outcome` is one of `COMPLETE`, `PARTIAL`, `ABORTED`. Construction and
tamper-detection only, fully offline: any change to the envelope changes the ref.

## Install

```
pip install algovoi-journey-ref
```

## Use

```python
from algovoi_journey_ref import journey_ref, tamper_detected

ref = journey_ref({
    "hops": ["sha256:" + "a" * 64],
    "delegations": [],
    "journey_outcome": "COMPLETE",
})
assert not tamper_detected(ref, {"hops": ["sha256:" + "a" * 64],
                                 "delegations": [], "journey_outcome": "COMPLETE"})
```

## Wiring into Keystone

A journey binds Keystone decisions by reference. Each hop is a decision or execution
reference your decision layer already computes, and the delegations between agents are
`algovoi-delegation-ref` references. `journey_ref` folds an ordered list of those hop
references, the delegation references, and a closed outcome into one reference, so
verifying a single `journey_ref` proves the whole task and recomputes from its own bytes.

This package is construction and tamper-detection only. The end-to-end proof (identity
and authority continuity, scope never widened, nothing under a revoked grant, no hop
omitted) is a separate AlgoVoi component, the commercial Orchestrator.

Apache-2.0. Byte-identical to the TypeScript twin.

## Related

<!-- related:begin -->
Part of the AlgoVoi **identity** category — [browse the identity category](https://github.com/chopmob-cloud?tab=repositories&q=topic%3Aidentity).

- [`algovoi-keystone`](https://github.com/chopmob-cloud/algovoi-keystone): the Keystone L2 SDK for building, governing and verifying agent actions
- [`algovoi-delegation-ref`](https://github.com/chopmob-cloud/algovoi-delegation-ref): content-addressed delegation references for Keystone
- [`algovoi-revocation-ref`](https://github.com/chopmob-cloud/algovoi-revocation-ref): content-addressed revocation envelopes for Keystone
- [`algovoi-jcs-conformance-vectors`](https://github.com/chopmob-cloud/algovoi-jcs-conformance-vectors): Conformance vector sets for JCS RFC 8785 canonicalisation across x402, AP2, A2A, MPP receipt anchor sets
- [`algovoi-key-credential-binding`](https://github.com/chopmob-cloud/algovoi-key-credential-binding): RFC 9421 key-to-credential binding: reference verifier and conformance vectors (Python + TypeScript)
- [`algovoi-keystone-alias`](https://github.com/chopmob-cloud/algovoi-keystone-alias): Keystone L2 alias layering over the RFC 8785 JCS substrate: resolve @aliases to concrete refs, then canonicalize
- [`algovoi-multi-chain-wallet-auth`](https://github.com/chopmob-cloud/algovoi-multi-chain-wallet-auth): Multi-chain wallet authentication primitives (EVM/Algorand/VOI/Solana/Stellar/Hedera/Tempo/ARC)
- [`algovoi-rfc9421-a2a`](https://github.com/chopmob-cloud/algovoi-rfc9421-a2a): A2A per-message signing adapter binding the AlgoVoi RFC 9421 signer/verifier/keyid resolver to the A2A message envelope
<!-- related:end -->
