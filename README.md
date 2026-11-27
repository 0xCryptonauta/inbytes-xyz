# InBytes root trust site

Static, zero-JavaScript trust site for `https://inbytes.xyz`. It gives MetaMask,
upstream security reviewers, and visitors a legitimate product identity at the
apex domain.

## Pages

- `/` — product overview, verified facts, security statement, and contact.
- `/privacy.html` — privacy behavior.
- `/security.html` — security and vulnerability reporting.
- `/404.html` — not-found page.

## Local preview

```bash
python3 -m http.server 8080
```

Open <http://127.0.0.1:8080/>.

## Validation

```bash
bunx html-validate index.html
```

The repository has no build step. `.htmlvalidate.json` extends the recommended
and accessibility presets. `no-redundant-role` is off because `role="list"` on
the styled lists restores list semantics in Safari when `list-style: none` or a
flex/grid display removes them.

## Deployment

Cloudflare Pages project `inbytes-root`, production branch `main`, no build
command, output directory `.`. DNS remains in Cloudflare. Apex and `www` changes
must never touch `memory.inbytes.xyz` or `memoria.inbytes.xyz`.

## Repository rules

- No wallet connection code, provider injection, transaction code, analytics,
  cookies, external fonts, or tracking scripts.
- State only verified facts: local-first storage, optional Arbitrum publishing,
  the deployed factory contract, the source repository, and privacy behavior.
- Do not claim audits, certifications, production scale, token sales, investment
  returns, or security guarantees that do not exist.
- Contact channels are GitHub Issues and GitHub Security Advisories. No email
  mailbox exists.
- Do not modify or redirect `memory.inbytes.xyz` or `memoria.inbytes.xyz` from
  this repository.
