# InBytes root trust site

Static, zero-JavaScript trust site for `https://inbytes.xyz`. It gives MetaMask,
upstream security reviewers, and visitors a legitimate product identity at the
apex domain.

## Pages

- `/` — product overview, verified facts, security statement, and contact.
- `/privacy` (source: `privacy.html`) — privacy behavior.
- `/security` (source: `security.html`) — security and vulnerability reporting.
- `/404.html` — not-found page.

Cloudflare Pages redirects `.html` requests to the extensionless URL, so the
canonical URLs and sitemap use `/privacy` and `/security`.

## Design

The visual system follows `DESIGN.md` in this repository: a `#0a0a0a` canvas,
white outline pills, display type at weight 400 with negative tracking,
uppercase mono eyebrows, hairline dividers, the official `IB_icon-60.png` mark,
Inter with a system fallback, and a 50px footer.

## Local preview

```bash
python3 -m http.server 8080
```

Open <http://127.0.0.1:8080/>.

## Validation

```bash
bunx html-validate index.html privacy.html security.html 404.html
```

The repository has no build step. `.htmlvalidate.json` extends the recommended
and accessibility presets. `no-redundant-role` is off because `role="list"` on
the styled lists restores list semantics in Safari when `list-style: none` or a
flex/grid display removes them.

## Deployment

- **Cloudflare Pages project:** `inbytes-root`
- **Production branch:** `main`
- **Build command:** none
- **Output directory:** `.`
- **Pages URL:** <https://inbytes-root.pages.dev>
- **Custom domains:** `inbytes.xyz` and `www.inbytes.xyz` (`www` permanently
  redirects to the apex)

### Automatic deploy (GitHub Actions)

Pushes to `main` deploy through `.github/workflows/deploy-pages.yml`. Add a
Cloudflare API token with **Account → Cloudflare Pages → Edit** as the
`CLOUDFLARE_API_TOKEN` repository secret. The workflow validates the HTML,
stages only the public site files, deploys `inbytes-root`, and verifies the
production copy.

This bypasses the Cloudflare GitHub App's one-personal-GitHub-user-per-connection
limitation. Connecting the repository through the Pages dashboard is optional;
if used, the Cloudflare connection must be authorized as `0xCryptonauta`.

The project was created through the Cloudflare API and the initial deployment
was uploaded with Wrangler from a clean staging directory.

### Optional: Git integration

If you use the Pages dashboard instead of the workflow, connect
`0xCryptonauta/inbytes-xyz` with production branch `main`, no build command, and
output directory `.`. The Cloudflare GitHub App must be installed on and
authorized for `0xCryptonauta`.

### DNS and TLS

1. Add `inbytes.xyz` as a Pages custom domain. Replace only the existing apex
   proxied record that currently returns the GitHub Pages 404.
2. Add `www.inbytes.xyz` as a custom domain. If the dashboard does not create
   the record, add a proxied CNAME from `www` to `inbytes-root.pages.dev`.
3. Create a Cloudflare Redirect Rule: when the hostname is `www.inbytes.xyz`,
   redirect to `https://inbytes.xyz` with a 301 and preserve the path and query
   string.
4. Wait for both custom domains to show **Active** before verifying.
5. Do not change records for `memory.inbytes.xyz` or `memoria.inbytes.xyz`.

### Verify

```bash
curl -sSI https://inbytes.xyz/ | grep -iE '^(HTTP|content-type|server)'
curl -sSI https://www.inbytes.xyz/ | grep -iE '^(HTTP|location)'
curl -fsS https://inbytes.xyz/ | grep -F 'local-first memory app'
curl -fsS https://inbytes.xyz/.well-known/security.txt | grep -F 'Canonical:'
curl -fsS https://memory.inbytes.xyz/ >/dev/null
curl -fsS https://memoria.inbytes.xyz/ >/dev/null
```

Expected: the apex returns HTTP 200 with HTML, `www` returns a permanent
redirect to the apex, the landing copy is present, `security.txt` is reachable,
and both app hosts still return successfully.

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
