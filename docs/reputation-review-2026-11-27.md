# Domain reputation review — 2026-11-27

**Status: prepared, not submitted.**

This file records the evidence and copy-paste drafts for the MetaMask and
Blockaid false-positive reviews. No public issue and no Blockaid report have
been filed yet. Submit only after the reporter approves the public text and
supplies the exact warning capture and Blockaid contact email.

## Public surfaces

Verified at `2026-11-27T22:04:23Z`.

| URL | Result |
| --- | --- |
| <https://inbytes.xyz/> | `200` HTML, `#0a0a0a` trust site |
| <https://inbytes.xyz/privacy> | `200` |
| <https://inbytes.xyz/security> | `200` |
| <https://inbytes.xyz/.well-known/security.txt> | `200` |
| <https://www.inbytes.xyz/> | `301` to `https://inbytes.xyz/`; path and query preserved |
| <https://memory.inbytes.xyz/> | `200` |
| <https://memoria.inbytes.xyz/> | `200` |

The apex previously returned a GitHub Pages `404`. Cloudflare Pages now serves
the static trust site, and `www` permanently redirects to the apex.

## MetaMask dApp scanner evidence

Run:

```bash
curl -sS 'https://dapp-scanning.api.cx.metamask.io/v2/scan?url=https%3A%2F%2Finbytes.xyz'
curl -sS 'https://dapp-scanning.api.cx.metamask.io/v2/scan?url=https%3A%2F%2Fmemory.inbytes.xyz'
curl -sS 'https://dapp-scanning.api.cx.metamask.io/v2/scan?url=https%3A%2F%2Fmemoria.inbytes.xyz'
```

Results at `2026-11-27T22:04:23Z` (HTTP `200` for each request):

```json
{"hostname":"inbytes.xyz","recommendedAction":"BLOCK"}
{"hostname":"memory.inbytes.xyz","recommendedAction":"BLOCK"}
{"hostname":"memoria.inbytes.xyz","recommendedAction":"BLOCK"}
```

## Static-list check

The current `MetaMask/eth-phishing-detect` repository was cloned and searched:

- Commit: `f01e3f0ba6d883f915d669129ea5aec1185c13d6`
- Commit time: `2026-11-27 13:57:33 -0800`
- `src/config.json`: version `2`, tolerance `1`, fuzzylist `8`,
  whitelist `59`, blacklist `120768`
- No `inbytes.xyz` entry in `src/config.json`, and no `inbytes` match anywhere
  in the repository.
- The repository contains no `stalelist` file.
- Duplicate issue search: `repo:MetaMask/eth-phishing-detect inbytes.xyz` →
  **0 results** at `2026-11-27T22:04Z`.

Because the scanner still returns `BLOCK` while the static repository has no
matching entry, the verdict appears to come from a dynamic/reputation source
that requires review rather than a static list edit.

## Product and ownership facts

- Product: **Anthology** by InBytes, a local-first memory app.
- App: <https://memory.inbytes.xyz>
- Source code: <https://github.com/0xCryptonauta/anthology-fe>
- Factory contract: `0x82fefba6bdcbcc61d691e2b3887741bf05691a43` on Arbitrum One
- Block explorer:
  <https://arbiscan.io/address/0x82fefba6bdcbcc61d691e2b3887741bf05691a43>
- Local anthologies and memoirs are stored in browser `localStorage`; there is
  no Anthology account or InBytes-operated backend.
- On-chain publishing to Arbitrum is optional and user-initiated. Published
  content and the public wallet address are public and permanent.
- Anthology never asks for a seed phrase or private key.
- No independent audit or certification is claimed.
- Contact: GitHub Issues and GitHub Security Advisories. The domain has no email
  mailbox.
- DNS is managed in Cloudflare; a verification TXT record can be added if
  required.

## MetaMask submission draft — NOT SUBMITTED

- Form: <https://github.com/MetaMask/eth-phishing-detect/issues/new?template=02-blocklist-removal.yaml>
- Suggested title: `Review BLOCK verdict for inbytes.xyz and its subdomains`
- Duplicate checkbox: **checked** (search above returned zero results)

Domains field:

```text
https://inbytes.xyz/
https://memory.inbytes.xyz/
https://memoria.inbytes.xyz/
```

Rationale field:

```text
The domains are being incorrectly classified as malicious. The apex previously
returned a GitHub Pages 404; it now serves a static, no-JavaScript trust site
with product, source, contract, privacy, security, and contact information:
https://inbytes.xyz/

Live surfaces:
- https://inbytes.xyz/ (200)
- https://inbytes.xyz/privacy (200)
- https://inbytes.xyz/security (200)
- https://inbytes.xyz/.well-known/security.txt (200)
- https://www.inbytes.xyz/ -> 301 to https://inbytes.xyz/
- https://memory.inbytes.xyz/ (200)
- https://memoria.inbytes.xyz/ (200)

Scanner responses at 2026-11-27T22:04:23Z (HTTP 200):
{"hostname":"inbytes.xyz","recommendedAction":"BLOCK"}
{"hostname":"memory.inbytes.xyz","recommendedAction":"BLOCK"}
{"hostname":"memoria.inbytes.xyz","recommendedAction":"BLOCK"}

The current MetaMask/eth-phishing-detect repository (commit f01e3f0) has no
inbytes.xyz entry in src/config.json and no inbytes match in the repository.
There is no duplicate issue for inbytes.xyz.

Product: Anthology by InBytes, a local-first memory app. Source:
https://github.com/0xCryptonauta/anthology-fe. Production factory contract:
0x82fefba6bdcbcc61d691e2b3887741bf05691a43 on Arbitrum One
(https://arbiscan.io/address/0x82fefba6bdcbcc61d691e2b3887741bf05691a43).

Anthology stores local data in browser localStorage, has no account or backend,
and never asks for a seed phrase or private key. Publishing to Arbitrum is
optional and requires a wallet the user controls. No audit or certification is
claimed.

DNS TXT verification can be added if required. Contact is available through
GitHub Issues and GitHub Security Advisories:
https://github.com/0xCryptonauta/anthology-fe/issues
https://github.com/0xCryptonauta/anthology-fe/security/advisories/new

Exact MetaMask warning: [attach exact warning text/screenshot before submitting].
Observed phrase: "Continúa bajo tu propio riesgo".
```

## Blockaid submission draft — NOT SUBMITTED

- Form: <https://report.blockaid.io/mistake>
- Domains: `https://inbytes.xyz`, `https://memory.inbytes.xyz`,
  `https://memoria.inbytes.xyz`
- Contact email: **pending** — the domain has no mailbox; use the reporter's
  personal email or submit the form directly in the browser.

Rationale:

```text
These domains are being incorrectly classified as malicious. https://inbytes.xyz
is the static trust site for Anthology, a local-first memory app by InBytes.
The app is at https://memory.inbytes.xyz and https://memoria.inbytes.xyz.

Product facts:
- Source: https://github.com/0xCryptonauta/anthology-fe
- Factory contract: 0x82fefba6bdcbcc61d691e2b3887741bf05691a43 on Arbitrum One
- Anthology stores local data in browser localStorage, has no account or
  backend, and never asks for a seed phrase or private key.
- Publishing to Arbitrum is optional and requires a user-controlled wallet.
- No audit or certification is claimed.
- The root site contains no wallet connection code or scripts.

Live surfaces: https://inbytes.xyz/, https://inbytes.xyz/privacy,
https://inbytes.xyz/security, https://inbytes.xyz/.well-known/security.txt,
https://memory.inbytes.xyz/, https://memoria.inbytes.xyz/.

DNS TXT verification can be added if required. Contact:
https://github.com/0xCryptonauta/anthology-fe/issues and
https://github.com/0xCryptonauta/anthology-fe/security/advisories/new.
```

## Submission log

| Channel | Status | Reference | UTC timestamp |
| --- | --- | --- | --- |
| MetaMask eth-phishing-detect issue | Not submitted | — | — |
| Blockaid false-positive report | Not submitted | — | — |

## Next steps

1. Capture the exact MetaMask warning text/screenshot.
2. Approve the public MetaMask issue text.
3. Submit the MetaMask issue and save its URL here.
4. Submit the Blockaid report with the contact email and save its reference here.
5. Recheck the scanner after reviewers respond and record the final evidence.
