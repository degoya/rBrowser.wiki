# Security

rBrowser controls a full browser, runs code from projects and plugins, and can be driven by AI
agents and scripts. This page says who may do what, and where each boundary is described in full.

## A project you open

A cloned repository is not trusted until you say so. Breakpoints, layout and environments load at
once; flows, snippets, project plugins, mocks, page scripts, request headers, network overrides,
extension recommendations, API client requests and allowed hosts wait for your decision. rBrowser
remembers it together with a hash of those parts and asks again when a pull or another tool
changes one of them. Only a person can trust a project - no MCP client, plugin or setting can.
Details: [Workspace trust](workspace-trust).

## Tokens

- **MCP** listens on `127.0.0.1` only and answers only with its bearer token. The token and the
  port are under **Settings › Automation › MCP**; rBrowser writes them into a file only your
  user account can read, so local MCP clients find the running instance. An agent cannot grant
  trust, install or trust plugins, change protected settings or start the portal
  ([MCP](mcp#what-an-agent-cannot-do)).
- **The CDP proxy** for Playwright is off until you switch it on, listens on `127.0.0.1` only and
  takes a new token at every start. It hides rBrowser's own windows, DevTools and extension pages
  from its clients ([Playwright](playwright#get-the-endpoint-and-the-token)). The token is
  full control of the views; an MCP client gets it only while you allow `evaluate`.
- Tokens, Basic-auth passwords and API client secrets never appear in a log line, an MCP answer or
  the [diagnostics ZIP](data-protection#the-diagnostics-zip).

## Plugins

Plugins run in a sandbox and get only the rights their manifest names. Before you install one from
the catalogue or trust a project with its own plugins, rBrowser shows every right and marks the
risky ones - scripts in the views, page scripts, the DevTools domains that control a page, network
rules. An update that asks for more is never installed by itself
([Plugins](plugins#what-a-plugin-may-do)).

## The portal

The portal for phones and tablets is off until you allow it in the settings, and it starts only
when you start it. A device joins with a single-use code that expires; the portal forwards only
your project's own pages and speaks plain HTTP, so use it on a network you trust. A presentation
over the internet needs your consent once and a link per viewer
([Portal](portal#off-until-you-allow-it)).

## Extensions

Chrome extensions are installed only by you. A project's recommendations are offered, never
installed, and only in a trusted project; an MCP client's request to install one asks you in the
window ([Extensions](extensions#a-projects-recommendations)).

## What stays on your machine

rBrowser sends no telemetry. What it keeps, and what a diagnostics ZIP contains, is listed in
[Data protection notes](data-protection).
