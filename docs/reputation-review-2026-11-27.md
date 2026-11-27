# Domain reputation review — 2026-11-27

**Status: MetaMask issue submitted; Blockaid report submitted; awaiting reviewer responses.**

This file records the evidence, the submitted MetaMask issue, and the submitted
Blockaid report. The MetaMask issue is public under `0xCryptonauta`. Blockaid
returned no reference ID and no confirmation email; the submission is recorded
from the successful browser request below.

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

Always Use HTTPS is enabled. Redirect chains verified:

- `http://inbytes.xyz/privacy?x=1` → `301` → `https://inbytes.xyz/privacy?x=1` → `200`
- `http://www.inbytes.xyz/privacy?x=1` → `301` → HTTPS `www` → `301` → apex → `200`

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

Rechecked at `2026-11-27T22:52:49Z`: still `BLOCK` for all three.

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
- Contact: GitHub Issues and GitHub Security Advisories. `support@inbytes.xyz`
  is available for the Blockaid report; MX/SPF are configured and a test email
  was received.
- DNS is managed in Cloudflare; a verification TXT record can be added if
  required.

## MetaMask submission — SUBMITTED

- **Issue:** <https://github.com/MetaMask/eth-phishing-detect/issues/317094>
- **Title:** `Review BLOCK verdict for inbytes.xyz and its subdomains`
- **Author:** `0xCryptonauta`
- **Submitted:** `2026-11-27T22:42:54Z`
- **State at submission:** open
- **State at `2026-11-27T22:52:49Z`:** open, no comments
- The issue was created through the GitHub API with the blocklist-removal
  template content. The repository-template label and assignment were not
  applied by the API; the body includes the template fields and the duplicate
  confirmation.

The submitted body includes the live checks, scanner JSON, static-list check,
product facts, the warning environment, the exact warning, and the contact
links.

Exact warning shown in MetaMask (Spanish UI):

```text
Continúa bajo tu propio riesgo
Este sitio muestra señales de phishing o de actividad para vaciar billeteras. Puede solicitar transacciones diseñadas para robar tus fondos.

Conectarse de todos modos
Cancelar
```

Warning environment:

- MetaMask injected, desktop browser extension: warning renders.
- MetaMask mobile in-app browser: the same warning renders.
- Mobile browser + WalletConnect: warning does not render.
- The dApp scanner API still returns `BLOCK` for all three hosts regardless of
  connection method.

## Blockaid submission — SUBMITTED

- **Form:** <https://report.blockaid.io/mistake>
- **Submitted:** `2026-11-27T22:48:24Z`
- **Endpoint:** `POST https://report.blockaid.io/api/submitAddressForm` → `200`
- **First attempt:** `2026-11-27T22:46:53Z` → `504`; the retry succeeded.
- **Success route:** <https://report.blockaid.io/submittionSuccessfully>
  (Blockaid's spelling).
- **Reference:** no submission ID was displayed or returned.
- **Email confirmation:** none received at `support@inbytes.xyz` as of
  `2026-11-27T22:52:49Z`; the form may only email if Blockaid needs follow-up.
- **Payload:** classification `Benign`; domain `https://inbytes.xyz`; chain
  `Arbitrum One`; wallet `MetaMask / WalletConnect`; address
  `0x82fefba6bdcbcc61d691e2b3887741bf05691a43`; reporter
  `support@inbytes.xyz`.
- **Domains covered:** the form has one domain field; `https://inbytes.xyz` was
  submitted and both app hosts are documented in the description.
- **Contact email:** `support@inbytes.xyz` — MX/SPF verified and a test email
  was received.

Submitted description:

```text
These domains are being incorrectly classified as malicious. https://inbytes.xyz
is the static trust site for Anthology, a local-first memory app by InBytes.
The app is at https://memory.inbytes.xyz and https://memoria.inbytes.xyz.

The visible warning renders when MetaMask is injected: the desktop browser
extension and the MetaMask mobile in-app browser. It does not render when the
app is opened in a normal mobile browser and connected through WalletConnect.
The dApp scanner API still returns BLOCK for all three hosts.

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

DNS TXT verification can be added if required. Contact: support@inbytes.xyz.
GitHub: https://github.com/0xCryptonauta/anthology-fe/issues and
https://github.com/0xCryptonauta/anthology-fe/security/advisories/new.
```

## Submission log

| Channel | Status | Reference | UTC timestamp |
| --- | --- | --- | --- |
| MetaMask eth-phishing-detect issue | **Submitted** | <https://github.com/MetaMask/eth-phishing-detect/issues/317094> | `2026-11-27T22:42:54Z` |
| Blockaid false-positive report | **Submitted** | `POST 200`; success route; no ID | `2026-11-27T22:48:24Z` |

## Next steps

1. ~~Capture the exact MetaMask warning text/screenshot.~~ Done.
2. ~~Approve the public MetaMask issue text.~~ Done.
3. ~~Submit the MetaMask issue and save its URL here.~~ Done.
4. ~~Submit the Blockaid report with `support@inbytes.xyz`.~~ Done; no reference
   ID or confirmation email was returned.
5. Monitor the MetaMask issue and `support@inbytes.xyz`, then recheck the
   scanner after reviewers respond.
6. Record the final scanner evidence and close Task 6.
