# Security headers

The security header check reads the response headers of a page's document and the cookies it
sets, holds them to the common rules, and compares them across the project's
[environments](sessions-and-environments) - *production sends HSTS, staging does not*. It
comes with the first-party plugin `security-headers`; its findings also go to the Findings panel
with every other check ([Checks and findings](checks)).

## Run it

| Keys | Command | What it does |
| --- | --- | --- |
| `⌘ K U` | `plugin.security_headers.check` | Checks the security headers and cookies of the active view's page; the findings go to the Findings panel |
| `⌘ E H` | `plugin.security_headers.compare_environments` | Shows the **Security headers** panel and compares the active view's page across the environments |
| `⌘ K K` | `checks.run_all` | Runs it with every other check |

`⌘` is the leader `Ctrl+Shift+Space`.

Headers do not depend on the breakpoint, so there is **one finding per URL and environment**, not
one per view. rBrowser reads the headers with one request of its own for the page's address
(`HEAD`, or `GET` when the server refuses it), following up to five redirects; the cookies are the
ones the view holds for the page's own origin. It reads and judges what the server answers; it
does not probe or attack the server, and it does not check TLS or certificates.

Behind [Basic auth](sessions-and-environments#checks-that-fetch-the-page-themselves) the
request is signed in with the environment's stored credentials; without them the check says the
page asks for a sign-in rather than judging the headers of the sign-in page.

## What it checks

| Rule | Finding |
| --- | --- |
| `csp.missing` | No `Content-Security-Policy`, or one without `script-src` or `default-src`: scripts are not restricted |
| `csp.unsafe` | `'unsafe-inline'` or `'unsafe-eval'` work for scripts |
| `csp.wildcard` | Scripts are allowed from any source |
| `csp.object_src` | No `object-src` (nor `default-src`): add `object-src 'none'` |
| `csp.base_uri` | No `base-uri`: add `base-uri 'self'` or `'none'` |
| `hsts.missing` | An HTTPS page without a valid `Strict-Transport-Security` - not reported over `http:` or on a loopback host such as `localhost` |
| `hsts.short` | A `Strict-Transport-Security` `max-age` under **Shortest HSTS max-age** |
| `frame.missing` | Neither `X-Frame-Options` (`DENY` or `SAMEORIGIN`) nor CSP `frame-ancestors` keeps the page out of foreign frames |
| `nosniff.missing` | No `X-Content-Type-Options: nosniff` |
| `referrer.missing` | No `Referrer-Policy` a browser knows |
| `referrer.unsafe` | `Referrer-Policy: unsafe-url` |
| `permissions.missing` | No `Permissions-Policy` |
| `cors.credentials` | `Access-Control-Allow-Origin: *` together with `Access-Control-Allow-Credentials: true` |
| `cookie.flags` | A cookie without `Secure`, `HttpOnly` or `SameSite` (or `SameSite=None` without `Secure`) |
| `cookie.prefix` | A cookie that breaks the rules of its `__Host-` or `__Secure-` prefix |
| `redirect.downgrade` | An HTTPS page that redirects over plain HTTP on the way |

**Cookie values never appear** - not in findings, the panel, MCP answers or the log; rBrowser
drops them where it reads them. A cookie that a response deletes does not count as set. A
problem Lighthouse also reports in the same session (CSP, HSTS, clickjacking) is shown as
**one** finding with both sources. Each rule can be switched off or given another level in
[Tune the rules](checks#tune-the-rules).

## Compare the environments

The **Security headers** panel compares the active view's page - the same path - in each of the
project's environments: a table of **Header** × **Environment**, each cell the value the
environment sends, **Not sent**, or **Not read**. Rows that differ are marked with **Differs**
and an icon, not only a colour; **Only differences** hides the rest. Each cookie is a row of its
own (**Cookie** and its name), with its attributes only. Below the table, the findings of each
environment, and for an environment that could not be read, the reason. **Compare again** reads
every environment once more.

The comparison needs at least two environments (Settings › Project › Environments).

## Settings

Under **Checks › Security headers** ([reference](settings#security-headers)):

| Setting | Default | What it does |
| --- | --- | --- |
| **Shortest HSTS max-age** (`security-headers.hstsMinAge`) | 31536000 (one year) | A `max-age` under this many seconds is reported as too short |

## For AI agents

`headers_check` (`url`; the active view's page without one) answers the compared headers, each
cookie's attributes (never its value), the page's environment and the findings.
`headers_compare` (`environments`, two to eight names; every environment without it) answers
the table of header × environment with the differing rows marked and each environment's
findings. See [MCP tools](mcp-tools).
