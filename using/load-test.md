# Load test

The **Load test** panel (`⌘ P 5`) puts your own server under load on purpose: many virtual users
send the API client's saved requests by a scenario in `.rbrowser/api/load/`, with live requests
per second, p50/p95/p99, failures and a chart, **Stop** in the panel and the activity bar, and a
JSON/HTML report per run that you can compare with another. It comes with the first-party plugin
`load-test`.

**Only test systems you own or may test.** A run targets only the project's own sites - the
`startUrl` and environments your trust decision recorded - and this machine unless you confirm
that a host is yours or yours to test; it starts only when you click **Start** on its summary in
rBrowser's own load test panel (target, users, rate, duration), every
request names itself as "rBrowser load test" in its `User-Agent`, and closing rBrowser ends it.

A step sends a request saved in the [API client](api-client). While none is saved, the
step's **Saved request** list says so and offers **Open the API client**; a quick way to fill it
is **Save shown as requests** in the [network panel](network-panel#into-the-api-client).
The list reads the saved requests again when the panel gets the focus back or the list opens.
Without the API client plugin, the button says that plugin is not loaded and where to turn it on.

Opening another or a new scenario over unsaved changes asks first: **Replace** drops them, **Keep
mine** leaves the editor as it is.

The limits are in **Settings › Network › Load test** (50 users, 200 requests a second and 5
minutes by default) - only you can raise them. MCP can read reports, never start or change a run.
