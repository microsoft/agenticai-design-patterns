# Changelog

## 0.2.0 - 2026-12-03

- Documented who publishes to Microsoft 365: the Foundry publish and package
  download APIs need a delegated user token, so a named release owner
  publishes while the pipeline prepares the endpoint and pins the version.
- Added publish scope guidance (`Shared` vs `Tenant`), when a republish is
  needed, and the REST sequence for publishing from a private project.
- Added the optional agent builders role (Foundry Project Manager on a DEV
  project only) and the release owner to the identity model and ownership
  table.
- Documented that project connections are a control-plane write that Foundry
  User doesn't include, with three ways to handle it and an example custom
  role.
- Added Route C: a Prompt Agent reaching a data platform's managed MCP
  endpoints through a Toolbox with Foundry-managed OAuth.
- Added Toolbox enumeration behavior (one unreachable source fails the whole
  Toolbox), Teams sign-in and consent behavior, readiness checks and new
  troubleshooting rows.
- Added ADR 0002 for named-user publishing, pipeline pinning and builder
  self-service.
- Stage 6 now separates prepare, publish or export, package and handoff.

## 0.1.0 - 2026-10-20

- Initial preview release of the secured Microsoft Foundry landing zone.
- Documented the two-stage adoption pattern: an authenticated functional
  validation profile followed by a private-by-default enterprise landing zone.
- Added the architecture deep dive covering platform/application ownership,
  the Prompt Agent and Hosted Agent tool routes, network and DNS topology, and
  the foundation/application lifecycle split.
- Added the six-stage deployment runbook with least-privilege bootstrap,
  foundation, and release identities and the offline Microsoft 365 package
  handoff.
- Added the per-user OAuth identity passthrough and Microsoft 365 publishing
  guide.
- Added ADR 0001 for the two-stage progression, split Bicep lifecycle, and
  separate operator virtual network.
- Added sanitized Bicep templates: `foundation.bicep`,
  `private-foundry-project.bicep`, `private-mcp-server.bicep`,
  `operator-connectivity.bicep`, and a fail-closed `parameters.example.json`.
