# ADR 0002: Named-user publish, pipeline pinning and builder self-service

- **Status:** Accepted
- **Date:** 2026-12-03

## Context

ADR 0001 gives the release pipeline everything it needs to build, evaluate
and promote an agent. Two needs from field deployments don't fit that model.

- **Publishing to Microsoft 365 needs a person.** *Observed in preview:* the
  Foundry publish and package download APIs run responsible AI validation
  that needs a delegated user token. The release UAMI, or any service
  principal or workload identity, gets HTTP 403 "Responsible AI validation
  requires a user token" whatever roles it holds. The same release UAMI can
  read the agent, PATCH its endpoint and pin a version.
- **Business teams want to build agents themselves.** Prompt agents on the
  Copilot harness, reusable skills, Toolboxes and Foundry-managed OAuth
  connections let analysts build useful agents without code. They need to
  create connections, which is a control-plane write
  (`Microsoft.CognitiveServices/accounts/projects/connections/write`) that
  Foundry User doesn't include. Without a defined role, teams either wait on
  the platform team for every change or ask for Contributor.

We also saw that changing the publish scope of a published agent replaces its
Bot Service authorization scheme. A DEV agent shared by link and a PROD agent
published to the tenant can't safely be the same agent.

## Decision

1. **A named release owner publishes.** The pipeline creates versions, runs
   the evaluation gate, prepares the agent endpoint and pins it to the
   promoted version. A named person with Foundry User on the project
   publishes the first release and every listing change, from a client that
   can reach the private endpoint. Escalate that person to Foundry Project
   Manager only if the publish returns a permission error. Record a receipt
   for each publish.
2. **Behavior changes don't republish.** New instructions, skills, tools,
   Toolbox versions or models ship as new agent versions. The pipeline
   re-pins the endpoint. A republish is needed only for listing metadata,
   with a higher `appVersion`.
3. **Separate DEV and PROD agents.** DEV is published with the `Shared` scope
   and **Always use latest**. PROD is pinned and reaches its audience through
   the administrator handoff.
4. **Builders self-serve in DEV only.** An optional agent builders Entra group
   gets Foundry Project Manager on the DEV project and Reader on the Foundry
   resource. TEST and PROD connections are created by the platform team, or
   by the release UAMI with a narrow custom connection role.

## Consequences

**Positive**

- No standing user credentials or device-code sign-ins in CI.
- Most releases stay fully automated. The release owner is involved only for
  the first release and listing changes.
- Business teams can build and revise agents, skills, Toolboxes and
  connections without a platform ticket, and without rights to networking,
  model deployments or RAI policy.
- Every publish has a named, auditable owner.

**Negative**

- One more human step, and a person who needs a client that can reach the
  private endpoint.
- Foundry Project Manager can assign Foundry User and Foundry Agent Consumer
  on the DEV project. Builders group membership is privileged and needs
  review.
- Connections created by builders in DEV have to be recreated, not copied, in
  TEST and PROD.
- The publish requirements are preview behavior and need to be checked
  against current documentation at each review.

## Alternatives considered

| Alternative | Why we didn't choose it |
|-------------|--------------------------|
| Publish from the pipeline with a device code sign-in | Puts an interactive user session in CI and is hard to audit |
| Give the release UAMI more roles | Doesn't help. The publish API rejects the token type, not the role |
| Foundry Project Manager for builders in PROD | Lets business users change production connections and role assignments outside the release gate |
| Only the platform team creates connections, everywhere | Every new data source becomes a platform ticket, and builders can't experiment |
| One agent for DEV and PROD, switching publish scope | Publishing replaces the authorization scheme, so a scope change silently widens or breaks access |
