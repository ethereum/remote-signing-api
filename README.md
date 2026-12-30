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
