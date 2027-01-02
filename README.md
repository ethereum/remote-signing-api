# Ethereum remote signing APIs

**_Warning: Super fresh repo. Expect rapid iteration and breaking changes_**

API browser: [https://ethereum.github.io/remote-signing-api/](https://ethereum.github.io/remote-signing-api/)

## Outline
This repository outlines standard remote signing application programming interface (APIs) for communication between remote signers and Ethereum
validator clients.

Remote signing service allows validator clients to offload signing of validation duties (e.g  Attestations, BeaconBlocks) by managing security, slashing protection,
and key management.

The API is a REST interface, accessed via HTTP/HTTPS. This API should not be exposed directly to the public Internet and appropriate firewall rules should be
in place to restrict access only from validator clients. At the moment, only JSON is supported as return type.

The goal of this specification is to promote interoperability between various validator client implementations and remote signing services.

## Client support
| Validator Clients | Status    |
| ----------------- | --------- |
| Prysm             | Supported |
| Teku              | Supported |
| Lighthouse        | Supported |
| Nimbus            | Supported |
| Lodestar          | Supported |
| Vero              | Supported |

| Remote Signing Service | Status    |
| ---------------------- | --------- |
| Web3Signer             | Supported |

## leanXMSS attestations (draft)

A signer MAY hold whole leanXMSS keys beside BLS keys and sign attestations with them on the existing route. This adds
no request type, and nothing changes for BLS keys or BLS clients.

- `GET /api/v1/eth2/publicKeys` lists BLS keys, as before. `?scheme=leanxmss` lists leanXMSS keys instead, so a client
  that knows only BLS never receives a 40-byte key. A signer answers an unknown `scheme` with `400`. An older signer
  may ignore the parameter, so a client checks the width of every key it receives.
- `POST /api/v1/eth2/sign/{identifier}` with a leanXMSS key in the URL and an `ATTESTATION` request returns one
  leanXMSS signature. Other request types aren't defined for leanXMSS keys yet. A signer answers them with `400` for
  a leanXMSS key.

### Formats

leanXMSS as specified in [ethereum/lean-xmss](https://github.com/ethereum/lean-xmss) at `3b90ffe` (leanVM
`bindings-v0.25.0` and later):

| Item | Value |
|---|---|
| Public key | 40 bytes, `0x`-prefixed: the 20-byte public parameter `P`, then the 20-byte Merkle root |
| Signature | 2,264 bytes, `0x`-prefixed: the leaf index (4 bytes, big-endian), the randomizer, 80 chain values and 32 Merkle siblings |
| Message | 40 bytes: the attestation's 32-byte SSZ signing root, then 8 zero bytes |

A beacon node may report a leanXMSS key zero-padded to 48 bytes. That form belongs to the beacon API only; this API
uses the 40-byte key.

### The attestation request

The request is the existing `ATTESTATION` type with `fork_info`. For a leanXMSS key every field of `attestation` is
required: `slot`, `index`, `beacon_block_root`, and both the epoch and the root of `source` and `target`. The target
epoch must be the epoch of `slot`. The signer refuses an incomplete or inconsistent request with `400`.
`signingRoot`, when present, is the 32-byte signing root, compared as for BLS.

### What the signer guarantees

leanXMSS is stateful: each signature uses a leaf, and two different messages signed at one leaf can allow a forgery.
For a leanXMSS key the signer:

1. picks the leaf itself; no request carries a leaf, a randomizer or a bare root;
2. enforces slashing protection, as for BLS, and signs at most one message per leaf;
3. records the leaf and the message durably before it releases the signature;
4. answers an identical request with the same signature, or with a refusal if its protection now forbids it, and never
   uses another leaf because an earlier response was lost;
5. stops signing with that key if its state is uncertain.

Moving a key's history between signers is not part of this API.

### Responses and retries

| Status | Meaning | Client action |
|---|---|---|
| `200` | signed | |
| `400` | the request is wrong for this key | fix it; an unchanged retry fails again |
| `403` | the key is locked or disabled by policy | wait for an operator |
| `404` | unknown key | |
| `412` | refused by slashing protection or the leaf record | stop; this request will never be signed |
| `503` | a known, temporary condition, for example the signer is starting | retry the identical request later, honouring `Retry-After` |

An error response MAY carry `{"code": "...", "message": "..."}` for diagnosis. Codes are free-form, and a client acts
on the status. A timeout, a `500`, a dropped connection or a `503` from a proxy leaves the outcome unknown: the signer
may already have recorded the leaf. Retry only the identical request, within its deadline.

### Threshold shares (optional extension)

A signer MAY hold one share of a threshold leanXMSS key, with scheme `leanxmss-threshold-prawns-v0` (the threshold
keystore ERC draft). `publicKeys?scheme=leanxmss-threshold-prawns-v0` lists the group keys of its shares. A signer that
implements only whole keys ignores this section.

A share can't produce its part of a leanXMSS signature in one call, as a BLS share can. Each share first contributes
randomness for the leaf, which doesn't depend on the message, and only later opens its chains for the agreed message.
So two request types carry the two phases:

- **`PQ_THRESHOLD_RESERVE` (phase 1).** One signing instance per request: `instance_type` (`ATTESTATION` or
  `PAYLOAD_ATTESTATION`, a PTC vote), `slot`
  and `attempts`. The signer derives the leaf from its configuration and the slot, checks coverage and its record,
  binds the leaf to the instance durably, and returns one string of round-1 shares per attempt. It runs ahead of time,
  for example an epoch before the duty. The request carries no fork data, root or proof.
- **`PQ_THRESHOLD_SIGN` (phase 2).** The typed request of the instance (`ATTESTATION`, or
  `PAYLOAD_ATTESTATION_MESSAGE` for a PTC vote), the combined randomness `rho`, the leaf's
  `commitment_proof` and the `quorums`. The signer returns the leaf and one block per quorum.

A share refuses a single-call `ATTESTATION` with `400`, and a whole key refuses both threshold types with `400`.

**Scheme-specific encodings,** for `leanxmss-threshold-prawns-v0`:
- Each round-1 context is
  `SHA-256("threshold-leanxmss/v1" || group pubkey (40 bytes) || u8(code) || u64le(slot) || u32le(attempt))`, where
  the code is 1 for `ATTESTATION` and 6 for `PAYLOAD_ATTESTATION`. The signer derives it; no request carries a context.
- The leaf of a `PAYLOAD_ATTESTATION` instance is the key's PTC window leaf of the slot's epoch: the PTC class base plus
  the epochs since the key's start. A validator holds at most one PTC seat per epoch, so a second instance of that type
  in an epoch is refused with `412` (its leaf is bound). A key without a PTC range refuses the type with `400`
  (`NO_PTC_RANGE`).
- A quorum is a bitmask over 0-based share indices (bit i for share i, at most 16 shares). Each quorum has exactly
  `threshold` members, including the signer's share. Shares and blocks are 20 bytes per value.
- Phase 1 returns, per attempt, the share for every quorum that contains the signer's share, in ascending bitmask
  order.
- `commitment_proof` is the leaf's 20-byte commitment, the 32-byte rows root, then the SSZ branch to the cache's
  `hash_tree_root`. The signer verifies it against the root it holds for the key. It may be omitted only if the signer
  already holds the authenticated commitment for the leaf.

**The signer's order in phase 2:**
1. it checks the typed request against the instance bound in phase 1 (type, slot, target) and against slashing
   protection;
2. it checks the commitment proof, then `rho` against the commitment;
3. it checks the quorums: distinct, exactly `threshold` members, its own share included;
4. it records the leaf, the message and its retry inputs durably;
5. only then does it compute and return the blocks.

An identical request returns the same output. Another quorum for the same recorded message gets its own block. A
different message at a used leaf is refused with `412`.

**What the caller needs.** A caller packs each block with the share's zero-based index. The index comes from
deployment configuration (which signer holds which share of which group key), not from this API. How a coordinator
agrees on messages, chooses quorums and combines blocks is outside this API. For Ethereum distributed validators it is
specified in [distributed-validator-specs](https://github.com/ObolNetwork/distributed-validator-specs).

Errors use the same status split as above, with no new codes.

## Running API Browser Locally

To render the spec in a browser you will need an HTTP server to serve the `index.html` file.
Rendering occurs client-side in JavaScript, so no changes are required to the HTML file between
edits.

##### Python

```
python2 -m SimpleHTTPServer 8080
```

The API spec will render on [http://localhost:8080](http://localhost:8080).

##### NodeJs

```
npm install simplehttpserver -g

# OR

yarn global add simplehttpserver

simplehttpserver
```

The API spec will render on [http://localhost:8000](http://localhost:8000).

## Contributing

The API spec is linted for issues before PRs are merged.

To run the linter locally, install `spectral`:

```
npm install -g @stoplight/spectral

# OR

yarn global add @stoplight/spectral
```

and run with

```
spectral lint remote-signing-oapi.yaml
```

## Releasing

1. Create and push a tag

- Make sure `info.version` in `remote-signing-oapi.yaml` file is updated before tagging.
- CD will create github release and upload bundled spec file

2. Add release entrypoint in `index.html`

In SwaggerUIBundle configuration (inside index.html file), add another entry in "urls" field (SwaggerUI will load first item as default).
Entries should be in the following format (replace `<tag>` with the real tag name from step 1):

  ```javascript
  {url: "https://github.com/ethereum/remote-signing-api/releases/download/<tag>/remote-signing-oapi.yaml", name: "<tag>"},
    ```
