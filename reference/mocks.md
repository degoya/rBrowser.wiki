# Mock files

A mock file is a JSON file in `.rbrowser/mocks/` (the folder is the setting
`network-panel.mocksDir`), checked in with the project. Mock files are project content: they
apply **only in a trusted workspace** ([Workspace trust](workspace-trust)), and the trust
dialog lists them. The rules you add in the panel or over MCP and HAR imports use the same form
in `.rbrowser/out/network-panel/mocks/`.

```json
{ "rules": [
  { "id": "user-500", "enabled": true,
    "match": { "urlPattern": "*/api/user", "regex": false, "method": "GET", "resourceType": "XHR" },
    "mock": { "status": 500, "headers": { "content-type": "application/json" },
              "body": { "error": "down" }, "delayMs": 800 } },
  { "id": "no-tracking", "match": { "urlPattern": "*/tracking.js" }, "block": true },
  { "id": "header", "match": { "urlPattern": "^https?://[^/]+/api/", "regex": true },
    "rewrite": { "headers": { "x-test": "1" } } },
  { "id": "file", "match": { "urlPattern": "*/data.json" }, "mock": { "bodyFile": "bodies/data.json" } },
  { "id": "csp-off", "match": { "urlPattern": "*" },
    "rewrite": { "responseHeaders": [{ "op": "remove", "name": "content-security-policy" }],
                 "query": [{ "op": "set", "name": "debug", "value": "1" }],
                 "body": { "regex": "Hello (\\w+)", "replacement": "Bye $1" } } },
  { "id": "local", "match": { "urlPattern": "*/config.json" }, "mapLocal": { "folder": "fixtures/api" } },
  { "id": "remote", "match": { "urlPattern": "https://api.example.com/*" },
    "mapRemote": { "from": { "host": "api.example.com" }, "to": { "host": "localhost", "port": 3001 } } }
] }
```

## A rule

| Field | What it is |
| --- | --- |
| `id` | The rule's name in its file |
| `enabled` | `false` keeps the rule but does not apply it (default `true`) |
| `match.urlPattern` | A glob (`*` any characters, `?` one, `\` escapes), or with `regex: true` a regular expression searched in the URL |
| `match.method` | Optional: only this method (`GET`, `POST`, ...) |
| `match.resourceType` | Optional: only this resource type (`Document`, `Script`, `Image`, `XHR`, `Fetch`, ...) |
| `mock` | Answer the request: `status` (100-599), `headers`, `delayMs` (at most 60000) and one of `body` (text, or JSON written out), `bodyBase64`, `bodyFile` |
| `block` | `true` fails the request |
| `rewrite` | Send it on changed: another `url` (`http` or `https`), `headers` set on the request, `requestHeaders` and `responseHeaders` as lists of `{ "op": "set" \| "add" \| "remove", "name", "value" }`, `query` as a list of `{ "op": "set" \| "remove", "name", "value" }`, and `body` (`regex`, `replacement` with `$1` or `$name`) replacing text in the response body - bodies up to `network-panel.rewrite.maxBodyBytes` (4 MiB), a larger one is left as it is |
| `mapLocal` | A local file instead of the server's answer: `folder` (the URL's path is taken below it) or `file`, and `mime` (by extension when absent). The path is absolute or relative to the project and must lie below the project or a folder of `network-panel.mapLocalRoots`; `..` and links are resolved, a rule reaching outside is rejected, a request whose path would leave the folder is answered 403 |
| `mapRemote` | Another server: `from` and `to`, each a `host` with optional `scheme`, `port` and `path` (a prefix); the rest of the URL stays, `Host` and `Origin` follow. Without `from.port` every port matches |

A rule has exactly one of `mock`, `block`, `rewrite`, `mapLocal` and `mapRemote`. The first
matching rule wins.

- `bodyFile` is a path relative to the mocks folder - never absolute, never `..` - of at most
  4 MiB.
- At most 64 mock files per folder and 256 rules in force; a rule the app cannot hold is
  rejected on its own, and the network panel shows why.
- Rules apply to Chromium views only for now.
